# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2027-01-01 19:27 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/53174610716)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.12× | 1.3% | **PASS** |
| Writes | 1.69× | 1.2% | **FAIL** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.84× | 1.4% | **PASS** |
| Writes | 1.20× | 1.7% | **PASS** |
| Autocommit writes | 2.17× | 4.1% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.11× | 1.0% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.12× | 1.1% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.07× | 2.7% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.16× | 1.4% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.61× | 1.1% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.82× | 1.0% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 1.67× | 2.0% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.68× | 1.3% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.77× | 0.9% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.94× | 1.4% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.77× | 2.1% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.88× | 1.3% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.22× | 1.3% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.27× | 3.2% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.01× | 2.6% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.29× | 1.8% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.01× | 0.9% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.07× | 1.6% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 0.97× | 2.2% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.10× | 1.3% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.32× | 4.1% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.07× | 4.0% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.27× | 2.9% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.01× | 5.5% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.21ms | 27.91ms | 1.2× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 10.65ms | 11.63ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_sum_range` | 9.68ms | 10.81ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_order_range` | 2.75ms | 2.93ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 3.82ms | 4.04ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.90ms | 4.95ms | 1.3× | 1.4% | PASS |
| mem_reads | `select_random_points` | 12.90ms | 11.45ms | 0.9× | 1.2% | PASS |
| mem_reads | `select_random_ranges` | 4.58ms | 4.69ms | 1.0× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 7.59ms | 9.90ms | 1.3× | 0.6% | PASS |
| mem_reads | `groupby_scan` | 32.27ms | 34.67ms | 1.1× | 0.8% | PASS |
| mem_reads | `index_join` | 5.66ms | 7.84ms | 1.4× | 1.2% | PASS |
| mem_reads | `index_join_scan` | 3.24ms | 5.37ms | 1.7× | 1.5% | PASS |
| mem_reads | `types_table_scan` | 1.08s | 836.48ms | 0.8× | 0.5% | PASS |
| mem_reads | `table_scan` | 1.23s | 942.07ms | 0.8× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 104.48ms | 114.60ms | 1.1× | 0.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 181.42ms | 268.69ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 15.66ms | 26.62ms | 1.7× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 51.57ms | 92.29ms | 1.8× | 1.3% | PASS |
| mem_writes | `oltp_update_non_index` | 36.39ms | 57.06ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 45.70ms | 73.89ms | 1.6× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 22.72ms | 44.95ms | 2.0× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 25.23ms | 32.01ms | 1.3× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 65.16ms | 98.14ms | 1.5× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 113.58ms | 49.66ms | 0.4× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 19.39ms | 13.91ms | 0.7× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 18.44ms | 13.16ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 3.61ms | 3.25ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 4.72ms | 4.32ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 12.76ms | 7.38ms | 0.6× | 0.8% | PASS |
| file_reads | `select_random_points` | 21.59ms | 13.73ms | 0.6× | 1.5% | PASS |
| file_reads | `select_random_ranges` | 13.43ms | 6.97ms | 0.5× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 16.76ms | 12.44ms | 0.7× | 0.8% | PASS |
| file_reads | `groupby_scan` | 33.01ms | 35.10ms | 1.1× | 0.9% | PASS |
| file_reads | `index_join` | 10.45ms | 9.52ms | 0.9× | 1.2% | PASS |
| file_reads | `index_join_scan` | 4.26ms | 5.67ms | 1.3× | 1.0% | PASS |
| file_reads | `types_table_scan` | 1.08s | 840.58ms | 0.8× | 0.5% | PASS |
| file_reads | `table_scan` | 1.24s | 942.18ms | 0.8× | 0.7% | PASS |
| file_reads | `oltp_read_only` | 232.75ms | 145.14ms | 0.6× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 198.79ms | 280.99ms | 1.4× | 0.6% | PASS |
| file_writes | `oltp_insert` | 22.12ms | 29.83ms | 1.3× | 1.4% | PASS |
| file_writes | `oltp_update_index` | 79.01ms | 105.06ms | 1.3× | 1.0% | PASS |
| file_writes | `oltp_update_non_index` | 59.94ms | 63.33ms | 1.1× | 1.5% | PASS |
| file_writes | `oltp_delete_insert` | 68.14ms | 81.67ms | 1.2× | 1.4% | PASS |
| file_writes | `oltp_write_only` | 44.09ms | 54.95ms | 1.2× | 1.8% | PASS |
| file_writes | `types_delete_insert` | 40.56ms | 38.37ms | 0.9× | 1.3% | PASS |
| file_writes | `oltp_read_write` | 87.24ms | 108.09ms | 1.2× | 1.3% | PASS |
| ac_reads | `oltp_point_select` | 53.87ms | 49.50ms | 0.9× | 0.6% | PASS |
| ac_reads | `oltp_range_select` | 14.03ms | 13.90ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_sum_range` | 12.95ms | 13.18ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 3.21ms | 3.25ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_distinct_range` | 4.21ms | 4.32ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 7.24ms | 7.43ms | 1.0× | 0.8% | PASS |
| ac_reads | `select_random_points` | 16.33ms | 13.75ms | 0.8× | 1.2% | PASS |
| ac_reads | `select_random_ranges` | 7.77ms | 6.99ms | 0.9× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 11.09ms | 12.45ms | 1.1× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 32.67ms | 35.07ms | 1.1× | 0.7% | PASS |
| ac_reads | `index_join` | 7.63ms | 9.55ms | 1.3× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.76ms | 5.68ms | 1.5× | 1.1% | PASS |
| ac_reads | `types_table_scan` | 1.08s | 841.81ms | 0.8× | 0.6% | PASS |
| ac_reads | `table_scan` | 1.24s | 939.87ms | 0.8× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 148.29ms | 145.51ms | 1.0× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 15.38ms | 27.48ms | 1.8× | 3.7% | PASS |
| ac_writes | `oltp_insert_ac` | 18.10ms | 39.91ms | 2.2× | 4.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 19.03ms | 55.45ms | 2.9× | 3.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 15.78ms | 33.77ms | 2.1× | 5.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 18.13ms | 45.70ms | 2.5× | 5.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 17.53ms | 43.16ms | 2.5× | 3.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 15.25ms | 33.69ms | 2.2× | 6.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 22.73ms | 52.13ms | 2.3× | 4.0% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.81ms | 36.06ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_range_select` | 15.07ms | 14.69ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_sum_range` | 14.15ms | 13.95ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_order_range` | 2.99ms | 3.05ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.80ms | 3.93ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.65ms | 5.87ms | 1.6× | 1.2% | PASS |
| mem_reads | `select_random_points` | 21.14ms | 21.15ms | 1.0× | 2.2% | PASS |
| mem_reads | `select_random_ranges` | 5.74ms | 6.17ms | 1.1× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 6.59ms | 9.53ms | 1.4× | 1.1% | PASS |
| mem_reads | `groupby_scan` | 31.74ms | 31.08ms | 1.0× | 0.5% | PASS |
| mem_reads | `index_join` | 9.97ms | 9.64ms | 1.0× | 2.0% | PASS |
| mem_reads | `index_join_scan` | 3.16ms | 6.18ms | 2.0× | 2.3% | PASS |
| mem_reads | `types_table_scan` | 1.02s | 893.48ms | 0.9× | 0.4% | PASS |
| mem_reads | `table_scan` | 1.20s | 1.01s | 0.8× | 0.4% | PASS |
| mem_reads | `oltp_read_only` | 131.93ms | 134.24ms | 1.0× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 207.73ms | 301.49ms | 1.5× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 15.91ms | 35.59ms | 2.2× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 60.36ms | 131.43ms | 2.2× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 43.92ms | 76.57ms | 1.7× | 1.4% | PASS |
| mem_writes | `oltp_delete_insert` | 48.34ms | 94.28ms | 2.0× | 0.9% | PASS |
| mem_writes | `oltp_write_only` | 24.53ms | 53.91ms | 2.2× | 1.2% | PASS |
| mem_writes | `types_delete_insert` | 34.28ms | 47.07ms | 1.4× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 92.54ms | 132.09ms | 1.4× | 0.8% | PASS |
| file_reads | `oltp_point_select` | 63.38ms | 43.33ms | 0.7× | 1.5% | PASS |
| file_reads | `oltp_range_select` | 18.15ms | 15.51ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_sum_range` | 17.06ms | 14.74ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 3.37ms | 3.17ms | 0.9× | 1.7% | PASS |
| file_reads | `oltp_distinct_range` | 4.24ms | 4.08ms | 1.0× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 6.92ms | 6.74ms | 1.0× | 1.4% | PASS |
| file_reads | `select_random_points` | 25.32ms | 22.35ms | 0.9× | 1.9% | PASS |
| file_reads | `select_random_ranges` | 9.15ms | 7.10ms | 0.8× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 9.97ms | 10.53ms | 1.1× | 1.4% | PASS |
| file_reads | `groupby_scan` | 32.25ms | 31.23ms | 1.0× | 0.4% | PASS |
| file_reads | `index_join` | 12.19ms | 10.33ms | 0.8× | 1.5% | PASS |
| file_reads | `index_join_scan` | 3.71ms | 6.46ms | 1.7× | 2.7% | PASS |
| file_reads | `types_table_scan` | 1.02s | 902.11ms | 0.9× | 0.6% | PASS |
| file_reads | `table_scan` | 1.20s | 1.00s | 0.8× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 174.55ms | 145.14ms | 0.8× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 228.23ms | 316.37ms | 1.4× | 0.6% | PASS |
| file_writes | `oltp_insert` | 21.71ms | 41.05ms | 1.9× | 1.7% | PASS |
| file_writes | `oltp_update_index` | 106.67ms | 148.99ms | 1.4× | 9.2% | PASS |
| file_writes | `oltp_update_non_index` | 94.45ms | 89.90ms | 1.0× | 13.8% | PASS |
| file_writes | `oltp_delete_insert` | 74.01ms | 108.24ms | 1.5× | 1.4% | PASS |
| file_writes | `oltp_write_only` | 62.60ms | 65.96ms | 1.1× | 16.5% | PASS |
| file_writes | `types_delete_insert` | 55.16ms | 56.65ms | 1.0× | 1.4% | PASS |
| file_writes | `oltp_read_write` | 150.55ms | 144.78ms | 1.0× | 4.8% | PASS |
| ac_reads | `oltp_point_select` | 44.39ms | 44.16ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 16.03ms | 15.48ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 15.25ms | 14.90ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_order_range` | 3.18ms | 3.21ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_distinct_range` | 4.02ms | 4.11ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_index_scan` | 4.99ms | 6.81ms | 1.4× | 1.7% | PASS |
| ac_reads | `select_random_points` | 24.09ms | 22.93ms | 1.0× | 2.2% | PASS |
| ac_reads | `select_random_ranges` | 7.07ms | 7.17ms | 1.0× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 7.94ms | 10.68ms | 1.3× | 1.9% | PASS |
| ac_reads | `groupby_scan` | 32.11ms | 31.32ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 11.20ms | 10.35ms | 0.9× | 2.2% | PASS |
| ac_reads | `index_join_scan` | 3.45ms | 6.31ms | 1.8× | 1.9% | PASS |
| ac_reads | `types_table_scan` | 1.02s | 893.10ms | 0.9× | 0.5% | PASS |
| ac_reads | `table_scan` | 1.20s | 996.98ms | 0.8× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 145.86ms | 144.92ms | 1.0× | 1.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 15.78ms | 22.07ms | 1.4× | 4.7% | PASS |
| ac_writes | `oltp_insert_ac` | 17.53ms | 32.93ms | 1.9× | 4.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 18.52ms | 51.25ms | 2.8× | 5.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 15.66ms | 29.21ms | 1.9× | 3.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 17.62ms | 42.74ms | 2.4× | 4.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 17.43ms | 39.10ms | 2.2× | 3.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 16.31ms | 30.48ms | 1.9× | 4.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 22.60ms | 46.96ms | 2.1× | 4.0% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 22.70ms | 22.78ms | 1.0× | 2.7% | PASS |
| mem_reads | `oltp_range_select` | 9.70ms | 9.38ms | 1.0× | 4.8% | PASS |
| mem_reads | `oltp_sum_range` | 10.04ms | 9.21ms | 0.9× | 3.3% | PASS |
| mem_reads | `oltp_order_range` | 2.17ms | 2.17ms | 1.0× | 2.0% | PASS |
| mem_reads | `oltp_distinct_range` | 2.70ms | 2.68ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_index_scan` | 2.77ms | 4.42ms | 1.6× | 2.3% | PASS |
| mem_reads | `select_random_points` | 18.36ms | 14.87ms | 0.8× | 4.1% | PASS |
| mem_reads | `select_random_ranges` | 4.58ms | 4.05ms | 0.9× | 1.8% | PASS |
| mem_reads | `covering_index_scan` | 4.15ms | 6.26ms | 1.5× | 4.5% | PASS |
| mem_reads | `groupby_scan` | 20.64ms | 20.02ms | 1.0× | 1.1% | PASS |
| mem_reads | `index_join` | 7.88ms | 6.40ms | 0.8× | 4.0% | PASS |
| mem_reads | `index_join_scan` | 2.15ms | 4.70ms | 2.2× | 3.6% | PASS |
| mem_reads | `types_table_scan` | 729.94ms | 531.83ms | 0.7× | 2.6% | PASS |
| mem_reads | `table_scan` | 781.27ms | 564.59ms | 0.7× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 90.38ms | 82.36ms | 0.9× | 3.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 146.88ms | 205.46ms | 1.4× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 11.31ms | 23.84ms | 2.1× | 2.2% | PASS |
| mem_writes | `oltp_update_index` | 44.08ms | 87.87ms | 2.0× | 3.3% | PASS |
| mem_writes | `oltp_update_non_index` | 33.49ms | 50.84ms | 1.5× | 4.0% | PASS |
| mem_writes | `oltp_delete_insert` | 33.10ms | 59.22ms | 1.8× | 1.5% | PASS |
| mem_writes | `oltp_write_only` | 18.34ms | 36.06ms | 2.0× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 23.91ms | 27.64ms | 1.2× | 3.2% | PASS |
| mem_writes | `oltp_read_write` | 54.55ms | 75.98ms | 1.4× | 1.8% | PASS |
| file_reads | `oltp_point_select` | 80.25ms | 38.27ms | 0.5× | 2.0% | PASS |
| file_reads | `oltp_range_select` | 16.74ms | 11.44ms | 0.7× | 3.0% | PASS |
| file_reads | `oltp_sum_range` | 16.15ms | 10.93ms | 0.7× | 2.3% | PASS |
| file_reads | `oltp_order_range` | 2.90ms | 2.47ms | 0.9× | 2.1% | PASS |
| file_reads | `oltp_distinct_range` | 3.39ms | 2.93ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_index_scan` | 8.61ms | 6.04ms | 0.7× | 2.2% | PASS |
| file_reads | `select_random_points` | 24.42ms | 16.55ms | 0.7× | 2.6% | PASS |
| file_reads | `select_random_ranges` | 10.51ms | 5.74ms | 0.5× | 1.9% | PASS |
| file_reads | `covering_index_scan` | 10.32ms | 8.25ms | 0.8× | 2.1% | PASS |
| file_reads | `groupby_scan` | 22.09ms | 20.95ms | 0.9× | 2.0% | PASS |
| file_reads | `index_join` | 11.45ms | 8.36ms | 0.7× | 3.6% | PASS |
| file_reads | `index_join_scan` | 3.63ms | 5.84ms | 1.6× | 9.0% | PASS |
| file_reads | `types_table_scan` | 696.83ms | 496.68ms | 0.7× | 1.5% | PASS |
| file_reads | `table_scan` | 791.89ms | 571.59ms | 0.7× | 1.5% | PASS |
| file_reads | `oltp_read_only` | 164.00ms | 100.78ms | 0.6× | 2.5% | PASS |
| file_writes | `oltp_bulk_insert` | 222.65ms | 293.36ms | 1.3× | 4.7% | PASS |
| file_writes | `oltp_insert` | 28.35ms | 49.52ms | 1.7× | 2.5% | PASS |
| file_writes | `oltp_update_index` | 160.49ms | 173.75ms | 1.1× | 2.7% | PASS |
| file_writes | `oltp_update_non_index` | 137.68ms | 116.44ms | 0.8× | 4.7% | PASS |
| file_writes | `oltp_delete_insert` | 163.15ms | 137.96ms | 0.8× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 119.14ms | 98.30ms | 0.8× | 1.0% | PASS |
| file_writes | `types_delete_insert` | 121.55ms | 74.05ms | 0.6× | 2.7% | PASS |
| file_writes | `oltp_read_write` | 160.50ms | 140.30ms | 0.9× | 2.1% | PASS |
| ac_reads | `oltp_point_select` | 43.38ms | 37.47ms | 0.9× | 2.2% | PASS |
| ac_reads | `oltp_range_select` | 11.72ms | 10.84ms | 0.9× | 2.3% | PASS |
| ac_reads | `oltp_sum_range` | 11.96ms | 10.73ms | 0.9× | 2.6% | PASS |
| ac_reads | `oltp_order_range` | 2.50ms | 2.39ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.01ms | 2.90ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 4.96ms | 5.90ms | 1.2× | 2.1% | PASS |
| ac_reads | `select_random_points` | 18.25ms | 15.34ms | 0.8× | 4.2% | PASS |
| ac_reads | `select_random_ranges` | 6.92ms | 5.64ms | 0.8× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 6.86ms | 8.69ms | 1.3× | 2.3% | PASS |
| ac_reads | `groupby_scan` | 21.84ms | 21.12ms | 1.0× | 1.2% | PASS |
| ac_reads | `index_join` | 9.80ms | 8.37ms | 0.9× | 4.7% | PASS |
| ac_reads | `index_join_scan` | 3.10ms | 5.29ms | 1.7× | 3.1% | PASS |
| ac_reads | `types_table_scan` | 680.78ms | 489.62ms | 0.7× | 1.0% | PASS |
| ac_reads | `table_scan` | 776.19ms | 560.16ms | 0.7× | 0.8% | PASS |
| ac_reads | `oltp_read_only` | 112.74ms | 99.56ms | 0.9× | 3.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.90ms | 30.53ms | 1.4× | 2.6% | PASS |
| ac_writes | `oltp_insert_ac` | 23.29ms | 55.47ms | 2.4× | 3.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.69ms | 76.60ms | 3.2× | 2.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.66ms | 41.58ms | 2.0× | 3.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.14ms | 57.29ms | 2.5× | 3.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.06ms | 56.63ms | 2.5× | 3.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.93ms | 42.65ms | 1.9× | 2.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.84ms | 62.85ms | 2.3× | 2.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 34.39ms | 38.97ms | 1.1× | 2.0% | PASS |
| mem_reads | `oltp_range_select` | 21.50ms | 22.50ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_sum_range` | 18.91ms | 21.34ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 3.65ms | 4.21ms | 1.2× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 4.86ms | 5.40ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 4.78ms | 6.52ms | 1.4× | 1.5% | PASS |
| mem_reads | `select_random_points` | 28.02ms | 30.31ms | 1.1× | 2.2% | PASS |
| mem_reads | `select_random_ranges` | 7.60ms | 8.53ms | 1.1× | 1.0% | PASS |
| mem_reads | `covering_index_scan` | 7.69ms | 10.84ms | 1.4× | 1.2% | PASS |
| mem_reads | `groupby_scan` | 36.71ms | 38.95ms | 1.1× | 0.8% | PASS |
| mem_reads | `index_join` | 7.85ms | 10.84ms | 1.4× | 1.5% | PASS |
| mem_reads | `index_join_scan` | 3.88ms | 6.17ms | 1.6× | 1.4% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 862.47ms | 0.8× | 0.7% | PASS |
| mem_reads | `table_scan` | 1.16s | 958.94ms | 0.8× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 151.13ms | 175.27ms | 1.2× | 1.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 249.36ms | 331.37ms | 1.3× | 1.3% | PASS |
| mem_writes | `oltp_insert` | 19.00ms | 34.22ms | 1.8× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 65.72ms | 121.41ms | 1.8× | 1.7% | PASS |
| mem_writes | `oltp_update_non_index` | 51.30ms | 81.58ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_delete_insert` | 49.29ms | 91.93ms | 1.9× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 26.81ms | 54.39ms | 2.0× | 1.5% | PASS |
| mem_writes | `types_delete_insert` | 33.78ms | 49.77ms | 1.5× | 1.2% | PASS |
| mem_writes | `oltp_read_write` | 102.25ms | 150.99ms | 1.5× | 1.4% | PASS |
| file_reads | `oltp_point_select` | 104.88ms | 56.47ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 28.00ms | 24.07ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 26.03ms | 23.12ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 4.54ms | 4.45ms | 1.0× | 1.7% | PASS |
| file_reads | `oltp_distinct_range` | 5.76ms | 5.67ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 11.97ms | 8.24ms | 0.7× | 1.1% | PASS |
| file_reads | `select_random_points` | 37.57ms | 33.41ms | 0.9× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 15.29ms | 10.74ms | 0.7× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 15.38ms | 13.00ms | 0.8× | 1.5% | PASS |
| file_reads | `groupby_scan` | 37.94ms | 39.49ms | 1.0× | 0.8% | PASS |
| file_reads | `index_join` | 12.35ms | 12.61ms | 1.0× | 2.0% | PASS |
| file_reads | `index_join_scan` | 5.05ms | 6.69ms | 1.3× | 1.6% | PASS |
| file_reads | `types_table_scan` | 1.05s | 870.07ms | 0.8× | 1.2% | PASS |
| file_reads | `table_scan` | 1.26s | 971.74ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_read_only` | 263.85ms | 206.82ms | 0.8× | 1.4% | PASS |
| file_writes | `oltp_bulk_insert` | 264.44ms | 343.47ms | 1.3× | 1.1% | PASS |
| file_writes | `oltp_insert` | 26.89ms | 39.09ms | 1.5× | 1.8% | PASS |
| file_writes | `oltp_update_index` | 103.09ms | 146.28ms | 1.4× | 1.9% | PASS |
| file_writes | `oltp_update_non_index` | 80.80ms | 91.56ms | 1.1× | 1.5% | PASS |
| file_writes | `oltp_delete_insert` | 78.37ms | 103.38ms | 1.3× | 1.6% | PASS |
| file_writes | `oltp_write_only` | 53.26ms | 67.58ms | 1.3× | 2.3% | PASS |
| file_writes | `types_delete_insert` | 51.20ms | 59.30ms | 1.2× | 1.8% | PASS |
| file_writes | `oltp_read_write` | 129.66ms | 161.79ms | 1.2× | 1.7% | PASS |
| ac_reads | `oltp_point_select` | 58.13ms | 56.80ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_range_select` | 23.28ms | 24.12ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 20.65ms | 23.00ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 3.97ms | 4.46ms | 1.1× | 1.8% | PASS |
| ac_reads | `oltp_distinct_range` | 5.16ms | 5.63ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 7.04ms | 8.21ms | 1.2× | 1.1% | PASS |
| ac_reads | `select_random_points` | 31.39ms | 33.44ms | 1.1× | 1.8% | PASS |
| ac_reads | `select_random_ranges` | 10.31ms | 10.76ms | 1.0× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 10.27ms | 13.05ms | 1.3× | 1.3% | PASS |
| ac_reads | `groupby_scan` | 36.97ms | 39.51ms | 1.1× | 0.7% | PASS |
| ac_reads | `index_join` | 9.45ms | 12.49ms | 1.3× | 1.5% | PASS |
| ac_reads | `index_join_scan` | 4.42ms | 6.64ms | 1.5× | 1.3% | PASS |
| ac_reads | `types_table_scan` | 1.03s | 863.18ms | 0.8× | 0.9% | PASS |
| ac_reads | `table_scan` | 1.20s | 964.62ms | 0.8× | 2.9% | PASS |
| ac_reads | `oltp_read_only` | 192.30ms | 206.39ms | 1.1× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.40ms | 33.43ms | 1.6× | 4.6% | PASS |
| ac_writes | `oltp_insert_ac` | 25.21ms | 50.51ms | 2.0× | 5.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.67ms | 64.64ms | 2.3× | 5.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.87ms | 42.44ms | 1.9× | 5.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.13ms | 53.77ms | 2.2× | 5.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.61ms | 54.14ms | 2.1× | 8.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.63ms | 41.84ms | 1.9× | 6.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.22ms | 63.65ms | 2.0× | 5.2% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 47s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 22.69ms | 38.00ms | 59.7% | 1.2% | PASS |
| `status_dirty_many_tables` | 24.52ms | 42.00ms | 58.4% | 0.8% | PASS |
| `diff_regular_working_one_table` | 21.11ms | 33.00ms | 64.0% | 1.1% | PASS |
| `diff_regular_working_many_tables` | 27.67ms | 50.00ms | 55.3% | 0.8% | PASS |
| `diff_stat_working_many_tables` | 27.76ms | 48.00ms | 57.8% | 0.6% | PASS |
| `diff_schema_working_many_tables` | 28.08ms | 48.00ms | 58.5% | 1.0% | PASS |
| `branch_list_many_branches` | 15.42ms | 25.00ms | 61.7% | 1.1% | PASS |
| `branch_create_delete` | 16.69ms | 27.00ms | 61.8% | 1.1% | PASS |
| `at_literal_deep_history` | 16.62ms | 28.00ms | 59.3% | 1.2% | PASS |
| `diff_literal_deep_history` | 16.58ms | 28.00ms | 59.2% | 1.2% | PASS |
| `history_literal_deep_history` | 17.19ms | 30.00ms | 57.3% | 0.9% | PASS |
| `checkout_branch_clean` | 22.10ms | 43.00ms | 51.4% | 0.9% | PASS |
| `merge_data_no_conflicts` | 18.01ms | 33.00ms | 54.6% | 0.8% | PASS |
| `merge_data_secondary_index` | 604.86ms | 944.00ms | 64.1% | 0.9% | PASS |
| `merge_schema_no_conflicts` | 14.73ms | 24.00ms | 61.4% | 1.4% | PASS |
| `merge_data_conflicts` | 20.28ms | 33.00ms | 61.5% | 1.0% | PASS |
| `merge_data_conflicts_with_resolve` | 20.87ms | 34.00ms | 61.4% | 1.0% | PASS |

Version-control ceiling result: **PASS**.

## File remote performance

Status: passed. Transport: local file-backed remote.

100,000,000 logical payload bytes; 100,000 rows; 1,000 changed rows; 5 repetitions per operation and binary.

SQL timings exclude fixture generation, copies, database open and verification. Each SQL sample uses a fresh process with the OS cache primed by setup verification. SQL client cache: 65,536 KiB. copy_fsync times shutil.copyfile plus fsync.

Throughput uses logical payload bytes; destination growth is file-size change, not transferred bytes.

Nightly median ceilings require three-attempt confirmation; copy_fsync is a control.

| Operation | Ceiling ms | Result |
|---|---:|---|
| push_initial | 2000 | PASS |
| clone_initial | 3000 | PASS |
| push_noop | 10 | PASS |
| fetch_noop | 10 | PASS |
| push_incremental | 750 | PASS |
| fetch_incremental | 300 | PASS |
| pull_fast_forward | 300 | PASS |

Timing gate: PASS after 1 attempt(s).

candidate: 37f20e9.

Fixture file bytes: base 107,968,301; delta 115,879,032.

| Operation | Binary | Median ms | Min–max ms | CPU ms | Payload MB/s | Destination growth bytes |
|---|---|---:|---:|---:|---:|---:|
| copy_fsync | candidate | 51.254 | 47.756–59.230 | 45.050 | 1951.07 | 107968301 |
| push_initial | candidate | 299.717 | 297.765–307.358 | 297.704 | 333.65 | 107956807 |
| clone_initial | candidate | 333.469 | 331.578–335.085 | 320.660 | 299.88 | 108475105 |
| push_noop | candidate | 0.367 | 0.354–0.489 | 0.193 | — | 0 |
| fetch_noop | candidate | 0.082 | 0.081–0.103 | 0.084 | — | 0 |
| push_incremental | candidate | 42.482 | 40.746–43.772 | 41.255 | 23.54 | 7909775 |
| fetch_incremental | candidate | 48.917 | 48.073–49.907 | 47.482 | 20.44 | 7910084 |
| pull_fast_forward | candidate | 49.778 | 49.373–50.363 | 47.927 | 20.09 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.67 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.47 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.55 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.55 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.55 | 10.743 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.55 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.55 | 26.497 | 8.959 | 7032 | 142 |

</details>


<details>
<summary>1 GB file remotes (observational)</summary>

Both database sizes use a fixed 1 MB scattered update and a warm OS cache. 1 GB timings have no ceiling while a baseline is collected.

### 1 GB file remote performance

Status: passed. Transport: local file-backed remote.

1,000,000,000 logical payload bytes; 1,000,000 rows; 1,000 changed rows; 3 repetitions per operation and binary.

SQL timings exclude fixture generation, copies, database open and verification. Each SQL sample uses a fresh process with the OS cache primed by setup verification. SQL client cache: 65,536 KiB. copy_fsync times shutil.copyfile plus fsync.

Throughput uses logical payload bytes; destination growth is file-size change, not transferred bytes.

No speed thresholds are enforced.

candidate: 37f20e9.

Fixture file bytes: base 1,087,718,066; delta 1,103,525,194.

| Operation | Binary | Median ms | Min–max ms | CPU ms | Payload MB/s | Destination growth bytes |
|---|---|---:|---:|---:|---:|---:|
| copy_fsync | candidate | 5993.380 | 5891.534–6331.729 | 361.614 | 166.85 | 1087718066 |
| push_initial | candidate | 9392.681 | 9350.238–9406.804 | 3737.066 | 106.47 | 1079566310 |
| clone_initial | candidate | 9695.185 | 9668.261–9710.311 | 4036.122 | 103.14 | 1102407396 |
| push_noop | candidate | 0.921 | 0.910–1.082 | 0.336 | — | 0 |
| fetch_noop | candidate | 0.112 | 0.099–0.120 | 0.114 | — | 0 |
| push_incremental | candidate | 278.815 | 273.857–278.900 | 220.039 | 3.59 | 15806003 |
| fetch_incremental | candidate | 297.845 | 296.996–299.161 | 220.674 | 3.36 | 15806513 |
| pull_fast_forward | candidate | 301.271 | 296.726–304.551 | 224.179 | 3.32 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.77 | 2092.551 | 1087.622 | 263662 | 20541 |
| clone_initial | candidate | 131.53 | 2179.349 | 1133.868 | 284328 | 32259 |
| push_noop | candidate | 44.44 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.44 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.25 | 47.263 | 15.928 | 10243 | 313 |
| fetch_incremental | candidate | 50.56 | 62.835 | 15.928 | 14040 | 313 |
| pull_fast_forward | candidate | 50.42 | 62.838 | 16.978 | 14056 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
