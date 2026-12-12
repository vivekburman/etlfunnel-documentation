# Delta Lake

Delta Lake can act as both a source and a destination in an ETL pipeline. Like [Iceberg](dw-iceberg.md), it is a table format backed by Parquet data files on object storage rather than a server — but Delta has no catalog service at all: a table is just a self-describing [S3](s3.md) path, with its schema and transaction history recorded in its own `_delta_log`. The connection config is exactly [S3](s3.md)'s storage auth, field-for-field, since that is all a Delta table needs.

v1 is append-only, and writes unpartitioned tables only: partitioning would additionally require grouping each flush's rows by partition value and writing one data file per partition, which is not implemented — left out rather than half-done.

## Connection Configuration

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Region | Text | Yes | AWS region of the bucket the table's files live in |
| Access Key ID | Text | No | AWS access key ID |
| Secret Access Key | Password | No | Secret for that access key |
| Role ARN | Text | No | A role to assume on top of the credentials above |
| Endpoint | Text | No | Base URL of an S3-compatible service, for path-style addressing |
| Use Instance Role | Switch | No | Resolve credentials from the AWS default chain instead of a key pair |

There is no namespace/catalog-URI field here at all, and no table path either — the table path is supplied per entity by the source/destination bridge, not at the connection level.

:::info Where instance roles resolve
With Use Instance Role, credentials come from the machine where the job runs — the [runner](runner.md) host, not the ETLFunnel server. Same as [S3](s3.md).
:::

## Source Operations

### Data Extraction Methods

```go
type IClientDBDeltaSource interface {
    GenerateQuery(param *models.DeltaSourceScan) (*models.DeltaSourceScanOptions, error)
    GenerateCDC(param *models.DeltaSourceCDC) (*models.DeltaSourceCDCOptions, error)
    FetchRecords(param *models.DeltaSourceFetch) <-chan *models.Record
}
```

- **Full Scan** (`GenerateQuery`) — reads a table's latest version, or a specific historical version (Delta's time-travel read)
- **CDC** (`GenerateCDC`) — an incremental, append-only read between two Delta log versions
- **Record Fetching** — full control, given the raw `*s3.Client` (AWS SDK for Go v2)

### Source Configuration Structure

```go
type DeltaSourceScan struct {
    State              IPipelineRuntimeState
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}

type DeltaSourceScanOptions struct {
    TablePath string // required — an S3 key prefix
    Version   *int64 // nil reads the table's latest version
}

type DeltaSourceCDC struct {
    State              IPipelineRuntimeState
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}

type DeltaSourceCDCOptions struct {
    TablePath   string
    FromVersion int64  // supplied by you on every run — see below
    ToVersion   *int64 // nil reads up to the table's latest version
}
```

:::info CDC has no server-tracked position
Same externalized-checkpoint contract as [Iceberg](dw-iceberg.md): `FromVersion` must be supplied by your `GenerateCDC` hook on every run. Every record in the stream carries the Delta log version it came from in `Record.Meta`, so a [checkpoint](checkpoint-hook.md) hook can pick up and persist the next `FromVersion`.
:::

### Example Source

```go
func (c *IUseConnector) GenerateQuery(param *models.DeltaSourceScan) (*models.DeltaSourceScanOptions, error) {
    return &models.DeltaSourceScanOptions{
        TablePath: "s3://my-data-lake/tables/page_views",
    }, nil
}
```

## Destination Operations

### Data Loading Capabilities

```go
type IClientDBDeltaDest interface {
    GenerateQuery(param *models.DeltaDestQuery) ([]*models.DeltaDestQueryPayload, error)
    GenerateOptions(param *models.DeltaDestQuery) (*models.DeltaDestOptions, error)
}
```

- **Query Generation** — receives a batch of records and returns one write per record, each targeting its own table path
- **Options Generation** — per-table settings (schema, auto-create); see below

### Destination Configuration Structure

```go
type DeltaDestQuery struct {
    State              IPipelineRuntimeState
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
    Records            []*Record
}

type DeltaDestQueryPayload struct {
    TablePath string // resolved per record — an S3 key prefix, since Delta has no catalog
    Row       map[string]any
}

type DeltaDestOptions struct {
    Default  DeltaTableSettings
    PerTable map[string]DeltaTableSettings // keyed by table path; opt-in override of Default
}

type DeltaTableSettings struct {
    CreateTableIfNotExists bool
    Schema                 delta.SchemaTypeStruct
}
```

Every payload is an **append** — there is no `Operation` field in v1. `Schema` is required only when `CreateTableIfNotExists` is true, same reasoning as [Iceberg](dw-iceberg.md): this connector never infers a Delta schema from `Record.Data`'s untyped shape.

### Example Destination

```go
func (c *IUseConnector) GenerateQuery(param *models.DeltaDestQuery) ([]*models.DeltaDestQueryPayload, error) {
    payloads := make([]*models.DeltaDestQueryPayload, 0, len(param.Records))
    for _, rec := range param.Records {
        payloads = append(payloads, &models.DeltaDestQueryPayload{
            TablePath: "s3://my-data-lake/tables/page_views",
            Row:       rec.Data,
        })
    }
    return payloads, nil
}
```

## Database Connection Casting

A Delta connection reached through `AuxiliaryHub` can be cast to its S3 client from a transformer or other hook:

```go
// Cast IDatabaseConnInfo to a Delta connection
deltaConn, err := CastAsDeltaConnection(engine)
if err != nil {
    return fmt.Errorf("failed to cast to Delta connection: %v", err)
}

// deltaConn is of type models.DBConnector[*s3.Client] — unwrap the SDK client via .Client
out, err := deltaConn.Client.GetObject(ctx, &s3.GetObjectInput{Bucket: &bucket, Key: &key})
```

The casting function type-asserts the engine against the `IDeltaConnector` capability interface (`GetDeltaS3Client()`) and fails if the engine isn't connected yet.

## Errors and Observability

Delta Lake failures are logged with dedicated [EF codes](ef-codes.md):

| Code | Category |
|------|----------|
| `EF-E684` | Source: dispatch/config error (unknown capture method, or your `GenerateQuery`/`GenerateCDC` hook returned an error) or scan/read error — shared between both, the same combined shape as [Synapse](dw-synapse.md) |
| `EF-E729` | Destination: `_delta_log` commit/create-table error |
| `EF-E730` | Destination: Parquet data-file write error |

A connection-level failure (network drop, timeout, refused or reset connection against S3) is additionally classified as a connection error, which triggers the `EF-E301`–`EF-E306` connection handling and retry behavior rather than a plain read/write error.
