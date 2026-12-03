# Transformer

Transformers are the core processing units in ETL pipelines that modify, enrich, or filter data records as they flow from source to destination. They provide the "T" (Transform) in your ETL workflow, allowing you to implement custom business logic for data processing.

## Overview

A transformer acts as a middleware function that receives a data record, processes it according to your requirements, and returns the transformed result. Each record flows through the transformer sequentially, making it ideal for data validation, enrichment, formatting, and conditional processing.

## Design Principles

When building transformers, consider these approaches for optimal reusability:

- **Generic Transformers**: Create reusable transformers that can work across multiple pipelines with similar data patterns
- **Pipeline-Specific Transformers**: Build specialized transformers for unique business logic that's tied to a specific data flow
- **Composable Logic**: Design transformers that can be easily combined or extended for complex processing requirements

## Transformer Specification

Your transformer function must implement the following signature:

```go
func Transformer(param *models.TransformerProps) ([]*models.Record, error)
```

A transformer is a multi-output step: it returns a *slice* of records, not one. A pipeline can chain several transformers one after another, and they run as a flat-map — every record a step outputs feeds into the next step independently, so the set of records in flight can expand (or shrink) at any point in the chain, not only at the end.

### Parameters

The `TransformerProps` struct provides access to:

```go
type TransformerProps struct {
	State              IPipelineRuntimeState
	Record             *models.Record
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

`Record` wraps the data flowing through the pipeline:

```go
type Record struct {
	Data          map[string]any     // User-facing data that goes through transformations
	Meta          map[string]any     // Internal metadata preserved throughout the pipeline
	OutcomeError  error              // Set by the framework after transform/destination; always nil here
	OutcomeStatus RecordResultStatus // Set by the framework after transform/destination; always RecordResultUnset here
}
```

`OutcomeError` and `OutcomeStatus` are populated by the framework only after a record leaves the transform stage (see the [checkpoint](checkpoint-hook.md) and [backlog](backlog-hook.md) hooks) — never read or write them from a transformer.

`IPipelineRuntimeState` is a restricted, safe view of the running pipeline exposed to callbacks. It provides observable properties and controlled write operations:

```go
type IPipelineRuntimeState interface {
	GetName() string                       // Pipeline name
	GetFlowName() string                   // Parent flow name
	GetReplicaProps() map[string]any       // Shard/replica metadata
	GetLogger() ILoggerContract            // Structured logger
	GetDestinationWriteBatchSize() int     // Current batch size
}
```

### Return Values

Each record you receive can turn into zero, one, or many output records:

- **Drop**: Return `nil, nil` (or `[]*models.Record{}, nil`) to drop the record — it does not reach the next step or the destination.
- **Pass through / transform**: Return a one-element slice, `[]*models.Record{rec}, nil` — the usual case, equivalent to the old single-record return.
- **Fan out**: Return a multi-element slice to turn one input record into several output records — each one flows forward independently from here on.
- **Error**: Return `nil, error` to fail *that one record* — it is tagged with `OutcomeError`/`OutcomeStatus: RecordResultNotAttempted` and dropped from the set. A failure in one record never affects its siblings or other records already in flight; there's no shared fate.

Every record that survives the full transformer chain is stamped with a 0-based index (`Meta["_transform_index"]`) marking its position among that source record's final output — so a checkpoint or backlog hook downstream can tell which records came from the same input and in what order. Each surviving record gets its own `Meta` map (copied, not shared) before that index is set, so fanning the same record out multiple times never lets one sibling's stamp overwrite another's.

## Implementation Example

```go
func Transformer(param *models.TransformerProps) ([]*models.Record, error) {
    rec := param.Record.Data

    // Drop records without required fields
    email, exists := rec["email"]
    if !exists || email == "" {
        return nil, nil
    }

    // Transform and enrich the record
    transformed := map[string]any{
        "customer_id": rec["id"],
        "email":       strings.ToLower(email.(string)),
        "full_name":   fmt.Sprintf("%s %s", rec["first_name"], rec["last_name"]),
        "created_at":  time.Now().UTC(),
    }

    // Add computed fields
    if phone, ok := rec["phone"].(string); ok && phone != "" {
        transformed["has_phone"] = true
        transformed["phone_formatted"] = formatPhoneNumber(phone)
    }

    out := &models.Record{Data: transformed, Meta: param.Record.Meta}

    // Fan out: emit the record twice when it needs a duplicate downstream (e.g. two destinations
    // via two pipelines isn't possible from here, but splitting one record into several rows is).
    if dup, ok := rec["duplicate"].(bool); ok && dup {
        return []*models.Record{out, out}, nil
    }

    return []*models.Record{out}, nil
}

func formatPhoneNumber(phone string) string {
    digits := regexp.MustCompile(`\D`).ReplaceAllString(phone, "")
    if len(digits) == 10 {
        return fmt.Sprintf("(%s) %s-%s", digits[0:3], digits[3:6], digits[6:10])
    }
    return phone
}
```

## Creating a Transformer

### Step 1: Navigate to Transformers
In the left navigation panel, click on **Transformers** to access the transformer management interface.

### Step 2: Create New Transformer
1. Click **Create Transformer**
2. Provide a unique name for your transformer (e.g., `customer-data-enricher`)
3. Add an optional description explaining the transformer's purpose

### Step 3: Implement Your Logic
The code editor will present you with a template function. Replace the template with your custom transformation logic following the specification above.

## Best Practices

- **Error Handling**: Always validate input data and handle potential errors gracefully
- **Logging**: Use structured logging to track transformation progress and debug issues
- **Performance**: Avoid heavy computations; consider caching frequently used data
- **Idempotency**: Design transformers to produce consistent results when run multiple times
- **Documentation**: Add comments explaining complex business logic for maintainability