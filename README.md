# database_undo_305

Storage-efficient undo mechanism for SQL INSERT and DELETE batches.

The naive way to reverse a bulk update to a database is to keep a copy of the database, which uses a lot of storage.
Instead, we can use patterns and dependencies within the data to store a compressed version of the database. 

This is a research prototype that focuses on such compression for undoing bulk INSERTs, DELETEs, and eventually UPDATEs. 
INSERTs are logged as a few bounding-box predicates instead of a key list, and DELETEs are logged via recursively found 
functional dependencies between attributes. It is built for experiments. 

See the research poster made under the [URV program](https://cicscareers.notion.site/Undergraduate-Research-Volunteers-URV-3fb9eac30f814371836049e9e1c6ea0a): 
[URV_POSTER.pdf](https://github.com/user-attachments/files/33992831/URV_POSTER.pdf)



## Table of Contents
 
- [Install](#install)
- [Usage](#usage)
  - [CLI](#cli)
  - [Troubleshooting](#troubleshooting)
  - [Environment](#environment)
  - [Files](#files)
- [API](#api)
- [Maintainers](#maintainers)
- [Credits](#credits)

## Install
 
This project uses Python 3.10+ and PostgreSQL 16+. Docker is the easiest way to 
get the database. It has also been tested on a university-managed HPC cluster.

Clone the repository and install the package in a virtual environment: 

```console
$ git clone https://github.com/sonyaivko/database_undo_305
$ cd database_undo_305
$ python3 -m venv .venv && source .venv/bin/activate
$ pip install -e '.[plots]'
```
 
To confirm installation, run this sanity check:
 
```console
$ python3 tests/test_split_fn.py
PASS  test_custom_split_fn_is_called
PASS  test_declining_split_fn_falls_back_to_exception_ids
PASS  test_default_does_not_call_the_custom_strategy
PASS  test_max_gap_split_is_the_default
 
PASS: split_fn extension point verified
```

## Usage
 
The project uses two mechanisms: bounding boxes for undoing INSERTs (steps
2-4) and predict-and-patch for undoing DELETEs (steps 5-6). Step
7 is an optional comparison with an earlier approach that uses a black-box algorithm.

 
### CLI
 
#### 1. Start a database

If you already have a server, skip this step and set the variables
in [Environment](#environment).
 
```console
$ docker run --name undo-postgres \
    -e POSTGRES_USER=undo_user -e POSTGRES_PASSWORD=undo_pass \
    -e POSTGRES_DB=undo_test -p 5432:5432 -d postgres:16
$ until docker exec undo-postgres pg_isready -U undo_user -d undo_test; do sleep 1; done
/var/run/postgresql:5432 - accepting connections
$ docker exec -i undo-postgres psql -U undo_user -d undo_test < schema/tpcc_postgres.sql
$ dbundo-load-tpcc
Generating + loading WAREHOUSE...
...
WAREHOUSE 2
DISTRICT 20
ITEM 1000
CUSTOMER 6000
```
 
#### 2. Undo a batch of INSERTs

This test checks that we can undo both the very first INSERT batch on a database and an INSERT into a database with existing rows. 

```console
$ python3 tests/test_correctness.py
TEST 1: insert with no pre-existing rows -> should be one pure box
batch size=40  boxes=1  exceptions=0
  box storage: 353 bytes  |  naive ID-list storage: 511 bytes  |  ratio: 0.69x
before undo: 40 rows, deleted: 40, after undo: 0 rows
PASS: exact rollback, district 11 empty again
 
TEST 2: insert into EXISTING district (w=1,d=5 already has c_id 1..300)
batch size=40  boxes=1  exceptions=0
  box storage: 355 bytes  |  naive ID-list storage: 520 bytes  |  ratio: 0.68x
district 6 (control, must be untouched): before=300, after=300
PASS: exact rollback, no collateral damage to district 6
```

In the first test, `deleted: 40` matches the batch size.
In the second test, the pre-existing rows are still there after the undo, meaning that we did not delete additional rows outside the batch INSERT.  
 
#### 3. Run the comparison of leaf sizes

A box costs the same whatever the batch size, so there must be a size below which  bounding boxes are not worth it. 
This experiment finds the storage compression for leaves (boxes) of different sizes. 
 
```console
$ python3 experiments/leaf_size_sweep.py
size=  10  boxes=0 exc=10  box_bytes=2  naive_bytes=126  ratio=N/A (below numDims threshold)
size=  15  boxes=1 exc=0  box_bytes=352  naive_bytes=195  ratio=1.805x
size=  25  boxes=1 exc=0  box_bytes=351  naive_bytes=325  ratio=1.080x
size=  30  boxes=1 exc=0  box_bytes=352  naive_bytes=419  ratio=0.840x
size= 100  boxes=1 exc=0  box_bytes=354  naive_bytes=1400  ratio=0.253x
```
 
`box_bytes` is flat at 351–354 while `naive_bytes` grows ~13 bytes per
row. The curves cross at roughly 27 rows, so below this row count, boxes are not worth it. 
 
#### 4. Reproduce the insert experiment

This sweep creates bounding boxes of increasing batch sizes, logs them, runs the INSERTs, and undoes them with DELETEs.  

```console
$ python3 experiments/sweep_insert.py
Populating dense old data (1..123000)...
batch=   10 trial=0  boxes=0 (expected 2) exc=10  storage ratio=1.012x  log_time ratio=5.20x  [MISMATCH]
batch=   25 trial=0  boxes=2 (expected 2) exc=0  storage ratio=1.649x  log_time ratio=2383.68x  [OK]
batch=  100 trial=0  boxes=2 (expected 2) exc=0  storage ratio=0.414x  log_time ratio=679.19x  [OK]
...
batch= 2000 trial=0  boxes=2 (expected 2) exc=0  storage ratio=0.020x  log_time ratio=30.40x  [OK]
 
Wrote 40 rows to <repo>/results/insert_sweep_results.csv
 
WARNING: 5 trial(s) did not produce the expected 2-box, 0-exception split
```
 
At 2000 rows the log is 50x smaller than naive storage (about 726 bytes vs. 36,000 bytes).
 
The `WARNING` is expected because batches with fewer rows than the numDims threshold are too small to form boxes. 
 
To plot the results: 

```console
$ python3 experiments/plot_insert.py
saved <repo>/results/insert_sweep_plot.png
```


![Four panel plot of the insert sweep: storage, runtime, an example box split, and leaf size vs. storage ratio](docs/insert_sweep_plot.png)

*Your plot should look like this. Top left: box storage stays constant while naive storage grows linearly. Top right: box undo is faster than naive undo once batch sizes pass about 50 rows. Bottom left: the two boxes found for one batch. Bottom right: the Step 3 leaf-size sweep.*

#### 5. Find compressible columns

This step asks which columns a rule could predict and how much storage that would save. It runs the dependency search over 1,000 Customer rows and ranks the rules by bytes saved. 
  
```console
$ python3 experiments/inspect_rules.py customer 1000 c_w_id c_d_id c_id
 1. c_credit_lim         <- (constant)                saved=  7000 bytes  coverage=1.000  likely_real=True
 2. c_balance            <- (constant)                saved=  5000 bytes  coverage=1.000  likely_real=True
 ...
 6. c_credit             <- c_middle                  saved=  2012 bytes  coverage=0.503  likely_real=False
 ...
Wrote <repo>/results/rule_bytes_saved_customer.csv
```

#### 6. Reproduce the delete experiment

This sweep mines dependencies of increasing batch sizes, logs them, runs the DELETEs, and undoes them with INSERTs. This is timed against a plain DELETE and a naive re-INSERT. 

```console
$ python3 experiments/sweep_local_fd_delete.py customer c_w_id c_d_id c_id
batch=    5 trial=0  storage ratio=0.392x  discovery=1.4ms log=0.04ms undo=4.64ms  plain_delete=4.00ms  ruled=7 (likely_real=7) predictors=11
batch=  100 trial=0  storage ratio=0.358x  discovery=51.7ms log=0.53ms undo=59.98ms  plain_delete=45.33ms  ruled=8 (likely_real=7) predictors=10
...
batch= 1000 trial=0  storage ratio=0.356x  discovery=173.5ms log=5.20ms undo=559.88ms  plain_delete=418.46ms  ruled=8 (likely_real=7) predictors=10
 
Wrote 24 rows to <repo>/results/local_fd_sweep_results_customer.csv
```

![Four panel plot of the delete sweep: storage, runtime, compression trend, and bytes saved per rule](docs/local_fd_sweep_plot_customer.png)

*Example output from this sweep. Top left: the FD patch log grows slower than naive storage. Top right: log time levels off for large batches. Bottom left: the storage ratio levels at about 0.36x. Bottom right: the Step 5 rules ranked by bytes saved.*


#### 7. Optional: global-FD path
 
This was an earlier approach, kept so the difference can be measured. It mines
dependencies from a whole table once using [Desbordante][desbordante], then
accesses them with a query. 
Contrast this with our per-batch approach, where we only consider the immediately deleted rows. 
 
This is no longer the main design. It puts dependency discovery inside 
an external solver (Desbordante) we treat as a black box, and the measurements below
show it increasing runtime by orders of magnitude. 
 
It needs a CSV export and the `discovery` extra.
 
[desbordante]: https://github.com/Desbordante/desbordante-core
 
```console
$ docker exec -i undo-postgres psql -U undo_user -d undo_test \
    -c "\copy customer TO STDOUT WITH CSV HEADER" > customer.csv
$ dbundo-discover-fds customer.csv c_w_id c_d_id c_id
176 raw FDs -> 7 usable after filtering (PK excluded: ['c_w_id', 'c_d_id', 'c_id'])
 
  [] -> c_middle   (avg group size: 6000.0)
  [] -> c_state   (avg group size: 6000.0)
  ...
Wrote customer_fds.json
```
 
You should see seven FDs after filtering for the Customer schema. 
Next, check that rows rebuilt from the FDs match the originals: 
 
```console
$ python3 tests/test_fd_patch.py customer_fds.json customer c_w_id c_d_id c_id --limit 5
Topo order: ['c_middle', 'c_state', 'c_credit_lim', 'c_balance', 'c_ytd_payment', 'c_payment_cnt', 'c_delivery_cnt']
  row {'c_w_id': 2, 'c_d_id': 10, 'c_id': 121}: 11 predictors stored, 0 fdPatch overrides ([])
  ...
  row {'c_w_id': 2, 'c_d_id': 10, 'c_id': 121}: EXACT MATCH
  ...
PASS: all reconstructed rows exactly match originals
```

Finally, reproduce the delete experiment and compare its storage ratio, log time, and undo time with the per-batch approach in Step 6. 

```console
$ python3 experiments/sweep_delete.py customer_fds.json customer c_w_id c_d_id c_id
batch=    5 trial=0  storage ratio=0.658x  log_time ratio=8871.88x  undo_time ratio=9.58x
batch=   50 trial=0  storage ratio=0.656x  log_time ratio=95563.59x  undo_time ratio=9.29x
batch=  100 trial=0  storage ratio=0.657x  log_time ratio=151988.78x  undo_time ratio=10.96x
```
 
### Troubleshooting
 
#### Port 5432 is already in use
 
If Postgres is already running on your machine, Step 1 could end like this:
 
```console
$ docker run --name undo-postgres \
    -e POSTGRES_USER=undo_user -e POSTGRES_PASSWORD=undo_pass \
    -e POSTGRES_DB=undo_test -p 5432:5432 -d postgres:16
08bfff588bdf6e44ea3bbcfd593fed27e1638e172a744c63b539b4071f2c129e
docker: Error response from daemon: ports are not available: exposing port
TCP 0.0.0.0:5432 -> 127.0.0.1:0: listen tcp 0.0.0.0:5432: bind: address
already in use
```
 
To fix this, use a different port. First remove the docker container, which owns the `undo-postgres` name but is empty. The package reads its port
from the environment:
 
```console
$ docker rm -f undo-postgres
$ docker run --name undo-postgres \
    -e POSTGRES_USER=undo_user -e POSTGRES_PASSWORD=undo_pass \
    -e POSTGRES_DB=undo_test -p 5433:5432 -d postgres:16
$ export UNDO_DB_PORT=5433
```
 
Run the `export` again in every new terminal you use.

### Environment
 
Connection settings come from the environment with these defaults:
 
| variable | default |
|---|---|
| `UNDO_DB_HOST` | `localhost` |
| `UNDO_DB_PORT` | `5432` |
| `UNDO_DB_NAME` | `undo_test` |
| `UNDO_DB_USER` | `undo_user` |
| `UNDO_DB_PASSWORD` | `undo_pass` |
 
```console
$ UNDO_DB_NAME=scratch python3 -c "from database_undo import conn_params; print(conn_params()['dbname'])"
scratch
```
 
### Files
 
Sweeps write CSVs and plots write PNGs to `results/`. 
`dbundo-discover-fds` writes `<csv>_fds.json`. 
`results/` is gitignored.
 
 
## API
 
This section documents the seven main functions. The package's 33 supporting exports are not listed here. 
 
### `log_insertion(conn, table, batch_rows, pk_cols, split_fn=max_gap_split)`
 
Summarizes an inserted batch as bounding boxes plus keys for exceptions.
Call it after the insert, before the undo.
 
- `table` (str), `batch_rows` (list of dict, keyed by column name),
  `pk_cols` (list of str).
- `split_fn` (callable, optional): the splitting strategy and this module's
  extension point.
- Returns: `(boxes, exception_ids)`. A box is
  `{"eq": {col: value}, "range": {col: (lo, hi)}, "set": {col: {values}}}`;
  `exception_ids` is a list of primary-key tuples.
  
Every box is exact. Below roughly 27 rows boxes stop saving storage and put every row
in `exception_ids` (see Step 3 of Usage). 
 
### `undo_insertion(conn, table, boxes, exception_ids, pk_cols)`
 
One `DELETE ... WHERE <box>` per box, plus one for the exception keys, then commits. 
 
- Returns: `int` rows deleted.

```python
from database_undo import log_insertion, undo_insertion
 
pk_cols = ["c_w_id", "c_d_id", "c_id"]
boxes, exceptions = log_insertion(conn, "customer", batch, pk_cols)
deleted = undo_insertion(conn, "customer", boxes, exceptions, pk_cols)
assert deleted == len(batch)
```
 
### `discover_rules(batch_rows, pk_cols, **tuning)`
 
Discovers approximate functional dependencies within one batch, by greedily growing a
predictor set per target column.
 
- `batch_rows` (list of dict), `pk_cols` (list of str).
- Tuning: `sample_size=300`, `min_group_size=20.0`,
  `min_coverage_to_accept=0.5`, `target_coverage=0.8`,
  `baseline_margin_for_confidence=0.1`, `constant_threshold=0.98`,
  `max_predictors=4`.
- Returns: `{target: rule}`, where a rule holds `source` (predictor columns,
  `[]` for a constant), `mapping` (predictor tuple -> value), `coverage`,
  `baseline`, `likely_real`, `rows_free`, `rows_patched`, `bytes_saved`,
  `bytes_still_needed`. `{}` for an empty batch.
  
`likely_real` is a label, not a filter: a rule marked `False` is still
returned and used. It flags rules that barely beat guessing the most common
value (such as for near-constant columns).
 
### `log_batch_deletion(batch_rows, pk_cols, rules)`

Saves a log for the deleted batch. Call after the delete, before the undo.

- Returns: `(deleted_log, fd_patch)`, keyed by primary-key tuple.
  `deleted_log[pk]` holds uncovered columns; `fd_patch[pk]` holds only cells
  a rule gets wrong.
  
### `undo_batch_deletion(conn, table, pk_cols, deleted_log, fd_patch, rules, topo_order)`
 
Reconstructs and re-inserts every logged row, then commits.
 
- `topo_order`: from `topological_order(rules)`
- Returns: `int` rows inserted.
- Raises: `ValueError` if a rule has no mapping entry for a row and no patch
  for the cell.
```python
from database_undo import (
    discover_rules, topological_order,
    log_batch_deletion, undo_batch_deletion,
)
 
rules = discover_rules(victims, pk_cols)
deleted_log, fd_patch = log_batch_deletion(victims, pk_cols, rules)
# the DELETE happens here 
n = undo_batch_deletion(conn, "customer", pk_cols, deleted_log, fd_patch,
                        rules, topological_order(rules))
```
 
### Optional: Desbordante global-FD path
 
The two functions below belong to the earlier approach described
in [Usage step 7](#7-optional-global-fd-path). They work
and are exported, but they are not the recommended path.
 
#### `log_deletion(conn, table, row, pk_cols, rules, batch_pks=None)`
 
Logs one deleted row, using rules mined from the whole table by Desbordante HyFD (approximate functional dependency mining). Run the discovery step before calling this. 

- `row` (dict): the full row before the delete.
- `rules`: `{column: (lhs_cols, avg_group_size)}` from
  `build_dependency_graph`. Column rules were discovered by Desbordante HyFD. 
- `batch_pks` (list of dict, optional): every primary key in the batch.
- Returns: `(predictors, fd_patch)`.
 
#### `undo_deletion(conn, table, pk_vals, predictors, fd_patch, rules, topo_order)`
 
Reconstructs one row and inserts it if it is absent, then commits.
 
- Returns: `(reconstructed, existed_already)`.
- Raises: `ValueError` if no row shares a column's predictor
  values and there is no overriding patch.

## Maintainers
 
[Sonya Ivkovic](https://github.com/sonyaivko) — undergraduate research
volunteer, UMass Amherst CICS. 

## Credits 

The prototype, the experiments, and this README are my own work. The project is supervised by Riddho R. Haque (UMass Amherst), who proposed the problem and directed the approach. 

This project was built on and informed by: 
- [Desbordante](https://github.com/Desbordante/desbordante-core) for HyFD
  functional-dependency mining.
- [TPC-C](https://www.tpc.org/tpcc/) for the schema and row shape specification in
  `schema/tpcc_postgres.sql` and `database_undo.tpcc_gen`. 
- [NC State Board of Elections voter registration data](https://www.ncsbe.gov/results-data/voter-registration-data)
  is the schema in `schema/voter_schema.sql`.
- Claude (Anthropic) was used to help restructure `src/` into an installable package. 

