# Apache Iceberg

Apache Iceberg can act as both a source and a destination in an ETL pipeline. Unlike the SQL warehouses, Iceberg has no server of its own: a table is a REST **catalog** entry (schema, partition spec, snapshot history) backed by Parquet data files and JSON/Avro metadata files sitting in [S3](s3.md). ETLFunnel talks to the catalog over its REST API and to the data/metadata files directly via S3, the same storage auth [S3](s3.md) already models.

v1 is append-only: every write is a new data file added to the table, and there is no row-level update or delete.

## Connection Configuration

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Catalog URI | Text | Yes | Base URL of the Iceberg REST catalog |
| Namespace | Text | Yes | The one catalog namespace this connection resolves tables against |
| Region | Text | Yes | AWS region of the bucket the catalog's data/metadata files live in |
| Access Key ID | Text | No | AWS access key ID |
| Secret Access Key | Password | No | Secret for that access key |
| Role ARN | Text | No | A role to assume on top of the credentials above |
| Endpoint | Text | No | Base URL of an S3-compatible service, for path-style addressing |
| Use Instance Role | Switch | No | Resolve S3 credentials from the AWS default chain instead of a key pair |
| Auth Token | Password | No | A pre-obtained bearer token for the REST catalog |
| Client ID / Client Secret | Text / Password | No | OAuth2 client-credentials pair, exchanged at **Auth URI** (or the catalog's default token endpoint) if set |

**Catalog auth** is exactly one of: **Auth Token**, or the **Client ID**/**Client Secret** pair. Leaving all three empty is valid for an anonymous/no-auth catalog (for example local testing against a REST catalog with no auth configured).

**Table itself is never part of the connection** — it is resolved per entity, the same role [BigQuery](dw-bigquery.md)'s Dataset/Table split plays, except here only the namespace is fixed at the connection level and the table name is supplied by the source/destination bridge.

## Source Operations

### Data Extraction Methods

```go
type IClientDBIcebergSource interface {
    GenerateQuery(param *models.IcebergSourceScan) (*models.IcebergSourceScanOptions, error)
    GenerateCDC(param *models.IcebergSourceCDC) (*models.IcebergSourceCDCOptions, error)
    FetchRecords(param *models.IcebergSourceFetch) <-chan *models.Record
}
```

- **Full Scan** (`GenerateQuery`) — reads a table's current snapshot, or a specific historical one (Iceberg's time-travel read)
- **CDC** (`GenerateCDC`) — an incremental, append-only read between two snapshots
- **Record Fetching** — full control, given the raw `*rest.Catalog` client (`github.com/apache/iceberg-go/catalog/rest`)

### Source Configuration Structure

```go
type IcebergSourceScan struct {
    State              IPipelineRuntimeState
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}

type IcebergSourceScanOptions struct {
    Table      string // required
    SnapshotID *int64 // nil reads the table's current snapshot
}

type IcebergSourceCDC struct {
    State              IPipelineRuntimeState
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}

type IcebergSourceCDCOptions struct {
    Table          string
    FromSnapshotID int64  // supplied by you on every run — see below
    ToSnapshotID   *int64 // nil reads up to the table's current snapshot
}

type IcebergSourceFetch struct {
    State              IPipelineRuntimeState
    SourceDBConn       *rest.Catalog
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

:::info CDC has no server-tracked position
Unlike Snowflake Streams or a Kafka consumer offset, Iceberg keeps no notion of "what this consumer has already read." `FromSnapshotID` must be supplied by your `GenerateCDC` hook on every run — read it back from wherever you last persisted it. Every record in the stream carries the snapshot it came from in `Record.Meta`, so a [checkpoint](checkpoint-hook.md) hook can pick up and persist the next `FromSnapshotID`.
:::

### Example Source

```go
func (c *IUseConnector) GenerateQuery(param *models.IcebergSourceScan) (*models.IcebergSourceScanOptions, error) {
    return &models.IcebergSourceScanOptions{
        Table: "events.page_views", // namespace-qualified table name
    }, nil
}
```

## Destination Operations

### Data Loading Capabilities

```go
type IClientDBIcebergDest interface {
    GenerateQuery(param *models.IcebergDestQuery) ([]*models.IcebergDestQueryPayload, error)
    GenerateOptions(param *models.IcebergDestQuery) (*models.IcebergDestOptions, error)
}
```

- **Query Generation** — receives a batch of records and returns one write per record, each targeting its own table
- **Options Generation** — per-table settings (file format, schema, partition spec); see below

### Destination Configuration Structure

```go
type IcebergDestQuery struct {
    State              IPipelineRuntimeState
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
    Records            []*Record
}

type IcebergDestQueryPayload struct {
    Table string         // resolved per record — the write's target table
    Row   map[string]any
}

type IcebergDestOptions struct {
    Default  IcebergTableSettings
    PerTable map[string]IcebergTableSettings // keyed by table name; opt-in override of Default
}

type IcebergTableSettings struct {
    FileFormat              string // "parquet" only, in v1
    CompressionCodec        string
    TargetDataFileSizeBytes int64
    CreateTableIfNotExists  bool
    Schema                  *iceberg.Schema
    PartitionSpec           *iceberg.PartitionSpec
}
```

Every payload is an **append** — there is no `Operation` field in v1, so row-level update/delete is not available. `Schema`/`PartitionSpec` are required only when `CreateTableIfNotExists` is true: this connector never infers an Iceberg schema from `Record.Data`'s untyped shape, since schema is load-bearing here (partition spec, column evolution) in a way no NoSQL destination has to reason about — supply it explicitly if you want auto-creation.

### Example Destination

```go
func (c *IUseConnector) GenerateQuery(param *models.IcebergDestQuery) ([]*models.IcebergDestQueryPayload, error) {
    payloads := make([]*models.IcebergDestQueryPayload, 0, len(param.Records))
    for _, rec := range param.Records {
        payloads = append(payloads, &models.IcebergDestQueryPayload{
            Table: "events.page_views",
            Row:   rec.Data,
        })
    }
    return payloads, nil
}

func (c *IUseConnector) GenerateOptions(param *models.IcebergDestQuery) (*models.IcebergDestOptions, error) {
    return &models.IcebergDestOptions{
        Default: models.IcebergTableSettings{FileFormat: "parquet"},
    }, nil
}
```

## Database Connection Casting

An Iceberg connection reached through `AuxiliaryHub` can be cast to its REST catalog client from a transformer or other hook:

```go
// Cast IDatabaseConnInfo to an Iceberg connection
icebergConn, err := CastAsIcebergConnection(engine)
if err != nil {
    return fmt.Errorf("failed to cast to Iceberg connection: %v", err)
}

// icebergConn is of type models.DBConnector[*rest.Catalog] — unwrap the client via .Client
tbl, err := icebergConn.Client.LoadTable(ctx, iceberg.Identifier{"events", "page_views"}, nil)
```

The casting function type-asserts the engine against the `IIcebergConnector` capability interface (`GetIcebergCatalog()`) and fails if the engine isn't connected yet.

## Errors and Observability

Iceberg failures are logged with dedicated [EF codes](ef-codes.md):

| Code | Category |
|------|----------|
| `EF-E682` | Source: catalog/dispatch error (unknown capture method, or your `GenerateQuery`/`GenerateCDC` hook returned an error) |
| `EF-E683` | Source: scan/read error |
| `EF-E727` | Destination: catalog commit/create-table error |
| `EF-E728` | Destination: Parquet data-file write error |

A connection-level failure (network drop, timeout, refused or reset connection against the REST catalog or S3) is additionally classified as a connection error, which triggers the `EF-E301`–`EF-E306` connection handling and retry behavior rather than a plain read/write error.
