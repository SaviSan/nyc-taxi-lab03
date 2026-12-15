# NIBM Data Engineering — Lab 03 starter (classroom revision)

Lecture 04: incremental ingestion and change capture. Follow the separate LMS PDF.
Previous Lab 02 dbt models are supplied complete. Use a fresh `nyc_taxi_lab03` database.

All data are bundled synthetic CSV fixtures in `data/samples/` (three months, a zone lookup,
and corrected January). No TLC download or archive backfill is needed. `setup` copies
missing files into the ignored `data/raw/` cache and loads reference zones. `stage-correction`
replaces only the working January file. `restore-samples` restores working files but does
not change the database; use a fresh dedicated database for a complete replay.

From the root, copy `.env.example` to `.env`, configure credentials, create the database,
run `uv sync --project etl`, `uv sync --project dbt`, then:

```
uv run --project etl python etl/cli.py setup
```

Implement four TODOs using the PDF: decision policy, atomic write, bounded range loop,
CDC applier. Run `uv run --project etl python -m unittest discover -s tests -p "test_*.py"`.
The untouched starter deliberately fails four policy tests and the new pipeline TODOs.
The final expected sample totals after correction are 6 trips and 103.00 in fares.

Clear inherited DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD before dbt; run
`dbt debug` with the root `.env` and verify the connection fields before `dbt build`.
For CDC, run `sql/cdc_demo/setup.sql`, then `reset.sql` before seeding. Customer IDs
are immutable. The demo assumes sequential source transactions and one consumer.

Track bundled synthetic fixtures and code; never commit the working cache, credentials,
virtual environments, or LMS materials. Dependency installation may require internet;
the lab data path does not. The separate optional integration script needs a fresh
`nyc_taxi_lab03_test` database. No real TLC data or full historical archive is required.


## Lab 03 - Final Implementation Results

### Completed Implementation

- TODO 1: Checksum-based LOAD, SKIP and REPLACE decisions.
- TODO 2: Atomic monthly replacement and ledger updates.
- TODO 3: Inclusive bounded month-range loading.
- TODO 4: CDC event application and checkpoint management.

### Incremental Loading and Idempotency

The January sample contained four source rows, of which three
were accepted. February and March each contributed two valid
trips.

The original three-month load produced seven trips with a
total fare of 130.00.

Repeated loading of unchanged files returned SKIP without
changing the existing records or successful ledger entries.

Both February tip amounts were NULL, as expected.

### Failure Recovery

A simulated failure after DELETE was tested successfully.
The transaction rollback preserved the existing trip records
and successful ledger entries.

The failed attempt was recorded separately in
meta.ingestion_failures.

### Corrected January Dataset

The corrected January file was processed using REPLACE.
A subsequent rerun returned SKIP.

| Month | Loaded rows | Total fare |
|---|---:|---:|
| January 2024 (corrected) | 2 | 33.00 |
| February 2024 | 2 | 40.00 |
| March 2024 | 2 | 30.00 |
| Total | 6 | 103.00 |

The final bounded rerun returned SKIP for all three months.
Ledger reconciliation returned zero differences.

### dbt Verification

The dbt connection check passed successfully.

The dbt build completed with five models and twelve data
tests.

PASS=17, WARN=0, ERROR=0, SKIP=0.

| Data layer | Total trips | Total fare |
|---|---:|---:|
| Raw | 6 | 103.00 |
| Core | 6 | 103.00 |
| Mart | 6 | 103.00 |

The unknown March pickup location was retained as Unknown.

### Timestamp Watermark

The bounded timestamp query returned customers 102 and 103.

Using customer_id as a tie-breaker correctly returned
customer 103 when continuing from customer 102, even though
both customers had the same timestamp.

### Change Data Capture (CDC)

The initial CDC application produced three target customers
and checkpoint 3.

INSERT, UPDATE and DELETE events were captured successfully.

The rollback test preserved the original target records
and checkpoint 3.

The successful retry advanced the checkpoint to 6.
Running the applier again did not change the target records
or checkpoint.

| Customer ID | Final city |
|---|---|
| 101 | Colombo |
| 102 | Matara |
| 104 | Negombo |

Both source-to-target and target-to-source reconciliation
queries returned zero rows.

### Final Verification Results

- Python unit tests: 9 passed.
- dbt build: 17 successful operations.
- Loaded months: January to March 2024.
- Final trip count: 6.
- Final fare total: 103.00.
- Ledger reconciliation differences: 0.
- CDC checkpoint: 6.
- CDC reconciliation differences: 0.

### Reflection

1. A checksum identifies changes in a source file, but it
   cannot prevent partial database writes. Transactions are
   required to maintain consistency.

2. Timestamp polling can miss late-visible records and
   cannot independently detect hard deletes.

3. Destination writes and checkpoint updates should be
   atomic to prevent data loss or duplication during retries.

4. In a production environment, PostgreSQL logical decoding
   and a CDC connector such as Debezium could replace the
   classroom trigger-based CDC mechanism.

A source row number represents a position within a particular
file version rather than a permanent real-world trip identity.

The sample-based exercises were completed using the supplied
synthetic datasets.
