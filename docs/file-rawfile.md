# Raw File

Raw File is the one File-category connector that never parses a row: one record is always one whole, opaque file. There is no delimiter, no header, no schema — a record's `Data` is just the file's name and its raw bytes. Use it for anything a format-aware connector would otherwise have to pass through unparsed: offloaded API payloads, logs, images, archives, or any file whose structure ETLFunnel does not need to understand.

## Source Operations

Raw File sources support the same two extraction approaches as every other file connector, through this interface:

```go
type IClientDBRawFileSource interface {
    GenerateScan(param *models.RawFileSourceScan) (*models.RawFileSourceScanOptions, error)
    FetchRecords(param *models.RawFileSourceFetch) <-chan *models.Record
}
```

- **Full Scan** - The engine reads each configured file whole and delivers it as one record — no client code required
- **User-Defined** - Gives clients full control; the engine still calls `GenerateScan` first to resolve the file list, then hands your `FetchRecords` implementation the raw `*os.File` for each part in turn

### Source Configuration Structure

```go
type RawFileSourceScan struct {
    State              IPipelineRuntimeState
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}

type RawFileSourceFetch struct {
    State              IPipelineRuntimeState
    SourceDBConn       *os.File
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}

type RawFileSourceScanOptions struct {
    Files          []string
    StartAfterPart int
}
```

Unlike every other File source, there is no row to count or skip within a file — a whole file is already one record — so `RawFileSourceScanOptions` has no `RowLimit` or `StartAfterRow`. `StartAfterPart` is the only resume point.

### Full-Scan Record Shape

A full-scan read does not stream parsed columns: each delivered record's `Data` carries exactly two keys, and `Meta` carries only the file's position (no per-row index, since there are no rows):

| `Data` key | Value |
|---|---|
| `name` | The file's name, as given in `Files` |
| `body` | The file's full contents, as `[]byte` |

| Meta key | Constant | Description |
|---|---|---|
| `_file_part` | `models.MetaFilePart` | 0-based index into `Files` |

### Example Source

```go
func (c *IUseConnector) GenerateScan(param *models.RawFileSourceScan) (*models.RawFileSourceScanOptions, error) {
    return &models.RawFileSourceScanOptions{
        Files: []string{"payload_2024.bin", "payload_2025.bin"},
    }, nil
}

// FetchRecords is only invoked in user-defined capture mode.
func (c *IUseConnector) FetchRecords(param *models.RawFileSourceFetch) <-chan *models.Record {
    ch := make(chan *models.Record)

    go func() {
        defer close(ch)

        body, err := io.ReadAll(param.SourceDBConn)
        if err != nil {
            return
        }
        ch <- &models.Record{Data: map[string]any{"body": body}}
    }()

    return ch
}
```

## Destination Operations

Raw File destinations write each record's bytes back out as a file, in one of two modes.

### Data Loading Capabilities

```go
type IClientDBRawFileDest interface {
    GenerateQuery(param *models.RawFileDestQuery) ([]*models.RawFileDestWritePayload, error)
    GenerateOptions(param *models.RawFileDestQuery) (*models.RawFileDestOptions, error)
}
```

- **Batch Processing** - Receives a batch of records and returns one write payload per record
- **Options Generation** - A one-time hook, called before the pipeline starts writing, that controls the write mode, naming, extension, and (in zip mode) part-rotation behavior

### Destination Configuration Structure

```go
type RawFileDestQuery struct {
    State              IPipelineRuntimeState
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
    Records            []*Record
}

type RawFileArchiveFormat string

const (
    RawFileArchiveFormatNone RawFileArchiveFormat = ""
    RawFileArchiveFormatZip  RawFileArchiveFormat = "zip"
)

type RawFileDestOptions struct {
    WriteMode     WriteMode
    FilePrefix    string
    Extension     string
    ArchiveFormat RawFileArchiveFormat

    // MaxRecordsPerPart and MaxBytesPerPart apply only when ArchiveFormat is
    // RawFileArchiveFormatZip; both zero means unlimited (one zip for the whole run).
    MaxRecordsPerPart int
    MaxBytesPerPart   int64
}

type RawFileDestWritePayload struct {
    Body []byte
}
```

This structure manages:

- **Records Processing** - Handles a batch of `*models.Record` for transformation and loading
- **Extension** - Every other File destination has its extension (`.csv`, `.json`, ...) baked into its own package; Raw File has no format of its own, so `Extension` is part of the run's configuration instead. A value with or without a leading dot works the same (`"bin"` and `".bin"` produce identical output names)
- **Write Mode A** (`ArchiveFormat: ""`, the zero value) - One record, one output file. Nothing is kept open between writes; each payload is a complete `os.WriteFile`
- **Write Mode B** (`ArchiveFormat: "zip"`) - Records are batched as entries inside one zip, which rolls over to a new part once `MaxRecordsPerPart` or `MaxBytesPerPart` would be exceeded by adding the next entry — whichever threshold is hit first. A zip writer stays open across writes, the same way CSV keeps a `csv.Writer` open across flushes

Both modes share the same Spark/Hive-style `<FilePrefix>-00000<ext>` naming every other File destination uses (`FilePrefix: ""` resolves to `"part"`). In zip mode, that sequence names the zip container; entries inside it get their own sequence, local to that container and reset to `0` per container. Neither mode ever takes a caller-supplied name — an original filename arriving through `Data["name"]` on the source side does not survive as the output name on the destination side. If that identity must survive a round trip, carry it inside `Body` itself (or alongside it) in your own transformer.

### Example Destination

```go
func (c *IUseConnector) GenerateOptions(param *models.RawFileDestQuery) (*models.RawFileDestOptions, error) {
    return &models.RawFileDestOptions{
        FilePrefix:        "archive",
        Extension:         ".bin",
        ArchiveFormat:     models.RawFileArchiveFormatZip,
        MaxRecordsPerPart: 10000,
        MaxBytesPerPart:   100 * 1024 * 1024, // 100 MB
    }, nil
}

func (c *IUseConnector) GenerateQuery(param *models.RawFileDestQuery) ([]*models.RawFileDestWritePayload, error) {
    payloads := make([]*models.RawFileDestWritePayload, 0, len(param.Records))

    for _, rec := range param.Records {
        body, _ := rec.Data["body"].([]byte)
        payloads = append(payloads, &models.RawFileDestWritePayload{Body: body})
    }

    return payloads, nil
}
```

## Connection Casting

Use the `cast/rawfile` helper to resolve a generic `IDatabaseConnInfo` (e.g. an auxiliary connection) to its Raw File source's configured base directory:

```go
import castrawfile "etlfunnel/execution/cast/rawfile"

// Cast IDatabaseConnInfo to a Raw File connector
rawConn, err := castrawfile.CastAsRawFileConnection(engine)
if err != nil {
    return fmt.Errorf("failed to cast to Raw File connection: %v", err)
}

// rawConn is of type models.FileConnector — Directory is the connect-time-
// resolved base directory, not a file handle
path := filepath.Join(rawConn.Directory, "archive.bin")
```

:::tip Connection Casting
`FetchRecords` already receives the concrete `*os.File` for the file currently being streamed via `SourceDBConn` — you only need `CastAsRawFileConnection` when working with a Raw File connection reached through `AuxiliaryDBConnMap`, and it resolves the connector's base directory, not a specific file handle.
:::
