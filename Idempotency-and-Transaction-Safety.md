# Idempotency and Transaction Safety

## Objective

Ensure that the PostgreSQL ingestion pipeline can be executed repeatedly without creating duplicate records and that a failed load does not leave the target table in an inconsistent or empty state.

## Loading Strategy

The `orders` table uses a full-refresh strategy because the Olist dataset is a static historical snapshot.

The pipeline follows this flow:

```text
CSV
 ↓
Pandas
 ↓
TRUNCATE orders
 ↓
COPY
 ↓
PostgreSQL
```

The contract is:

> The `orders` table should represent exactly the current content of the source file.

## Idempotency

The ingestion process is idempotent because repeated executions with the same source file produce the same final state.

Example:

```text
First run  → 99,441 records
Second run → 99,441 records
Third run  → 99,441 records
```

The `TRUNCATE` operation removes the previous snapshot before loading the new one.

This prevents duplicate primary keys when the pipeline is executed again.

## Transaction Safety

`TRUNCATE` and `COPY` are executed inside the same PostgreSQL transaction.

The expected behavior is:

```text
BEGIN TRANSACTION
       │
       ├── TRUNCATE orders
       │
       ├── COPY data
       │
       └── COMMIT
```

If the `COPY` operation fails:

```text
BEGIN TRANSACTION
       │
       ├── TRUNCATE orders
       │
       ├── COPY
       │      ↓
       │     ERROR
       │
       └── ROLLBACK
              ↓
       Previous data remains
```

This provides atomicity: the refresh either succeeds completely or the previous state is preserved.

## Failure Test

A controlled failure was introduced after the `COPY` operation to verify the rollback behavior.

Before the test:

```text
orders = 99,441 records
```

After the intentional failure:

```sql
SELECT COUNT(*) FROM orders;
```

Result:

```text
99,441
```

This confirmed that the `TRUNCATE` was rolled back together with the failed transaction.

## Why This Matters

Without transaction protection, a failure after `TRUNCATE` could leave the target table empty:

```text
TRUNCATE
   ↓
COPY fails
   ↓
orders = 0
```

With transactional execution:

```text
TRUNCATE
   ↓
COPY fails
   ↓
ROLLBACK
   ↓
previous data preserved
```

This makes the ingestion process safer and more reliable.

## Current Strategy

The project currently uses:

* Full refresh
* PostgreSQL `TRUNCATE`
* PostgreSQL `COPY`
* Transactional execution
* Primary key protection
* Idempotent execution
* Controlled rollback validation

## Future Alternatives

For larger or continuously changing datasets, other strategies may be more appropriate:

* Incremental loading
* `INSERT ... ON CONFLICT`
* Staging tables
* `MERGE`
* Change Data Capture (CDC)

These approaches will be evaluated when the project evolves from a static historical dataset to a more realistic production-style pipeline.
