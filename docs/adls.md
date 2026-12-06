# Azure Data Lake Storage

Azure Data Lake Storage (ADLS) can act as both a source and a destination in an ETL pipeline. It is an object store, not a database, so it works differently from the SQL connectors:

- **As a source** it *lists* blobs under a prefix. Each blob becomes one record describing the blob (container, name, size, last modified). **The blob's contents are not read.**
- **As a destination** it *writes blobs*: every payload you return is one blob.

This is a flat Blob-API connector, symmetric with [S3](s3.md) and [GCS](gcs.md): there is no Gen2/hierarchical-namespace support (no directory create or rename, no ACL management). It works with Azure Blob Storage and with emulators such as Azurite.

## Connection Configuration

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Storage Account Name | Text | Yes | The Azure storage account to reach |
| Authentication | Select | Yes | **Account Key**, **SAS Token**, **Service Principal**, or **Managed Identity** |
| Account Key | Password | With Account Key | The storage account's shared key |
| SAS Token | Password | With SAS Token | A shared access signature, with or without a leading `?` |
| Tenant ID | Text | With Service Principal | Azure AD tenant ID |
| Client ID | Text | With Service Principal; optional with Managed Identity | App registration client ID (Service Principal), or the client ID of a user-assigned managed identity |
| Client Secret | Password | With Service Principal | The app registration's client secret |
| Endpoint | Text | No | Base URL of an alternative API endpoint such as Azurite. Overrides the default `https://<account>.blob.core.windows.net` with a path-style URL |

The container a given read or write targets is never part of the connection — like S3's bucket and GCS's bucket, it's supplied per request (see [Source Configuration](#source-configuration-structure) and [Destination Configuration](#destination-configuration-structure) below).

**Authentication.** Give exactly one of an account key, a SAS token, a service principal (tenant ID, client ID and client secret together), or managed identity. A connection with none of these set is refused at connect time with `no ADLS credentials supplied: set one of accountKey, sasToken, tenantID/clientID/clientSecret or useManagedIdentity`. When more than one is set, the first match wins in this order: account key, then SAS token, then service principal, then managed identity.

:::info Managed identity and the shared Client ID field
Managed Identity reuses the same **Client ID** field as Service Principal. Left blank, the connection uses the hosting environment's default (system-assigned) identity; set it to select a specific **user-assigned** managed identity by client ID. This only resolves on the [runner](runner.md) host — a managed identity attached to an Azure VM, App Service, or AKS pod the ETLFunnel server runs on does nothing; it must be attached to where the job actually runs.
:::

### Required permissions

Both using ADLS as a source and as a destination were verified with the **Storage Blob Data Contributor** role on the storage account (or container). A read-only pipeline can likely get by with the narrower **Storage Blob Data Reader** role for source-only use, but that split hasn't been exercised in testing — grant Contributor unless you've verified Reader is enough for your case.

## Source Operations

### Data Extraction Methods

```go
type IClientDBADLSSource interface {
    GeneratePrefixScan(param *models.ADLSSourcePrefixScan) (*models.ADLSSourcePrefixOptions, error)
    FetchRecords(param *models.ADLSSourceFetch) <-chan *models.Record
}
```

- **Prefix Scan** — lists the blobs under a container prefix. Select the **By Prefix** data processing strategy
- **Record Fetching** (**By Custom Function**) — full control: stream records yourself through a channel, given the raw `*azblob.Client`. Use this to read blob contents

### Source Configuration Structure

```go
type ADLSSourcePrefixScan struct {
    State              IPipelineRuntimeState
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}

type ADLSSourcePrefixOptions struct {
    Container  string // required
    Prefix     string // only names beginning with this are listed; empty lists the whole container
    MaxResults int32  // stops the listing after this many blobs; 0 lists every blob
}

type ADLSSourceFetch struct {
    State              IPipelineRuntimeState
    SourceDBConn       *azblob.Client
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

:::note `MaxResults` is a limit
Like [GCS](gcs.md#data-extraction-methods)'s `MaxResults` and unlike the [S3](s3.md) `MaxKeys` page size, `MaxResults` **stops the listing** after that many blobs. Use `0` to list everything under the prefix.
:::

### Example Source

```go
func (c *IUseConnector) GeneratePrefixScan(param *models.ADLSSourcePrefixScan) (*models.ADLSSourcePrefixOptions, error) {
    return &models.ADLSSourcePrefixOptions{
        Container: "my-data-lake",
        Prefix:    "logs/2026/",
    }, nil
}
```

### Record Shape

One record per blob, with these fields:

| Field | Type | Description |
|---|---|---|
| `container` | string | Container name |
| `name` | string | Full blob name |
| `size` | integer | Size in bytes |
| `lastModified` | string | UTC timestamp, for example `"2026-01-02T03:04:05Z"` |

:::warning Field names are not consistent across object stores
ADLS uses `container`/`name`/`size`/`lastModified`. [GCS](gcs.md#record-shape) uses `bucket`/`name`/`size`/`updated`. [S3](s3.md) uses `bucket`/`key`/`size`/`last_modified`. This is deliberate — each connector's record shape mirrors the vocabulary of its own API — and not harmonized across connectors, so don't assume a transformer written for one object store reads records from another unchanged.
:::

Matching is by plain string prefix, so `logs/2026` also matches `logs/2026-archive/...`. Add a trailing slash (`logs/2026/`) to match only that folder.

### Reading Blob Contents

The prefix scan gives you the *list* of blobs. To read what is inside them, use `FetchRecords` with the `*azblob.Client` it provides.

## Destination Operations

### Data Loading Capabilities

```go
type IClientDBADLSDest interface {
    GenerateQuery(param *models.ADLSDestQuery) ([]*models.ADLSDestQueryPayload, error)
    GenerateOptions(param *models.ADLSDestQuery) (*models.ADLSDestOptions, error)
}
```

- **Query Generation** — receives a batch of records and returns the blobs to write
- **Options Generation** — `ADLSDestOptions` carries no fields, so `GenerateOptions` is not needed

### Destination Configuration Structure

```go
type ADLSDestQuery struct {
    State              IPipelineRuntimeState
    Records            []*models.Record
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}

type ADLSDestQueryPayload struct {
    Container string // must already exist
    Key       string // blob name; an existing blob with this name is overwritten
    Body      []byte // empty or nil writes an empty blob
}

type ADLSDestOptions struct{}
```

:::warning Uploads are not transactional
Payloads are uploaded **in order, and each upload commits on its own**. If one fails, the blobs before it stay written and the ones after it are not attempted. Use deterministic names (for example a batch number or a hash of the content) so a retry overwrites the same blobs instead of duplicating them.
:::

### Example Destination

This writes each batch as one JSON Lines blob:

```go
func (c *IUseConnector) GenerateQuery(param *models.ADLSDestQuery) ([]*models.ADLSDestQueryPayload, error) {
    var buf bytes.Buffer
    enc := json.NewEncoder(&buf)
    for _, rec := range param.Records {
        if err := enc.Encode(rec.Data); err != nil {
            return nil, err
        }
    }

    key := fmt.Sprintf("exports/%s/%d.jsonl", param.State.GetName(), time.Now().UnixNano())
    return []*models.ADLSDestQueryPayload{
        {Container: "my-data-lake", Key: key, Body: buf.Bytes()},
    }, nil
}
```

## Connection Casting

An ADLS connection reached through `AuxiliaryHub` can be cast to its client from a transformer or other hook:

```go
// Cast IDatabaseConnInfo to an ADLS connection
adlsConn, err := CastAsADLSConnection(engine)
if err != nil {
    return fmt.Errorf("failed to cast to ADLS connection: %v", err)
}

// adlsConn is of type models.DBConnector[*azblob.Client] — unwrap the client via .Client
_, err = adlsConn.Client.UploadBuffer(ctx, container, name, body, nil)
```

The casting function type-asserts the engine against the `IADLSConnector` capability interface (`GetADLSClient()`) and fails if the engine isn't connected yet. The `github.com/Azure/azure-sdk-for-go/sdk/storage/azblob` and `github.com/Azure/azure-sdk-for-go/sdk/azidentity` packages are available to hooks. Do not close the client: the engine owns it.

## Errors and Observability

ADLS failures are logged with dedicated [EF codes](ef-codes.md):

| Code | Category |
|------|----------|
| `EF-E676` | Source: dispatch/config error (unknown capture method, or your `GeneratePrefixScan` hook returned an error) |
| `EF-E677` | Source: list/read error. A container that can't be listed (missing, or no permission) ends the run as a failure at the source stage |
| `EF-E722` | Destination: upload error (the container and name that failed are logged) |

A container that can't be listed is not treated as a connection error. A network-level failure (timeout, refused or reset connection, unavailable service) is additionally classified as a connection error, which triggers the `EF-E301`–`EF-E306` connection handling.
