# Architecture Deep Dive

ETLFunnel is built around a clean separation between two planes of execution: the **Data Plane** and the **Control Plane**. Understanding this split is the mental model that makes everything else in these docs click.

## The Two Planes

ETLFunnel divides pipeline execution into two distinct layers that operate at different levels of the pipeline lifecycle.

<img src="img/pipeline_architecture.svg" alt="Pipeline" height="300" />
---

## The Data Plane

The Data Plane is everything that runs **per record**, on every piece of data that moves through the pipeline. These are your hot-path hooks — they execute repeatedly, potentially millions of times, for the lifetime of a pipeline run.

### What lives here

**Connector Entities (Source & Destination)**  
These define *how* data is read from a source and written to a destination. A source connector entity streams records into the pipeline one at a time (or in batches via channels). A destination connector entity generates the write operation for each incoming record. They sit at both ends of the data path.

**Transformer**  
Receives a `*models.TransformerProps` whose `Record` field wraps the record as `Data map[string]any` plus `Meta map[string]any` (engine-internal position/cursor bookkeeping, e.g. CDC resume state). Applies your business logic — field remapping, enrichment, validation, filtering — against `Record.Data` and returns `[]*models.Record`, not a single record: zero elements drops it, one passes it through, several fan it out. Transformers chain sequentially as a flat-map; every record one step outputs feeds into the next step independently, so the set in flight can expand or shrink at any point in the chain. Always carry `Meta` forward on each record you return (e.g. `&models.Record{Data: out, Meta: param.Record.Meta}`) — dropping it discards any resume/cursor state the source attached. See [Transformer](transformer-hook.md) for the full return-value contract.

**Checkpoint**  
Fires automatically every time the pipeline successfully commits data to the destination, whether in bulk or individually. Used to track progress, maintain audit logs, and enable restart-from-position on failure. It is triggered *after* a successful write.

**Backlog**  
The mirror of Checkpoint — fires when a write *fails*. Receives the failed records so you can store them for retry, alert on them, or route them elsewhere. Ensures no data silently disappears on destination errors.

**Termination Rule**  
For streaming or event-driven pipelines that don't have a natural end, Termination Rules define the exit conditions: max records processed, idle timeout, max wall-clock time, or custom logic. Evaluated at a configured interval while the pipeline is running.

### The record lifecycle

A single record passes through the data plane like this:

```
Source Connector Entity
        │
        ▼
  Transformer #1
        │
        ▼
  Transformer #2 ... (N transformers)
        │
        ▼
Destination Connector Entity ──► success ──► Checkpoint
                             └──► failure ──► Backlog
```

Every hook in this chain is code you write. The engine wires them together and calls them in order.

---

## The Control Plane

The Control Plane is everything that shapes **how the pipeline runs**, operating above or before the data path. Control plane components don't process individual records — they determine the structure, scale, and shared utilities of the execution environment.

### What lives here

**Orchestrator**  
Runs as a pre-step, before any data flows. Given a set of pipeline entities, it decides how many replicas should exist and what parameters each replica gets. This is where you implement hardware-aware scaling (split by CPU cores) or data-aware partitioning (split a 100M-row table into 4 parallel workers). The data plane runs *inside* each replica the orchestrator produces.

**Destination Write Rule**  
A control-plane hook that lets you dynamically adjust the number of records written to the destination per batch while the pipeline is actively running. Rather than committing to a fixed batch size at startup, you can respond in real time to throughput signals, idle periods, or any external condition. The hook runs on its own independent ticker and never blocks the main record-processing loop.

**User Libraries**  
Shared Go code — constants, validators, API clients, helper functions — that lives in a centralized workspace and is importable by any hook across any pipeline. Not per-record logic itself, but the utilities that per-record logic depends on.

**Flow & Collection Topology**  
Flows define the wiring: one source database, one destination database, and the pipelines that connect them. Collections group multiple flows that share the same source and destination *types*, so you can manage them as a unit. These are structural definitions, not executable hooks.

**Connector Hub**  
The central registry of database connections — credentials, hosts, ports, SSL config, processing strategy. Every connector entity and every pipeline references connections from the Hub. It's infrastructure configuration, not runtime logic.

### Why the separation matters

Consider a pipeline syncing a 50-million-row Postgres table to Elasticsearch, running on a 16-core machine.

Without a control plane concept, you'd hard-code parallelism into the pipeline itself — messy, non-portable, and wrong.

With ETLFunnel's model:

1. The **Orchestrator** (control plane) inspects the table row count and CPU count at startup, then produces 8 pipeline replicas, each responsible for a partition.
2. Each replica runs its own **data plane** — its own connector entities, transformers, checkpoints, and backlog hooks — independently and in parallel.
3. The **data plane hooks** stay simple and stateless, written as if they handle a single record. The orchestrator handles the scale.

The result is a clean boundary: control plane code thinks about *topology and scale*, data plane code thinks about *one record at a time*.

---

## The Three-Tier Resource Model

Underneath both planes, ETLFunnel organizes your data infrastructure into three tiers:

| Tier | Resource | Represents |
|------|----------|------------|
| Database Layer | Collection | A group of flows sharing the same source/dest DB types |
| Schema Layer | Flow | A source DB + destination DB + N pipelines |
| Entity Layer | Pipeline | One source entity + one dest entity + transformers + hooks |

A **Pipeline** is the atomic unit — it has exactly one source connector entity, one destination connector entity, any number of transformers, and optionally a checkpoint, backlog, and termination rule. Everything in the data plane belongs to a pipeline.

A **Flow** groups pipelines that share the same database connections. Think of it like a schema — all the pipelines inside one flow read from the same source database and write to the same destination database.

A **Collection** groups flows that share the same *types* of source and destination. If you're syncing 20 PostgreSQL schemas to Elasticsearch, each schema gets its own flow, and all 20 flows belong to one collection. You can start, stop, and monitor them as a unit.

---

## Putting It Together: A Complete Example

Imagine you're building a real-time sync from a PostgreSQL production database to Elasticsearch for search.

**Topology (control plane)**
- One **Collection**: `ecommerce_sync`
- Three **Flows**: `users_flow`, `orders_flow`, `products_flow`
- Each flow has one **Pipeline** per table

**Scale (control plane)**
- An **Orchestrator** on each flow inspects row counts at startup and produces 1–4 replicas per pipeline depending on table size

**Data movement (data plane, per pipeline)**
- **Source Connector Entity**: generates a `SELECT` query or WAL slot to stream rows from Postgres
- **Transformer**: normalizes field names, hashes PII, enriches with lookup data from a Redis auxiliary DB
- **Destination Connector Entity**: generates the Elasticsearch index operation for each document
- **Destination Write Rule**: starts at batch size 50; scales up to 200 during high-throughput bursts and drops to 1 during idle periods to flush held records promptly without waiting for the batch to fill
- **Checkpoint**: writes the last processed `updated_at` timestamp to a tracking table so restarts resume mid-stream
- **Backlog**: on write failure, inserts the failed document into a `failed_records` MySQL table for retry
- **Termination Rule**: not used here — batch pipeline, exits naturally when the query is exhausted

**Shared code (control plane)**
- **User Libraries**: `PIIHasher`, `ElasticDocBuilder`, and `PhoneFormatter` utilities shared across all three flows

This is ETLFunnel's full model. Every feature in these docs maps to one of these layers.

---

## Beyond the Planes: How Changes Are Delivered

The two planes describe how a pipeline *runs*. A third concern is how a pipeline *changes* safely over time, and it sits around the planes rather than inside them.

- **Workspace.** Everything above lives in a workspace, one project. People are assigned to workspaces, each with a group that decides what they can do there. See [Workspaces](./workspaces).
- **Draft and review.** Edits are made on private drafts, grouped into change sets, and merge into **dev**, the current approved version, only when a reviewer approves. See [Drafts and Change Sets](./drafts-and-change-sets).
- **Package.** A package is a frozen snapshot of the logic in the whole workspace. It holds no database connections. See [Packages](./packages).
- **Stages.** A package is promoted into **Staging** and then **Production**. Each stage has its own databases, runners and owners, runs one package, and ends with a sign-off. Production's schedules run the last package signed off there. See [Stages](./stages) and [Sign-off](./sign-off).
- **Runners.** Each runner is tagged for one purpose (your own work, dev, staging or production), so a job only runs on a runner meant for its stage.

The server coordinates all of this, and runners execute only what the rules allow. See **[How a Change Reaches Production](./delivery-overview)**.
