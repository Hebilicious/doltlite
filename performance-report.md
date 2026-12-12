# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-12 04:17 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/48920908758)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.09× | 1.8% | **PASS** |
| Writes | 1.62× | 1.7% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.82× | 1.5% | **PASS** |
| Writes | 1.11× | 3.8% | **FAIL** |
| Autocommit writes | 1.95× | 4.3% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.11× | 1.4% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.07× | 0.9% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.06× | 3.0% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.14× | 2.5% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.56× | 1.6% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.68× | 1.1% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.63× | 2.7% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.60× | 2.2% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.76× | 1.0% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.91× | 1.2% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.76× | 2.6% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.83× | 1.8% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 0.94× | 16.4% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.37× | 1.6% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.11× | 3.8% | **FAIL** |
| File-backed | Writes | compositepk | 8 | 55 | 1.00× | 3.8% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.00× | 1.1% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.02× | 1.2% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 0.96× | 2.9% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.07× | 1.5% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.22× | 51.2% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.08× | 1.8% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 1.65× | 4.3% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 1.83× | 4.3% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.24ms | 22.40ms | 1.2× | 2.0% | PASS |
| mem_reads | `oltp_range_select` | 8.90ms | 9.26ms | 1.0× | 2.7% | PASS |
| mem_reads | `oltp_sum_range` | 7.88ms | 8.60ms | 1.1× | 3.0% | PASS |
| mem_reads | `oltp_order_range` | 2.20ms | 2.35ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.10ms | 3.21ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.11ms | 4.02ms | 1.3× | 2.2% | PASS |
| mem_reads | `select_random_points` | 10.32ms | 9.35ms | 0.9× | 1.4% | PASS |
| mem_reads | `select_random_ranges` | 3.74ms | 3.73ms | 1.0× | 1.6% | PASS |
| mem_reads | `covering_index_scan` | 5.88ms | 7.72ms | 1.3× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 25.24ms | 26.80ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 4.47ms | 6.38ms | 1.4× | 3.8% | PASS |
| mem_reads | `index_join_scan` | 2.58ms | 4.35ms | 1.7× | 1.2% | PASS |
| mem_reads | `types_table_scan` | 850.98ms | 653.36ms | 0.8× | 0.9% | PASS |
| mem_reads | `table_scan` | 952.33ms | 730.13ms | 0.8× | 0.5% | PASS |
| mem_reads | `oltp_read_only` | 82.11ms | 89.62ms | 1.1× | 1.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 140.82ms | 206.50ms | 1.5× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 12.27ms | 20.40ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 40.62ms | 71.05ms | 1.7× | 1.9% | PASS |
| mem_writes | `oltp_update_non_index` | 29.20ms | 43.53ms | 1.5× | 1.7% | PASS |
| mem_writes | `oltp_delete_insert` | 36.02ms | 56.67ms | 1.6× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 17.89ms | 33.46ms | 1.9× | 1.5% | PASS |
| mem_writes | `types_delete_insert` | 19.87ms | 23.96ms | 1.2× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 51.88ms | 75.55ms | 1.5× | 2.1% | PASS |
| file_reads | `oltp_point_select` | 88.87ms | 38.77ms | 0.4× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 16.18ms | 11.14ms | 0.7× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 15.41ms | 10.58ms | 0.7× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 3.01ms | 2.61ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_distinct_range` | 3.89ms | 3.44ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 10.48ms | 6.07ms | 0.6× | 0.9% | PASS |
| file_reads | `select_random_points` | 18.12ms | 11.33ms | 0.6× | 1.1% | PASS |
| file_reads | `select_random_ranges` | 10.93ms | 5.54ms | 0.5× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 13.46ms | 9.79ms | 0.7× | 0.9% | PASS |
| file_reads | `groupby_scan` | 26.23ms | 27.16ms | 1.0× | 0.8% | PASS |
| file_reads | `index_join` | 8.49ms | 7.70ms | 0.9× | 1.5% | PASS |
| file_reads | `index_join_scan` | 3.49ms | 4.69ms | 1.3× | 1.4% | PASS |
| file_reads | `types_table_scan` | 849.63ms | 654.90ms | 0.8× | 1.0% | PASS |
| file_reads | `table_scan` | 1.02s | 741.77ms | 0.7× | 2.5% | PASS |
| file_reads | `oltp_read_only` | 187.21ms | 114.99ms | 0.6× | 1.6% | PASS |
| file_writes | `oltp_bulk_insert` | 197.79ms | 261.92ms | 1.3× | 9.1% | PASS |
| file_writes | `oltp_insert` | 30.39ms | 33.18ms | 1.1× | 18.8% | PASS |
| file_writes | `oltp_update_index` | 145.14ms | 142.83ms | 1.0× | 12.2% | PASS |
| file_writes | `oltp_update_non_index` | 126.31ms | 85.70ms | 0.7× | 19.2% | PASS |
| file_writes | `oltp_delete_insert` | 131.69ms | 112.42ms | 0.9× | 13.9% | PASS |
| file_writes | `oltp_write_only` | 103.19ms | 84.47ms | 0.8× | 27.1% | PASS |
| file_writes | `types_delete_insert` | 79.45ms | 56.73ms | 0.7× | 21.0% | PASS |
| file_writes | `oltp_read_write` | 136.33ms | 124.33ms | 0.9× | 11.6% | PASS |
| ac_reads | `oltp_point_select` | 42.40ms | 38.97ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_range_select` | 11.40ms | 11.12ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_sum_range` | 10.49ms | 10.44ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 2.59ms | 2.59ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 3.43ms | 3.44ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_index_scan` | 5.83ms | 6.05ms | 1.0× | 1.1% | PASS |
| ac_reads | `select_random_points` | 13.46ms | 11.26ms | 0.8× | 1.4% | PASS |
| ac_reads | `select_random_ranges` | 6.33ms | 5.53ms | 0.9× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 8.78ms | 9.79ms | 1.1× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 25.61ms | 27.06ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 6.23ms | 7.86ms | 1.3× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 3.08ms | 4.77ms | 1.5× | 1.7% | PASS |
| ac_reads | `types_table_scan` | 853.98ms | 655.89ms | 0.8× | 0.8% | PASS |
| ac_reads | `table_scan` | 1.05s | 749.50ms | 0.7× | 1.5% | PASS |
| ac_reads | `oltp_read_only` | 120.48ms | 115.19ms | 1.0× | 1.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 36.39ms | 39.00ms | 1.1× | 51.5% | PASS |
| ac_writes | `oltp_insert_ac` | 38.15ms | 97.57ms | 2.6× | 81.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 38.08ms | 150.29ms | 3.9× (paired 3.0×) | 68.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.59ms | 49.32ms | 2.3× | 44.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 28.43ms | 59.73ms | 2.1× | 44.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 29.93ms | 61.66ms | 2.1× | 59.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.68ms | 46.21ms | 2.3× | 27.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 38.37ms | 105.54ms | 2.8× | 50.8% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.99ms | 24.38ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_range_select` | 12.05ms | 11.30ms | 0.9× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 12.01ms | 10.76ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_order_range` | 2.36ms | 2.40ms | 1.0× | 1.9% | PASS |
| mem_reads | `oltp_distinct_range` | 3.09ms | 3.15ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 2.84ms | 4.58ms | 1.6× | 1.4% | PASS |
| mem_reads | `select_random_points` | 17.79ms | 16.56ms | 0.9× | 1.5% | PASS |
| mem_reads | `select_random_ranges` | 4.72ms | 4.38ms | 0.9× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 4.80ms | 6.87ms | 1.4× | 0.8% | PASS |
| mem_reads | `groupby_scan` | 23.71ms | 24.24ms | 1.0× | 0.4% | PASS |
| mem_reads | `index_join` | 9.31ms | 7.42ms | 0.8× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 2.70ms | 5.22ms | 1.9× | 2.2% | PASS |
| mem_reads | `types_table_scan` | 778.28ms | 579.73ms | 0.7× | 0.7% | PASS |
| mem_reads | `table_scan` | 870.41ms | 652.85ms | 0.8× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 96.78ms | 97.33ms | 1.0× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 148.15ms | 198.74ms | 1.3× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 11.65ms | 23.98ms | 2.1× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 48.42ms | 97.55ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 34.94ms | 57.49ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 39.49ms | 69.74ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_write_only` | 20.53ms | 40.69ms | 2.0× | 0.9% | PASS |
| mem_writes | `types_delete_insert` | 27.82ms | 33.70ms | 1.2× | 1.3% | PASS |
| mem_writes | `oltp_read_write` | 67.21ms | 92.87ms | 1.4× | 0.6% | PASS |
| file_reads | `oltp_point_select` | 46.88ms | 29.89ms | 0.6× | 0.5% | PASS |
| file_reads | `oltp_range_select` | 15.09ms | 12.32ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_sum_range` | 15.09ms | 11.80ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_order_range` | 2.75ms | 2.57ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_distinct_range` | 3.44ms | 3.30ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 5.14ms | 5.19ms | 1.0× | 1.1% | PASS |
| file_reads | `select_random_points` | 21.23ms | 17.54ms | 0.8× | 1.4% | PASS |
| file_reads | `select_random_ranges` | 7.07ms | 5.07ms | 0.7× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 7.14ms | 7.74ms | 1.1× | 0.5% | PASS |
| file_reads | `groupby_scan` | 23.98ms | 24.52ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 10.79ms | 8.08ms | 0.7× | 1.8% | PASS |
| file_reads | `index_join_scan` | 3.10ms | 5.62ms | 1.8× | 2.2% | PASS |
| file_reads | `types_table_scan` | 782.54ms | 582.21ms | 0.7× | 0.9% | PASS |
| file_reads | `table_scan` | 890.49ms | 651.16ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_read_only` | 129.94ms | 104.77ms | 0.8× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 163.32ms | 211.57ms | 1.3× | 1.2% | PASS |
| file_writes | `oltp_insert` | 15.53ms | 28.78ms | 1.9× | 2.0% | PASS |
| file_writes | `oltp_update_index` | 65.63ms | 106.97ms | 1.6× | 1.3% | PASS |
| file_writes | `oltp_update_non_index` | 49.93ms | 65.87ms | 1.3× | 1.7% | PASS |
| file_writes | `oltp_delete_insert` | 57.18ms | 77.14ms | 1.3× | 1.6% | PASS |
| file_writes | `oltp_write_only` | 34.54ms | 47.70ms | 1.4× | 2.4% | PASS |
| file_writes | `types_delete_insert` | 43.51ms | 40.38ms | 0.9× | 1.9% | PASS |
| file_writes | `oltp_read_write` | 82.31ms | 101.22ms | 1.2× | 1.5% | PASS |
| ac_reads | `oltp_point_select` | 32.14ms | 29.61ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_range_select` | 12.79ms | 11.85ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_sum_range` | 12.97ms | 11.39ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_order_range` | 2.60ms | 2.51ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_distinct_range` | 3.26ms | 3.22ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 3.67ms | 5.03ms | 1.4× | 1.5% | PASS |
| ac_reads | `select_random_points` | 19.59ms | 17.39ms | 0.9× | 1.7% | PASS |
| ac_reads | `select_random_ranges` | 5.79ms | 5.00ms | 0.9× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 5.62ms | 7.64ms | 1.4× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 23.88ms | 24.46ms | 1.0× | 0.3% | PASS |
| ac_reads | `index_join` | 10.41ms | 8.27ms | 0.8× | 1.8% | PASS |
| ac_reads | `index_join_scan` | 3.05ms | 5.70ms | 1.9× | 2.8% | PASS |
| ac_reads | `types_table_scan` | 779.71ms | 582.47ms | 0.7× | 0.8% | PASS |
| ac_reads | `table_scan` | 872.89ms | 652.33ms | 0.7× | 1.1% | PASS |
| ac_reads | `oltp_read_only` | 107.07ms | 104.16ms | 1.0× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.18ms | 12.81ms | 1.4× | 0.8% | PASS |
| ac_writes | `oltp_insert_ac` | 10.45ms | 19.18ms | 1.8× | 1.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.79ms | 31.51ms | 2.9× | 2.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.95ms | 16.54ms | 1.8× | 1.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.32ms | 25.38ms | 2.5× | 2.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.23ms | 23.76ms | 2.3× | 2.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.38ms | 17.18ms | 1.8× | 1.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.70ms | 28.60ms | 2.1× | 1.3% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.26ms | 24.61ms | 0.9× | 3.7% | PASS |
| mem_reads | `oltp_range_select` | 12.07ms | 10.93ms | 0.9× | 4.3% | PASS |
| mem_reads | `oltp_sum_range` | 11.80ms | 11.04ms | 0.9× | 2.6% | PASS |
| mem_reads | `oltp_order_range` | 2.36ms | 2.40ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 2.85ms | 2.87ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.84ms | 4.97ms | 1.7× | 2.2% | PASS |
| mem_reads | `select_random_points` | 19.97ms | 16.59ms | 0.8× | 3.0% | PASS |
| mem_reads | `select_random_ranges` | 5.04ms | 4.39ms | 0.9× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 4.20ms | 7.45ms | 1.8× | 2.6% | PASS |
| mem_reads | `groupby_scan` | 22.81ms | 22.29ms | 1.0× | 1.0% | PASS |
| mem_reads | `index_join` | 8.88ms | 7.70ms | 0.9× | 8.0% | PASS |
| mem_reads | `index_join_scan` | 3.08ms | 5.33ms | 1.7× | 4.9% | PASS |
| mem_reads | `types_table_scan` | 733.52ms | 539.24ms | 0.7× | 3.3% | PASS |
| mem_reads | `table_scan` | 883.96ms | 621.85ms | 0.7× | 3.1% | PASS |
| mem_reads | `oltp_read_only` | 91.59ms | 82.69ms | 0.9× | 3.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 144.59ms | 202.33ms | 1.4× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 11.44ms | 24.74ms | 2.2× | 1.8% | PASS |
| mem_writes | `oltp_update_index` | 50.13ms | 96.83ms | 1.9× | 3.7% | PASS |
| mem_writes | `oltp_update_non_index` | 38.31ms | 56.10ms | 1.5× | 2.8% | PASS |
| mem_writes | `oltp_delete_insert` | 38.72ms | 68.54ms | 1.8× | 2.6% | PASS |
| mem_writes | `oltp_write_only` | 21.11ms | 41.41ms | 2.0× | 2.6% | PASS |
| mem_writes | `types_delete_insert` | 27.92ms | 31.95ms | 1.1× | 3.3% | PASS |
| mem_writes | `oltp_read_write` | 74.82ms | 91.65ms | 1.2× | 4.5% | PASS |
| file_reads | `oltp_point_select` | 81.42ms | 38.35ms | 0.5× | 2.6% | PASS |
| file_reads | `oltp_range_select` | 17.64ms | 12.06ms | 0.7× | 2.5% | PASS |
| file_reads | `oltp_sum_range` | 17.78ms | 12.60ms | 0.7× | 2.9% | PASS |
| file_reads | `oltp_order_range` | 3.02ms | 2.60ms | 0.9× | 2.5% | PASS |
| file_reads | `oltp_distinct_range` | 3.51ms | 3.05ms | 0.9× | 2.0% | PASS |
| file_reads | `oltp_index_scan` | 8.80ms | 6.22ms | 0.7× | 2.7% | PASS |
| file_reads | `select_random_points` | 25.34ms | 16.77ms | 0.7× | 5.5% | PASS |
| file_reads | `select_random_ranges` | 10.68ms | 5.75ms | 0.5× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 10.68ms | 8.83ms | 0.8× | 3.4% | PASS |
| file_reads | `groupby_scan` | 22.78ms | 21.54ms | 0.9× | 1.4% | PASS |
| file_reads | `index_join` | 12.92ms | 8.86ms | 0.7× | 4.8% | PASS |
| file_reads | `index_join_scan` | 3.74ms | 5.24ms | 1.4× | 5.8% | PASS |
| file_reads | `types_table_scan` | 728.01ms | 532.62ms | 0.7× | 2.8% | PASS |
| file_reads | `table_scan` | 801.31ms | 569.66ms | 0.7× | 2.6% | PASS |
| file_reads | `oltp_read_only` | 161.48ms | 98.89ms | 0.6× | 2.2% | PASS |
| file_writes | `oltp_bulk_insert` | 209.48ms | 260.12ms | 1.2× | 3.4% | PASS |
| file_writes | `oltp_insert` | 18.99ms | 46.42ms | 2.4× | 5.1% | FAIL |
| file_writes | `oltp_update_index` | 145.53ms | 161.60ms | 1.1× | 3.4% | PASS |
| file_writes | `oltp_update_non_index` | 130.26ms | 111.46ms | 0.9× | 3.7% | PASS |
| file_writes | `oltp_delete_insert` | 150.88ms | 130.11ms | 0.9× | 7.0% | PASS |
| file_writes | `oltp_write_only` | 101.01ms | 90.10ms | 0.9× | 3.5% | PASS |
| file_writes | `types_delete_insert` | 110.13ms | 68.95ms | 0.6× | 3.8% | PASS |
| file_writes | `oltp_read_write` | 157.36ms | 139.73ms | 0.9× | 4.6% | PASS |
| ac_reads | `oltp_point_select` | 44.45ms | 39.04ms | 0.9× | 3.0% | PASS |
| ac_reads | `oltp_range_select` | 13.64ms | 11.87ms | 0.9× | 3.0% | PASS |
| ac_reads | `oltp_sum_range` | 13.11ms | 11.64ms | 0.9× | 3.7% | PASS |
| ac_reads | `oltp_order_range` | 2.60ms | 2.49ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.18ms | 3.05ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 5.29ms | 6.35ms | 1.2× | 1.8% | PASS |
| ac_reads | `select_random_points` | 19.91ms | 16.30ms | 0.8× | 4.5% | PASS |
| ac_reads | `select_random_ranges` | 7.08ms | 5.87ms | 0.8× | 1.8% | PASS |
| ac_reads | `covering_index_scan` | 7.04ms | 8.81ms | 1.3× | 2.0% | PASS |
| ac_reads | `groupby_scan` | 23.27ms | 22.45ms | 1.0× | 1.7% | PASS |
| ac_reads | `index_join` | 10.81ms | 9.06ms | 0.8× | 6.2% | PASS |
| ac_reads | `index_join_scan` | 3.43ms | 5.26ms | 1.5× | 6.1% | PASS |
| ac_reads | `types_table_scan` | 811.92ms | 625.77ms | 0.8× | 1.6% | PASS |
| ac_reads | `table_scan` | 875.01ms | 627.00ms | 0.7× | 3.8% | PASS |
| ac_reads | `oltp_read_only` | 112.42ms | 100.75ms | 0.9× | 2.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.84ms | 26.64ms | 1.1× | 3.0% | PASS |
| ac_writes | `oltp_insert_ac` | 27.51ms | 41.46ms | 1.5× | 4.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.24ms | 60.14ms | 2.2× | 6.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.32ms | 34.35ms | 1.6× | 3.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.78ms | 44.37ms | 1.7× | 4.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.37ms | 44.12ms | 1.7× | 5.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.33ms | 37.56ms | 1.7× | 4.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.63ms | 49.04ms | 1.7× | 3.8% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.90ms | 23.24ms | 1.1× | 3.4% | PASS |
| mem_reads | `oltp_range_select` | 10.73ms | 11.80ms | 1.1× | 2.7% | PASS |
| mem_reads | `oltp_sum_range` | 9.98ms | 11.49ms | 1.2× | 3.1% | PASS |
| mem_reads | `oltp_order_range` | 2.16ms | 2.30ms | 1.1× | 2.5% | PASS |
| mem_reads | `oltp_distinct_range` | 2.70ms | 2.80ms | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.83ms | 3.66ms | 1.3× | 3.4% | PASS |
| mem_reads | `select_random_points` | 16.07ms | 16.87ms | 1.1× | 2.6% | PASS |
| mem_reads | `select_random_ranges` | 4.15ms | 4.64ms | 1.1× | 4.3% | PASS |
| mem_reads | `covering_index_scan` | 4.03ms | 5.54ms | 1.4× | 1.8% | PASS |
| mem_reads | `groupby_scan` | 20.88ms | 21.82ms | 1.0× | 1.4% | PASS |
| mem_reads | `index_join` | 4.86ms | 6.32ms | 1.3× | 1.8% | PASS |
| mem_reads | `index_join_scan` | 2.36ms | 4.42ms | 1.9× | 7.3% | PASS |
| mem_reads | `types_table_scan` | 671.80ms | 462.65ms | 0.7× | 1.0% | PASS |
| mem_reads | `table_scan` | 756.89ms | 524.21ms | 0.7× | 2.3% | PASS |
| mem_reads | `oltp_read_only` | 78.99ms | 87.56ms | 1.1× | 2.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 142.54ms | 186.17ms | 1.3× | 1.4% | PASS |
| mem_writes | `oltp_insert` | 11.04ms | 20.38ms | 1.8× | 1.5% | PASS |
| mem_writes | `oltp_update_index` | 42.34ms | 74.63ms | 1.8× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 34.29ms | 50.60ms | 1.5× | 2.5% | PASS |
| mem_writes | `oltp_delete_insert` | 33.02ms | 59.33ms | 1.8× | 3.4% | PASS |
| mem_writes | `oltp_write_only` | 18.53ms | 35.15ms | 1.9× | 2.2% | PASS |
| mem_writes | `types_delete_insert` | 21.86ms | 28.77ms | 1.3× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 57.51ms | 81.57ms | 1.4× | 3.0% | PASS |
| file_reads | `oltp_point_select` | 76.14ms | 38.85ms | 0.5× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 17.95ms | 14.24ms | 0.8× | 2.5% | PASS |
| file_reads | `oltp_sum_range` | 16.12ms | 13.18ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_order_range` | 3.01ms | 2.65ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 3.48ms | 3.14ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 8.58ms | 5.75ms | 0.7× | 2.1% | PASS |
| file_reads | `select_random_points` | 23.54ms | 19.92ms | 0.8× | 2.3% | PASS |
| file_reads | `select_random_ranges` | 9.90ms | 6.46ms | 0.7× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 10.12ms | 8.10ms | 0.8× | 2.2% | PASS |
| file_reads | `groupby_scan` | 22.05ms | 22.00ms | 1.0× | 0.8% | PASS |
| file_reads | `index_join` | 8.08ms | 8.28ms | 1.0× | 4.6% | PASS |
| file_reads | `index_join_scan` | 3.45ms | 4.97ms | 1.4× | 6.2% | PASS |
| file_reads | `types_table_scan` | 673.38ms | 463.62ms | 0.7× | 1.8% | PASS |
| file_reads | `table_scan` | 761.30ms | 525.65ms | 0.7× | 2.5% | PASS |
| file_reads | `oltp_read_only` | 148.73ms | 102.81ms | 0.7× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 195.24ms | 238.75ms | 1.2× | 3.6% | PASS |
| file_writes | `oltp_insert` | 19.48ms | 30.31ms | 1.6× | 8.6% | PASS |
| file_writes | `oltp_update_index` | 140.87ms | 129.18ms | 0.9× | 3.2% | PASS |
| file_writes | `oltp_update_non_index` | 120.53ms | 89.22ms | 0.7× | 2.1% | PASS |
| file_writes | `oltp_delete_insert` | 112.23ms | 99.28ms | 0.9× | 2.4% | PASS |
| file_writes | `oltp_write_only` | 83.98ms | 78.30ms | 0.9× | 5.6% | PASS |
| file_writes | `types_delete_insert` | 74.38ms | 58.45ms | 0.8× | 4.8% | PASS |
| file_writes | `oltp_read_write` | 121.99ms | 126.60ms | 1.0× | 4.0% | PASS |
| ac_reads | `oltp_point_select` | 37.92ms | 37.47ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_range_select` | 12.51ms | 13.59ms | 1.1× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 11.95ms | 13.14ms | 1.1× | 1.5% | PASS |
| ac_reads | `oltp_order_range` | 2.37ms | 2.45ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 2.96ms | 3.04ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 4.84ms | 5.50ms | 1.1× | 1.7% | PASS |
| ac_reads | `select_random_points` | 18.84ms | 19.75ms | 1.0× | 1.5% | PASS |
| ac_reads | `select_random_ranges` | 6.35ms | 6.53ms | 1.0× | 1.3% | PASS |
| ac_reads | `covering_index_scan` | 6.02ms | 7.23ms | 1.2× | 2.0% | PASS |
| ac_reads | `groupby_scan` | 21.23ms | 21.99ms | 1.0× | 1.5% | PASS |
| ac_reads | `index_join` | 6.10ms | 7.97ms | 1.3× | 2.9% | PASS |
| ac_reads | `index_join_scan` | 2.98ms | 4.81ms | 1.6× | 4.4% | PASS |
| ac_reads | `types_table_scan` | 699.55ms | 484.74ms | 0.7× | 0.7% | PASS |
| ac_reads | `table_scan` | 787.92ms | 550.02ms | 0.7× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 105.83ms | 109.03ms | 1.0× | 1.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.50ms | 30.66ms | 1.6× | 4.9% | PASS |
| ac_writes | `oltp_insert_ac` | 23.60ms | 41.33ms | 1.8× | 5.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.99ms | 54.08ms | 2.2× | 3.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.11ms | 35.54ms | 1.8× | 4.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.09ms | 43.73ms | 2.0× | 3.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.56ms | 43.08ms | 1.9× | 4.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.77ms | 35.13ms | 1.6× | 6.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.33ms | 47.57ms | 1.9× | 3.5% | PASS |

</details>

</details>

## Version-control latency

Wall time: 6m 14s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 22.89ms | 38.00ms | 60.2% | 2.2% | PASS |
| `status_dirty_many_tables` | 24.68ms | 42.00ms | 58.8% | 1.7% | PASS |
| `diff_regular_working_one_table` | 21.76ms | 33.00ms | 66.0% | 2.3% | PASS |
| `diff_regular_working_many_tables` | 28.29ms | 50.00ms | 56.6% | 1.6% | PASS |
| `diff_stat_working_many_tables` | 27.76ms | 48.00ms | 57.8% | 1.5% | PASS |
| `diff_schema_working_many_tables` | 28.25ms | 48.00ms | 58.9% | 2.1% | PASS |
| `branch_list_many_branches` | 16.05ms | 25.00ms | 64.2% | 3.5% | PASS |
| `branch_create_delete` | 21.01ms | 27.00ms | 77.8% | 2.4% | PASS |
| `at_literal_deep_history` | 17.78ms | 28.00ms | 63.5% | 2.8% | PASS |
| `diff_literal_deep_history` | 17.58ms | 28.00ms | 62.8% | 3.6% | PASS |
| `history_literal_deep_history` | 18.02ms | 30.00ms | 60.1% | 2.0% | PASS |
| `checkout_branch_clean` | 23.41ms | 43.00ms | 54.4% | 1.6% | PASS |
| `merge_data_no_conflicts` | 18.74ms | 33.00ms | 56.8% | 1.6% | PASS |
| `merge_data_secondary_index` | 712.65ms | 944.00ms | 75.5% | 1.7% | PASS |
| `merge_schema_no_conflicts` | 15.61ms | 24.00ms | 65.0% | 2.3% | PASS |
| `merge_data_conflicts` | 20.57ms | 33.00ms | 62.3% | 1.7% | PASS |
| `merge_data_conflicts_with_resolve` | 22.19ms | 34.00ms | 65.3% | 2.9% | PASS |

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
| copy_fsync | candidate | 417.197 | 415.862–558.176 | 34.206 | 239.69 | 107968301 |
| push_initial | candidate | 682.059 | 680.030–697.324 | 300.346 | 146.61 | 107956807 |
| clone_initial | candidate | 704.254 | 700.691–708.158 | 314.403 | 141.99 | 108475105 |
| push_noop | candidate | 0.701 | 0.662–0.715 | 0.232 | — | 0 |
| fetch_noop | candidate | 0.090 | 0.084–0.094 | 0.090 | — | 0 |
| push_incremental | candidate | 69.776 | 69.479–74.837 | 40.576 | 14.33 | 7909775 |
| fetch_incremental | candidate | 75.709 | 75.183–76.595 | 47.739 | 13.21 | 7910084 |
| pull_fast_forward | candidate | 80.957 | 78.589–87.353 | 48.856 | 12.35 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.57 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.27 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.73 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.73 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.73 | 10.738 | 7.910 | 1374 | 125 |
| fetch_incremental | candidate | 41.73 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.73 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 4150.367 | 3564.599–4153.097 | 556.173 | 240.94 | 1087718066 |
| push_initial | candidate | 5854.019 | 5796.334–6893.912 | 3188.997 | 170.82 | 1079566310 |
| clone_initial | candidate | 4394.692 | 4372.015–4609.064 | 3434.995 | 227.55 | 1102407396 |
| push_noop | candidate | 0.433 | 0.387–0.467 | 0.200 | — | 0 |
| fetch_noop | candidate | 0.088 | 0.072–0.088 | 0.089 | — | 0 |
| push_incremental | candidate | 183.011 | 179.652–184.378 | 179.627 | 5.46 | 15806003 |
| fetch_incremental | candidate | 194.455 | 192.169–197.502 | 191.174 | 5.14 | 15806513 |
| pull_fast_forward | candidate | 190.654 | 189.858–191.307 | 186.421 | 5.25 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.74 | 2091.285 | 1087.622 | 263353 | 20541 |
| clone_initial | candidate | 131.62 | 2178.083 | 1133.868 | 284019 | 32259 |
| push_noop | candidate | 44.09 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.09 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.36 | 46.252 | 15.928 | 9996 | 313 |
| fetch_incremental | candidate | 50.43 | 61.836 | 15.928 | 13796 | 313 |
| pull_fast_forward | candidate | 50.62 | 61.839 | 16.978 | 13812 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
