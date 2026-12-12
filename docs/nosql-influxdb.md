# InfluxDB

InfluxDB is a time-series database, available as three distinct connectors — **1.x**, **2.x**, and **3.x** — because each major version changed its wire client, its query language, and (for 2.x) its addressing model enough that they don't share a connection config or client type. Pick the version that matches your InfluxDB server; there is no auto-detection. All three work as both a source and a destination.

| Version | Query language | Addressing |
|---|---|---|
| 1.x | InfluxQL | Database |
| 2.x | Flux | Organization + Bucket |
| 3.x | SQL (default) or InfluxQL | Database |

## InfluxDB 1.x

### Connection Configuration

| Parameter | Type | Required | Description |
|-----------|------|----------|--------------|
| Host | Text | Yes | Server host |
| Port | Number | Yes | HTTP API port, usually `8086` |
| Database | Text | Yes | The one coarse namespace a connection queries or writes against — there is no separate "measurement" field here; a query names its own measurement in its InfluxQL text, and a write names it per record (see below) |
| Username | Text | No | |
| Password | Password | No | |
| Use TLS | Switch | No | |

## InfluxDB 2.x

### Connection Configuration

| Parameter | Type | Required | Description |
|-----------|------|----------|--------------|
| Host | Text | Yes | Server host |
| Port | Number | Yes | HTTP API port, usually `8086` |
| Token | Password | Yes | API token, replaces 1.x's username/password |
| Organization | Text | Yes | The namespace a connection needs to construct a read or write handle at all |
| Use TLS | Switch | No | |

There is no Bucket field on the connection — a 2.x write handle is scoped to one bucket at a time, so Bucket is per-record data (see `InfluxDB2DestQueryPayload` below), not connection config.

## InfluxDB 3.x

### Connection Configuration

| Parameter | Type | Required | Description |
|-----------|------|----------|--------------|
| Host | Text | Yes | Server host |
| Port | Number | Yes | HTTP API port, usually `8181` |
| Token | Password | Yes | API token |
| Database | Text | Yes | |
| Use TLS | Switch | No | |

## Source Operations

Each version's source interface is the same shape — one query-generation method plus the always-available record-fetching escape hatch — just with a different query language:

```go
type IClientDBInfluxDBSource interface {
    GenerateQuery(param *models.InfluxSourceQuery) (*models.InfluxSourceQueryOptions, error)
    FetchRecords(param *models.InfluxSourceFetch) <-chan *models.Record
}

type InfluxSourceQueryOptions struct {
    Query string // InfluxQL
}
```

2.x's shape is identical, just Flux text instead of InfluxQL:

```go
type InfluxDB2SourceQueryOptions struct {
    Query string // Flux
}
```

3.x adds a `Language` field — the v3 client accepts either of InfluxDB's two query languages, defaulting to SQL when left empty:

```go
type InfluxDB3SourceQueryOptions struct {
    Query    string
    Language InfluxDB3QueryLanguage // "sql" (default) or "influxql"
}
```

None of the three has a split/range field for parallel reads — a replica that wants a bounded time range builds it into its own `Query` text from `ctx.State.GetReplicaProps()`, the same way any query-based connector's replicas divide a full scan.

### Example Source (1.x)

```go
func (c *IUseConnector) GenerateQuery(param *models.InfluxSourceQuery) (*models.InfluxSourceQueryOptions, error) {
    query := fmt.Sprintf("SELECT * FROM %s WHERE time >= now() - 1h", param.State.GetName())
    return &models.InfluxSourceQueryOptions{Query: query}, nil
}
```

## Destination Operations

Each version's destination interface takes a batch of records and returns the points to write, plus connector-wide write options:

```go
type IClientDBInfluxDBDest interface {
    GenerateQuery(param *models.InfluxDestQuery) ([]*models.InfluxDestQueryPayload, error)
    GenerateOptions(param *models.InfluxDestQuery) (*models.InfluxDestOptions, error)
}
```

**1.x** — `Measurement` is the per-record logical target, so one batch can fan out across several measurements in a single write call:

```go
type InfluxDestQueryPayload struct {
    Measurement string
    Tags        map[string]string
    Fields      map[string]any
    Timestamp   time.Time
}

// Flat, not per-measurement: the 1.x write API takes RetentionPolicy/Precision
// once per Write call for the whole batch.
type InfluxDestOptions struct {
    RetentionPolicy string
    Precision       string
}
```

All points in a batch go into one `client.BatchPointsConfig` and one `Write` call — the whole batch succeeds or fails together.

**2.x** — `Bucket` is the per-record target, since a 2.x write handle is scoped to one bucket:

```go
type InfluxDB2DestQueryPayload struct {
    Bucket      string
    Measurement string
    Tags        map[string]string
    Fields      map[string]any
    Timestamp   time.Time
}

type InfluxDB2DestOptions struct {
    Precision time.Duration
}
```

:::info Per-bucket writes, not one write for the whole batch
Points are grouped by `Bucket` and written with one `WritePoint` call per distinct bucket in the batch. A batch touching three buckets makes three write calls — if the second fails, the first bucket's points are already durable and the third's are never attempted. This is different from 1.x and 3.x, where the whole batch goes through a single write call.
:::

**3.x** — `Table` is 3.x's rename of "measurement":

```go
type InfluxDB3DestQueryPayload struct {
    Table     string
    Tags      map[string]string
    Fields    map[string]any
    Timestamp time.Time
}

// NoSync trades persistence confirmation for write speed (self-managed
// Core/Enterprise only); it requires the v2 write API path to be off.
type InfluxDB3DestOptions struct {
    NoSync bool
}
```

3.x writes the whole batch in a single `WritePoints` call, same all-or-nothing shape as 1.x.

### Example Destination (1.x)

```go
func (c *IUseConnector) GenerateQuery(param *models.InfluxDestQuery) ([]*models.InfluxDestQueryPayload, error) {
    payloads := make([]*models.InfluxDestQueryPayload, 0, len(param.Records))
    for _, rec := range param.Records {
        payloads = append(payloads, &models.InfluxDestQueryPayload{
            Measurement: param.State.GetName(),
            Tags:        map[string]string{"source": "etl"},
            Fields:      rec.Data,
            Timestamp:   time.Now(),
        })
    }
    return payloads, nil
}
```

## Database Connection Casting

Each version has its own cast package, since each has its own client type:

```go
// 1.x — cast to github.com/influxdata/influxdb1-client/v2.Client
influxConn, err := CastAsInfluxDBConnection(engine)

// 2.x — cast to github.com/influxdata/influxdb-client-go/v2.Client
influx2Conn, err := CastAsInfluxDB2Connection(engine)

// 3.x — cast to *github.com/InfluxCommunity/influxdb3-go/v2/influxdb3.Client
influx3Conn, err := CastAsInfluxDB3Connection(engine)
```

Each unwraps the version-specific client via `.Client` on the returned `models.DBConnector[...]`, and each fails if that version's engine isn't connected yet.

## Errors and Observability

| Code | Version | Category |
|------|---------|----------|
| `EF-E685` | 1.x | Source: query read error |
| `EF-E687` | 2.x | Source: query read error |
| `EF-E688` | 3.x | Source: query read error |
| `EF-E731` | 1.x | Destination: write/batch-points error |
| `EF-E734` | 2.x | Destination: write error |
| `EF-E735` | 3.x | Destination: write error |

None of the three has a dispatch/config code of its own — an invalid `GenerateQuery` result or a bad `Language` value on 3.x surfaces through the same read-error code as a failed query, not a separate one. A connection-level failure (network drop, timeout, refused or reset connection) is additionally classified as a connection error, which triggers the `EF-E301`–`EF-E306` connection handling and retry behavior rather than a plain read/write error.
