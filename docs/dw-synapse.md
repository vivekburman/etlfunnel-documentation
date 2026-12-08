# Azure Synapse Analytics

Azure Synapse Analytics (dedicated SQL pools) can act as both a source and a destination in an ETL pipeline, the same query-based shape as [Snowflake](dw-snowflake.md) and [Redshift](dw-redshift.md). Synapse dedicated SQL pools speak the same TDS wire protocol as [SQL Server](sql-microsoft.md), so the driver and column conversion are shared with that connector.

## Connection Configuration

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Host | Text | Yes | Dedicated SQL pool endpoint, without the port (for example `myworkspace.sql.azuresynapse.net`) |
| Port | Number | Yes | TCP port, usually `1433` |
| Database | Text | Yes | Database to connect to |
| Authentication | Select | Yes | **SQL Authentication**, **Service Principal**, or **Managed Identity** |
| Username | Text | With SQL Authentication | Database user |
| Password | Password | No | Password for that user |
| Tenant ID | Text | With Service Principal | Azure AD tenant ID |
| Client ID | Text | With Service Principal; optional with Managed Identity | App registration client ID (Service Principal), or the client ID of a user-assigned managed identity |
| Client Secret | Password | With Service Principal | The app registration's client secret |
| Trust Server Certificate | Switch | No | Skips TLS certificate-chain validation on the TDS handshake |

**Authentication.** Give exactly one of SQL authentication (username/password), a service principal (tenant ID, client ID and client secret together), or managed identity. Authentication precedence when several are set: managed identity, then the tenant ID/client ID/client secret trio, then username/password. A connection with none of them set is refused at connect time.

:::danger Trust Server Certificate is for test endpoints only
A real Synapse endpoint presents a CA-signed certificate, so this must stay off in production. It exists only to reach a self-signed stand-in (such as a local mssql Docker container) during testing.
:::

:::info Managed identity and the shared Client ID field
Managed Identity reuses the same **Client ID** field as Service Principal. Left blank, the connection uses the hosting environment's default (system-assigned) identity; set it to select a specific user-assigned managed identity by client ID. This only resolves on the [runner](runner.md) host — a managed identity attached to an Azure VM, App Service, or AKS pod the ETLFunnel server runs on does nothing; it must be attached to where the job actually runs.
:::

## Source Database Operations

### Data Extraction Methods

```go
type IClientDBSynapseSource interface {
    GenerateQuery(param *models.SynapseSourceQuery) (*models.SynapseSourceQueryOptions, error)
    FetchRecords(param *models.SynapseSourceFetch) <-chan *models.Record
}
```

- **Query Generation** — returns one SQL statement that runs once per pipeline run
- **Record Fetching** — full control over data reading, streaming records one at a time via a channel, given the raw `*sql.DB` connection

Synapse has no change-data-capture mode. To load new data incrementally, filter in your query (for example on an `updated_at` column) and keep the high-water mark in a [checkpoint](checkpoint-hook.md).

### Source Configuration Structure

```go
type SynapseSourceQuery struct {
    State              IPipelineRuntimeState
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}

type SynapseSourceQueryOptions struct {
    Query string
}

type SynapseSourceFetch struct {
    State              IPipelineRuntimeState
    SourceDBConn       *sql.DB
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

`Query` is required and must be **exactly one SQL statement**.

### Example Source

```go
func (c *IUseConnector) GenerateQuery(param *models.SynapseSourceQuery) (*models.SynapseSourceQueryOptions, error) {
    query := fmt.Sprintf("SELECT * FROM %s WHERE created_at >= '2026-01-01'", param.State.GetName())
    return &models.SynapseSourceQueryOptions{Query: query}, nil
}
```

### How Values Arrive

Each record has one key per column, converted the same way as SQL Server. Verified against the Docker mssql stand-in:

| Synapse type | Arrives as |
|---|---|
| `int`, `bigint`, `float` | number |
| `decimal` / `numeric` | **string** with every digit kept (not changed) |
| `bit` | `true` / `false` |
| `char`, `varchar` | string |
| `datetime2` | timestamp (`"...Z"` in JSON) |
| `varbinary` | raw bytes (base64 in JSON) |
| `uniqueidentifier` | reformatted to a canonical lowercase dashed-hex string |
| NULL | `null`, regardless of column type |

:::info Seeding test data
Synapse dedicated pools reject the multi-row `VALUES (...), (...)` table constructor the mssql Docker stand-in accepts — use one `INSERT` per row when seeding fixtures against a real Synapse endpoint.
:::

## Destination Database Operations

### Data Loading Capabilities

```go
type IClientDBSynapseDest interface {
    GenerateQuery(param *models.SynapseDestQuery) ([]*models.SynapseDestQueryPayload, error)
    GenerateOptions(param *models.SynapseDestQuery) (*models.SynapseDestOptions, error)
}
```

- **Query Generation** — receives a batch of records and returns the statements to run, each with its bind values
- **Options Generation** — hook for destination-wide options. `SynapseDestOptions` currently carries no fields, so `GenerateOptions` is not needed

All payloads returned for a batch run inside a **single transaction**. If one payload fails, the whole batch is rolled back, so either the batch lands or none of it does.

### Destination Configuration Structure

```go
type SynapseDestQuery struct {
    State              IPipelineRuntimeState
    Records            []*models.Record
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}

type SynapseDestQueryPayload struct {
    Query string
    Value []any
}

type SynapseDestOptions struct{}
```

Bind values use **numbered placeholders**: `@p1`, `@p2`, ... .

### Example Destination

```go
func (c *IUseConnector) GenerateQuery(param *models.SynapseDestQuery) ([]*models.SynapseDestQueryPayload, error) {
    payloads := make([]*models.SynapseDestQueryPayload, 0, len(param.Records))

    for _, rec := range param.Records {
        cols := make([]string, 0, len(rec.Data))
        placeholders := make([]string, 0, len(rec.Data))
        args := make([]any, 0, len(rec.Data))

        for k, v := range rec.Data {
            cols = append(cols, k)
            args = append(args, v)
            placeholders = append(placeholders, fmt.Sprintf("@p%d", len(args)))
        }

        query := fmt.Sprintf(
            "INSERT INTO %s (%s) VALUES (%s)",
            param.State.GetName(),
            strings.Join(cols, ", "),
            strings.Join(placeholders, ", "),
        )

        payloads = append(payloads, &models.SynapseDestQueryPayload{
            Query: query,
            Value: args,
        })
    }

    return payloads, nil
}
```

## Database Connection Casting

A Synapse connection reached through `AuxiliaryHub` can be cast to its real driver handle from a transformer or other hook:

```go
// Cast IDatabaseConnInfo to a Synapse connection
synapseConn, err := CastAsSynapseConnection(engine)
if err != nil {
    return fmt.Errorf("failed to cast to Synapse connection: %v", err)
}

// synapseConn is of type models.DBConnector[*sql.DB] — unwrap the driver client via .Client
rows, err := synapseConn.Client.QueryContext(ctx, "SELECT 1")
```

The casting function type-asserts the engine against the `ISynapseConnector` capability interface and fails if the engine isn't connected yet.

## Errors and Observability

Synapse failures are logged with dedicated [EF codes](ef-codes.md):

| Code | Category |
|------|----------|
| `EF-E723` | Source: dispatch/config or read/query error |
| `EF-E724` | Destination: commit/transaction error |
| `EF-E725` | Destination: write/execute error |

A connection-level failure (network drop, timeout, refused or reset connection) is additionally classified as a connection error, which triggers the `EF-E301`–`EF-E306` connection handling and retry behavior rather than a plain read/write error.
