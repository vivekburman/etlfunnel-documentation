# DuckDB

DuckDB is an in-process, embedded analytical database and can act as both a source and a destination in an ETL pipeline, the same single-query shape as [Snowflake](dw-snowflake.md) and [Synapse](dw-synapse.md). Unlike those connectors it has no server to dial: "connecting" means opening an in-memory database, a local file, or a hosted [MotherDuck](https://motherduck.com) database, all through the same `database/sql` driver.

## Connection Configuration

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Mode | Select | Yes | **In-Memory**, **File**, or **MotherDuck** |
| File Path | Text | With File mode | Path to the DuckDB database file |
| MotherDuck Database | Text | With MotherDuck mode | Database name on [MotherDuck](https://motherduck.com) |
| MotherDuck Token | Password | No | MotherDuck auth token. Omitted, the connection still opens (`md:<database>` with no token), relying on whatever MotherDuck session the environment already has |
| S3 Instance Role | Switch | No | Use the runner host's instance role instead of static S3 credentials |
| S3 Region | Text | No | — only needed if your query text reads `s3://` Parquet/CSV via httpfs |
| S3 Access Key ID | Text | No | Optional — ignored if S3 Instance Role is on |
| S3 Secret Access Key | Password | No | Optional — ignored if S3 Instance Role is on |
| S3 Role ARN | Text | No | Optional — assume this role for S3 access |
| S3 Endpoint | Text | No | Optional — an S3-compatible endpoint other than AWS |

**Mode.** In-Memory needs nothing else and starts empty on every connect — nothing persists between runs. File needs **File Path**; the database persists across runs at that path. MotherDuck needs **MotherDuck Database**, with **MotherDuck Token** optional. A connection in File mode with no path, or MotherDuck mode with no database name, is refused at connect time.

:::info Querying S3 directly from SQL
The S3 fields configure DuckDB's bundled `httpfs` extension, installed and loaded once per connection, so query text can read `s3://bucket/key.parquet` directly — this is separate from Mode, and only matters if your `GenerateQuery`/`GenerateOptions` SQL actually references an `s3://` URL. They play the same role as the S3 fields on [Iceberg](dw-iceberg.md) and [Delta Lake](dw-delta.md) connections, mirrored field-for-field rather than inventing a second shape.
:::

## Source Database Operations

### Data Extraction Methods

```go
type IClientDBDuckDBSource interface {
    GenerateQuery(param *models.DuckDBSourceQuery) (*models.DuckDBSourceQueryOptions, error)
    FetchRecords(param *models.DuckDBSourceFetch) <-chan *models.Record
}
```

- **Query Generation** — returns one SQL statement that runs once per pipeline run
- **Record Fetching** — full control over data reading, streaming records one at a time via a channel, given the raw `*sql.DB` connection

DuckDB has no change-data-capture mode. To load new data incrementally, filter in your query (for example on an `updated_at` column, or DuckDB's own `WHERE etag > ?` style predicate against a Parquet/Iceberg source) and keep the high-water mark in a [checkpoint](checkpoint-hook.md).

### Source Configuration Structure

```go
type DuckDBSourceQuery struct {
    State              IPipelineRuntimeState
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}

type DuckDBSourceQueryOptions struct {
    Query string
}

type DuckDBSourceFetch struct {
    State              IPipelineRuntimeState
    SourceDBConn       *sql.DB
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

`Query` is required and must be **exactly one SQL statement**.

### Example Source

```go
func (c *IUseConnector) GenerateQuery(param *models.DuckDBSourceQuery) (*models.DuckDBSourceQueryOptions, error) {
    query := "SELECT * FROM read_parquet('s3://my-bucket/events/*.parquet') WHERE event_date >= '2026-01-01'"
    return &models.DuckDBSourceQueryOptions{Query: query}, nil
}
```

### How Values Arrive

The connector scans rows through the standard `database/sql` `Rows.Scan` into untyped `any` columns — there is no DuckDB-specific typed API in the read path, so conversions follow whatever `github.com/marcboeker/go-duckdb` reports for each DuckDB column type (commonly `int64`/`float64` for numeric types, `bool`, `string`, `[]byte`, and `time.Time` for date/timestamp types). `NULL` scans as `nil`, regardless of column type.

## Destination Database Operations

### Data Loading Capabilities

```go
type IClientDBDuckDBDest interface {
    GenerateQuery(param *models.DuckDBDestQuery) ([]*models.DuckDBDestQueryPayload, error)
    GenerateOptions(param *models.DuckDBDestQuery) (*models.DuckDBDestOptions, error)
}
```

- **Query Generation** — receives a batch of records and returns the statements to run, each with its bind values
- **Options Generation** — hook for destination-wide options. `DuckDBDestOptions` currently carries no fields, so `GenerateOptions` is not needed

All payloads returned for a batch run inside a **single transaction**. If one payload fails, the whole batch is rolled back, so either the batch lands or none of it does.

### Destination Configuration Structure

```go
type DuckDBDestQuery struct {
    State              IPipelineRuntimeState
    Records            []*models.Record
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}

type DuckDBDestQueryPayload struct {
    Query string
    Value []any
}

type DuckDBDestOptions struct{}
```

Bind values use **positional placeholders**: `?`.

### Example Destination

```go
func (c *IUseConnector) GenerateQuery(param *models.DuckDBDestQuery) ([]*models.DuckDBDestQueryPayload, error) {
    payloads := make([]*models.DuckDBDestQueryPayload, 0, len(param.Records))

    for _, rec := range param.Records {
        cols := make([]string, 0, len(rec.Data))
        placeholders := make([]string, 0, len(rec.Data))
        args := make([]any, 0, len(rec.Data))

        for k, v := range rec.Data {
            cols = append(cols, k)
            args = append(args, v)
            placeholders = append(placeholders, "?")
        }

        query := fmt.Sprintf(
            "INSERT INTO %s (%s) VALUES (%s)",
            param.State.GetName(),
            strings.Join(cols, ", "),
            strings.Join(placeholders, ", "),
        )

        payloads = append(payloads, &models.DuckDBDestQueryPayload{
            Query: query,
            Value: args,
        })
    }

    return payloads, nil
}
```

## Database Connection Casting

A DuckDB connection reached through `AuxiliaryHub` can be cast to its real driver handle from a transformer or other hook:

```go
// Cast IDatabaseConnInfo to a DuckDB connection
duckConn, err := CastAsDuckDBConnection(engine)
if err != nil {
    return fmt.Errorf("failed to cast to DuckDB connection: %v", err)
}

// duckConn is of type models.DBConnector[*sql.DB] — unwrap the driver client via .Client
rows, err := duckConn.Client.QueryContext(ctx, "SELECT 1")
```

The casting function type-asserts the engine against the `IDuckDBConnector` capability interface and fails if the engine isn't connected yet.

## Errors and Observability

DuckDB failures are logged with dedicated [EF codes](ef-codes.md):

| Code | Category |
|------|----------|
| `EF-E686` | Source: read/query error |
| `EF-E732` | Destination: commit/transaction error |
| `EF-E733` | Destination: write/execute error |

A connection-level failure (network drop, timeout, refused or reset connection — relevant mainly to MotherDuck and httpfs S3 access, since In-Memory and File modes never touch the network for the database itself) is additionally classified as a connection error, which triggers the `EF-E301`–`EF-E306` connection handling and retry behavior rather than a plain read/write error.
