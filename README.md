# SEG2102---Database-Management-System
Benchmarking database encryption and access control across PostgreSQL and MongoDB.

This project compares plaintext and encrypted customer data using:

- **PostgreSQL** for SQL-based encryption and role-based access control (RBAC)
- **MongoDB** for application-level field encryption and indexed blind-hash searches

It measures insert cost, read/decryption latency, storage overhead, and the protection provided by a low-privilege database role or masked view.

## Repository files

| File | Database | Purpose |
| --- | --- | --- |
| `mongodb_encryption_benchmark.py` | MongoDB | Benchmarks plaintext storage against AES-256-GCM field encryption and HMAC-SHA256 searchable fields |
| `postgresql_encryption_rbac_benchmark_script.sql` | PostgreSQL | Benchmarks plaintext storage against `pgcrypto` encryption and demonstrates RBAC through a masked view |

## Benchmark design

Both components generate 10,000 synthetic customer records and compare:

| Metric | MongoDB script | PostgreSQL script |
| --- | --- | --- |
| Insert performance | Plain and encrypted `insert_many` operations | Plain and encrypted bulk `INSERT` statements |
| Read/decryption performance | 100 indexed exact-match lookups | `EXPLAIN ANALYZE` for a region-filtered query |
| Storage overhead | MongoDB collection `storageSize` | PostgreSQL total table and index size |
| Access control | Script-level encrypted document fields | `analyst_readonly` role with a masked view |

The PostgreSQL script also keeps indexes on the non-sensitive `region` column so that filtered reads remain practical. Sensitive fields are not indexed in their plaintext form.

## Prerequisites

### MongoDB

- MongoDB running locally or a reachable MongoDB deployment
- Python 3.9 or newer
- Python packages:

```bash
pip install pymongo cryptography faker
```

### PostgreSQL

- PostgreSQL with permission to install extensions
- `pgcrypto` available
- A SQL client such as `psql`, pgAdmin, or DBeaver
- Permission to create tables, indexes, roles, views, and extensions

## MongoDB setup and run

Place `mongodb_encryption_benchmark.py` in the project root, then start MongoDB.

The script defaults to:

```text
mongodb://localhost:27017/
```

Override the connection URI when needed:

```bash
export MONGO_URI="mongodb://localhost:27017/"
python mongodb_encryption_benchmark.py
```

On Windows PowerShell:

```powershell
$env:MONGO_URI="mongodb://localhost:27017/"
python mongodb_encryption_benchmark.py
```

The script drops and recreates:

- `customers_plain`
- `customers_encrypted`

It uses:

- AES-256-GCM for application-level field encryption
- A random 12-byte nonce for every encrypted value
- HMAC-SHA256 blind indexes for searchable email equality lookups
- An indexed B-tree on `email`/`email_hash`

The random AES and HMAC keys are generated when the script starts. This is suitable for a temporary benchmark, but a production system must keep keys in a key-management service or another secured key store and use a stable, controlled blind-index key.

## PostgreSQL setup and run

Open `postgresql_encryption_rbac_benchmark_script.sql` in a SQL editor connected to PostgreSQL, or run it with `psql`:

```bash
psql -U <username> -d <database_name> -f postgresql_encryption_rbac_benchmark_script.sql
```

The script performs these steps:

1. Enables `pgcrypto`.
2. Drops only the benchmark tables and view from prior runs.
3. Creates plaintext and encrypted customer tables.
4. Inserts 10,000 rows into both tables.
5. Measures index-backed reads with `EXPLAIN ANALYZE`.
6. Reports table and index storage sizes.
7. Creates `analyst_readonly`.
8. Grants the role access only to `v_customers_masked`.
9. Repeats the read and storage measurements for reference.

Run statements separately in the same sections where the script comment says to highlight and press F5. This makes performance results easier to isolate in tools that support query-by-query execution.

## Interpreting the results

Encrypted benchmarks typically have higher write and read/decryption costs because each sensitive field must be transformed. Storage usage may also increase due to:

- Encryption metadata and padding
- Binary `BYTEA` storage
- MongoDB nonce and Base64 encoding
- Blind-index fields
- PostgreSQL table and index overhead

Use consistent hardware, database configuration, dataset size, and cache state before comparing runs. A benchmark result is not a universal performance guarantee.

For a fair comparison:

- Keep the same number and shape of records.
- Create the same relevant lookup indexes.
- Run more than one warm-up.
- Report the median or average across repeated executions.
- Record PostgreSQL's `Execution Time` and MongoDB's measured Python latency separately.

## Encryption and RBAC notes

The scripts demonstrate client-side or database-side protection concepts, not a production key-management deployment.

- PostgreSQL uses `pgp_sym_encrypt` and `pgp_sym_decrypt` with AES-256 and a demo passphrase.
- MongoDB uses AES-256-GCM in Python.
- MongoDB email fields use deterministic HMAC-SHA256 blind indexes for exact matching.
- PostgreSQL's masked view prevents a low-privilege analyst from seeing the encrypted table directly.
- PostgreSQL should have the `customers_encrypted` table privileges revoked and view privileges granted explicitly.

For any real deployment:

- Do not store encryption keys or passphrases in source code or shared scripts.
- Use a KMS, HSM, Vault, or equivalent secret-management service.
- Rotate keys and plan for re-encryption.
- Apply TLS for database connections.
- Restrict database and application privileges.
- Audit all access to sensitive records.

## Re-running the benchmark

PostgreSQL is designed to be rerun; it drops the prior benchmark tables and view before recreating them.

MongoDB is also designed to be rerun; it drops only `customers_plain` and `customers_encrypted` before recreating them.
