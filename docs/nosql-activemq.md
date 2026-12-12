# ActiveMQ

Apache ActiveMQ (Classic or Artemis) connects over **AMQP 1.0**, the single
address-attach model the protocol has for both point-to-point and pub/sub —
unlike [RabbitMQ](nosql-rabbitmq.md)'s separate exchange/queue/routing-key
trio, ActiveMQ collapses everything into one **address** plus a
**routing type** (`queue` for Artemis ANYCAST, `topic` for MULTICAST).
It works as both a source and a destination.

## Connection Configuration

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Host | Text | Yes | Broker host |
| Port | Number | Yes | AMQP 1.0 port, usually `5672` |
| Username | Text | No | Broker user |
| Password | Password | No | Password for that user |
| Use TLS | Switch | No | Connect over AMQPS |

## Source Operations

### Data Extraction Methods

```go
type IClientDBActiveMQSource interface {
    GenerateAddress(param *models.ActiveMQSourceAddress) (*models.ActiveMQSourceOptions, error)
    FetchRecords(param *models.ActiveMQSourceFetch) <-chan *models.Record
}
```

- **Address** — one method covers both a queue read and a topic read; which
  one happens is decided by `RoutingType` on the options you return, not by a
  separate method per routing type.
- **Record Fetching** — full control over the read, given the raw AMQP 1.0
  connection.

### Source Configuration Structure

```go
type ActiveMQSourceAddress struct {
    State              IPipelineRuntimeState
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}

type ActiveMQSourceOptions struct {
    ParseFn             func(ActiveMQRawMessage) (map[string]any, error)
    Address             string
    RoutingType         ActiveMQRoutingType // "queue" or "topic"
    DurableSubscription string              // topic only; empty for a queue or non-durable topic read
    Credit              int32               // AMQP 1.0 link-credit; <= 0 defaults to 1
    DrainToEmpty        bool                // end once messages ready at start are delivered
    Ack                 ActiveMQAckMode
}

type ActiveMQSourceFetch struct {
    State              IPipelineRuntimeState
    SourceDBConn       *activemq.Conn
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}

type ActiveMQRawMessage struct {
    Body                  []byte
    ApplicationProperties map[string]any
    ContentType           string
    Address               string
}
```

`ActiveMQAckMode` is `ActiveMQAckAfterCommit` (default — a message is only
acknowledged once the destination has durably committed it, via
`CommitHook`), `ActiveMQAckNone`, or `ActiveMQAckAuto` (settled at receive
time). `Credit` is AMQP 1.0's link-credit equivalent of RabbitMQ's
`PrefetchCount`. There is no generic queue-depth query in the protocol, so
`DrainToEmpty` is implemented via link-credit draining rather than checking
depth.

### Example Source

```go
func (c *IUseConnector) GenerateAddress(param *models.ActiveMQSourceAddress) (*models.ActiveMQSourceOptions, error) {
    return &models.ActiveMQSourceOptions{
        Address:     "orders.in",
        RoutingType: models.ActiveMQRoutingTypeQueue,
        Credit:      50,
        Ack:         models.ActiveMQAckAfterCommit,
        ParseFn: func(msg models.ActiveMQRawMessage) (map[string]any, error) {
            var data map[string]any
            if err := json.Unmarshal(msg.Body, &data); err != nil {
                return nil, err
            }
            return data, nil
        },
    }, nil
}
```

## Destination Operations

```go
type IClientDBActiveMQDest interface {
    GenerateQuery(param *models.ActiveMQDestQuery) ([]*models.ActiveMQDestQueryPayload, error)
    GenerateOptions(param *models.ActiveMQDestQuery) (*models.ActiveMQDestOptions, error)
}

type ActiveMQDestQuery struct {
    State              IPipelineRuntimeState
    AuxiliaryDBConnMap map[string]IDatabaseConnInfo
    Records            []*Record
}

type ActiveMQDestQueryPayload struct {
    Address               string
    RoutingType           ActiveMQRoutingType
    Body                  []byte
    ApplicationProperties map[string]any
    ContentType           string
    Durable               bool
}

type ActiveMQDestOptions struct{}
```

Return one payload per message to send. `Address` is the per-record logical
target, so a single connector instance can fan out across many
queues/topics in one batch — the single-field collapse of RabbitMQ's
`ExchangeName`/`RoutingKey`/`QueueName` trio. `GenerateOptions` has no fields
to set.

### Example Destination

```go
func (d *IUseConnector) GenerateQuery(param *models.ActiveMQDestQuery) ([]*models.ActiveMQDestQueryPayload, error) {
    out := make([]*models.ActiveMQDestQueryPayload, 0, len(param.Records))
    for _, r := range param.Records {
        body, err := json.Marshal(r.Data)
        if err != nil {
            return nil, err
        }
        out = append(out, &models.ActiveMQDestQueryPayload{
            Address:     "orders.out",
            RoutingType: models.ActiveMQRoutingTypeQueue,
            ContentType: "application/json",
            Durable:     true,
            Body:        body,
        })
    }
    return out, nil
}
```

## Database Connection Casting

An ActiveMQ connection reached through `AuxiliaryHub` can be cast to its raw
AMQP 1.0 connection from a transformer or other hook:

```go
activemqConn, err := CastAsActiveMQConnection(engine)
if err != nil {
    return fmt.Errorf("failed to cast to ActiveMQ connection: %v", err)
}

// activemqConn is models.DBConnector[*amqp.Conn] — unwrap via .Client
```

## Errors and Observability

ActiveMQ failures are logged with dedicated [EF codes](ef-codes.md):

| Code | Category |
|------|----------|
| `EF-E678` | Source: dispatch error |
| `EF-E679` | Source: consume/capture error |
| `EF-E680` | Source: disposition/ack error |
| `EF-E681` | Source: parse error (a `ParseFn` you author returning an error surfaces here) |
| `EF-E726` | Destination: execute/send error |

A connection-level failure (network drop, timeout, refused or reset
connection) is additionally classified as a connection error, which triggers
the `EF-E301`–`EF-E306` connection handling and retry behavior rather than a
plain read/write error.
