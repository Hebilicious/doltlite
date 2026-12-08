# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-08 00:48 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/47941595784)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.12× | 1.5% | **PASS** |
| Writes | 1.63× | 1.3% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.89× | 1.2% | **PASS** |
| Writes | 1.10× | 2.2% | **PASS** |
| Autocommit writes | 1.87× | 2.6% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.17× | 2.7% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.08× | 0.8% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.08× | 3.5% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.13× | 1.3% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.57× | 2.1% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.70× | 1.0% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.67× | 2.3% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.59× | 1.1% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.77× | 1.7% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.91× | 0.7% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.91× | 2.3% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.97× | 1.1% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 0.94× | 5.6% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.06× | 5.6% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.05× | 2.5% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.37× | 1.2% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.05× | 1.4% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.03× | 0.7% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.04× | 1.8% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.09× | 0.9% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 1.68× | 3.5% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 1.99× | 2.8% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 1.73× | 2.0% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.06× | 1.2% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 13.55ms | 16.21ms | 1.2× | 3.5% | PASS |
| mem_reads | `oltp_range_select` | 5.20ms | 6.47ms | 1.2× | 4.3% | PASS |
| mem_reads | `oltp_sum_range` | 4.99ms | 6.40ms | 1.3× | 4.2% | PASS |
| mem_reads | `oltp_order_range` | 1.46ms | 1.70ms | 1.2× | 2.5% | PASS |
| mem_reads | `oltp_distinct_range` | 2.03ms | 2.23ms | 1.1× | 1.7% | PASS |
| mem_reads | `oltp_index_scan` | 2.26ms | 2.97ms | 1.3× | 2.7% | PASS |
| mem_reads | `select_random_points` | 8.19ms | 7.74ms | 0.9× | 5.6% | PASS |
| mem_reads | `select_random_ranges` | 2.48ms | 2.65ms | 1.1× | 5.8% | PASS |
| mem_reads | `covering_index_scan` | 3.83ms | 5.10ms | 1.3× | 1.5% | PASS |
| mem_reads | `groupby_scan` | 16.34ms | 17.08ms | 1.0× | 1.7% | PASS |
| mem_reads | `index_join` | 3.32ms | 4.58ms | 1.4× | 2.6% | PASS |
| mem_reads | `index_join_scan` | 1.73ms | 3.78ms | 2.2× | 3.9% | PASS |
| mem_reads | `types_table_scan` | 644.10ms | 400.56ms | 0.6× | 1.3% | PASS |
| mem_reads | `table_scan` | 747.75ms | 476.04ms | 0.6× | 1.3% | PASS |
| mem_reads | `oltp_read_only` | 57.54ms | 62.41ms | 1.1× | 2.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 107.21ms | 159.42ms | 1.5× | 1.3% | PASS |
| mem_writes | `oltp_insert` | 9.18ms | 15.73ms | 1.7× | 1.7% | PASS |
| mem_writes | `oltp_update_index` | 32.65ms | 57.90ms | 1.8× | 2.3% | PASS |
| mem_writes | `oltp_update_non_index` | 23.80ms | 35.78ms | 1.5× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 28.14ms | 44.14ms | 1.6× | 2.1% | PASS |
| mem_writes | `oltp_write_only` | 13.80ms | 26.30ms | 1.9× | 2.3% | PASS |
| mem_writes | `types_delete_insert` | 16.15ms | 18.45ms | 1.1× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 39.68ms | 58.42ms | 1.5× | 2.3% | PASS |
| file_reads | `oltp_point_select` | 67.37ms | 30.98ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 11.97ms | 8.62ms | 0.7× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 11.58ms | 8.27ms | 0.7× | 1.7% | PASS |
| file_reads | `oltp_order_range` | 2.29ms | 2.04ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 2.76ms | 2.52ms | 0.9× | 2.2% | PASS |
| file_reads | `oltp_index_scan` | 8.05ms | 4.91ms | 0.6× | 1.7% | PASS |
| file_reads | `select_random_points` | 14.81ms | 9.99ms | 0.7× | 3.9% | PASS |
| file_reads | `select_random_ranges` | 8.16ms | 4.37ms | 0.5× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 9.73ms | 7.29ms | 0.7× | 1.7% | PASS |
| file_reads | `groupby_scan` | 18.60ms | 18.65ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 6.95ms | 6.59ms | 0.9× | 3.7% | PASS |
| file_reads | `index_join_scan` | 2.90ms | 4.11ms | 1.4× | 4.4% | PASS |
| file_reads | `types_table_scan` | 648.28ms | 406.00ms | 0.6× | 1.2% | PASS |
| file_reads | `table_scan` | 737.33ms | 472.49ms | 0.6× | 1.0% | PASS |
| file_reads | `oltp_read_only` | 133.93ms | 81.22ms | 0.6× | 2.5% | PASS |
| file_writes | `oltp_bulk_insert` | 140.96ms | 199.81ms | 1.4× | 1.9% | PASS |
| file_writes | `oltp_insert` | 19.86ms | 23.78ms | 1.2× | 11.1% | PASS |
| file_writes | `oltp_update_index` | 121.41ms | 105.96ms | 0.9× | 5.5% | PASS |
| file_writes | `oltp_update_non_index` | 100.44ms | 71.09ms | 0.7× | 5.7% | PASS |
| file_writes | `oltp_delete_insert` | 101.39ms | 84.05ms | 0.8× | 5.2% | PASS |
| file_writes | `oltp_write_only` | 71.80ms | 59.74ms | 0.8× | 6.0% | PASS |
| file_writes | `types_delete_insert` | 60.82ms | 40.42ms | 0.7× | 1.6% | PASS |
| file_writes | `oltp_read_write` | 93.97ms | 89.83ms | 1.0× | 8.7% | PASS |
| ac_reads | `oltp_point_select` | 30.26ms | 29.59ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 7.39ms | 7.98ms | 1.1× | 1.7% | PASS |
| ac_reads | `oltp_sum_range` | 7.03ms | 7.69ms | 1.1× | 1.8% | PASS |
| ac_reads | `oltp_order_range` | 1.70ms | 1.87ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_distinct_range` | 2.19ms | 2.37ms | 1.1× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 4.03ms | 4.43ms | 1.1× | 1.4% | PASS |
| ac_reads | `select_random_points` | 9.68ms | 9.23ms | 1.0× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 4.28ms | 4.12ms | 1.0× | 1.7% | PASS |
| ac_reads | `covering_index_scan` | 5.62ms | 6.64ms | 1.2× | 1.6% | PASS |
| ac_reads | `groupby_scan` | 16.62ms | 17.29ms | 1.0× | 1.2% | PASS |
| ac_reads | `index_join` | 4.38ms | 5.62ms | 1.3× | 2.2% | PASS |
| ac_reads | `index_join_scan` | 2.28ms | 3.76ms | 1.7× | 2.6% | PASS |
| ac_reads | `types_table_scan` | 643.39ms | 401.81ms | 0.6× | 1.4% | PASS |
| ac_reads | `table_scan` | 725.56ms | 463.53ms | 0.6× | 0.8% | PASS |
| ac_reads | `oltp_read_only` | 76.45ms | 78.07ms | 1.0× | 0.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 18.77ms | 25.83ms | 1.4× | 3.6% | PASS |
| ac_writes | `oltp_insert_ac` | 19.93ms | 32.09ms | 1.6× | 3.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.77ms | 45.98ms | 2.2× | 5.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 18.48ms | 28.28ms | 1.5× | 3.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 19.73ms | 34.79ms | 1.8× | 3.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 20.49ms | 34.67ms | 1.7× | 4.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.36ms | 28.68ms | 1.6× | 2.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 22.73ms | 38.66ms | 1.7× | 2.9% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.27ms | 27.34ms | 1.0× | 0.6% | PASS |
| mem_reads | `oltp_range_select` | 12.76ms | 12.80ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_sum_range` | 12.33ms | 11.56ms | 0.9× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 2.67ms | 2.79ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.44ms | 3.64ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.15ms | 4.81ms | 1.5× | 1.7% | PASS |
| mem_reads | `select_random_points` | 18.24ms | 17.02ms | 0.9× | 0.6% | PASS |
| mem_reads | `select_random_ranges` | 5.04ms | 4.74ms | 0.9× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 5.48ms | 7.98ms | 1.5× | 1.5% | PASS |
| mem_reads | `groupby_scan` | 28.59ms | 27.86ms | 1.0× | 0.4% | PASS |
| mem_reads | `index_join` | 9.27ms | 7.53ms | 0.8× | 1.5% | PASS |
| mem_reads | `index_join_scan` | 2.81ms | 5.20ms | 1.8× | 0.6% | PASS |
| mem_reads | `types_table_scan` | 846.63ms | 672.46ms | 0.8× | 0.4% | PASS |
| mem_reads | `table_scan` | 964.99ms | 744.40ms | 0.8× | 0.4% | PASS |
| mem_reads | `oltp_read_only` | 104.46ms | 108.94ms | 1.0× | 0.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 165.71ms | 231.57ms | 1.4× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 13.09ms | 26.93ms | 2.1× | 1.3% | PASS |
| mem_writes | `oltp_update_index` | 49.95ms | 101.92ms | 2.0× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 36.43ms | 61.33ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 41.23ms | 74.28ms | 1.8× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 20.97ms | 41.64ms | 2.0× | 1.0% | PASS |
| mem_writes | `types_delete_insert` | 29.36ms | 35.61ms | 1.2× | 0.9% | PASS |
| mem_writes | `oltp_read_write` | 70.05ms | 100.41ms | 1.4× | 0.6% | PASS |
| file_reads | `oltp_point_select` | 52.42ms | 32.57ms | 0.6× | 0.6% | PASS |
| file_reads | `oltp_range_select` | 15.33ms | 13.50ms | 0.9× | 0.7% | PASS |
| file_reads | `oltp_sum_range` | 15.11ms | 12.31ms | 0.8× | 0.7% | PASS |
| file_reads | `oltp_order_range` | 3.04ms | 2.93ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 3.85ms | 3.78ms | 1.0× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 5.90ms | 5.61ms | 1.0× | 1.0% | PASS |
| file_reads | `select_random_points` | 21.39ms | 18.14ms | 0.8× | 0.6% | PASS |
| file_reads | `select_random_ranges` | 7.92ms | 5.52ms | 0.7× | 0.6% | PASS |
| file_reads | `covering_index_scan` | 8.23ms | 8.79ms | 1.1× | 0.8% | PASS |
| file_reads | `groupby_scan` | 29.24ms | 28.17ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 11.08ms | 8.69ms | 0.8× | 0.8% | PASS |
| file_reads | `index_join_scan` | 3.28ms | 5.73ms | 1.7× | 1.3% | PASS |
| file_reads | `types_table_scan` | 849.30ms | 675.55ms | 0.8× | 0.3% | PASS |
| file_reads | `table_scan` | 968.57ms | 745.44ms | 0.8× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 141.07ms | 116.51ms | 0.8× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 247.96ms | 307.55ms | 1.2× | 0.8% | PASS |
| file_writes | `oltp_insert` | 27.77ms | 53.78ms | 1.9× | 2.1% | PASS |
| file_writes | `oltp_update_index` | 169.55ms | 192.46ms | 1.1× | 6.6% | PASS |
| file_writes | `oltp_update_non_index` | 142.66ms | 128.62ms | 0.9× | 6.7% | PASS |
| file_writes | `oltp_delete_insert` | 179.51ms | 150.34ms | 0.8× | 6.6% | PASS |
| file_writes | `oltp_write_only` | 120.34ms | 104.54ms | 0.9× | 2.0% | PASS |
| file_writes | `types_delete_insert` | 141.67ms | 83.24ms | 0.6× | 9.3% | PASS |
| file_writes | `oltp_read_write` | 169.07ms | 160.47ms | 0.9× | 4.6% | PASS |
| ac_reads | `oltp_point_select` | 35.84ms | 32.67ms | 0.9× | 0.5% | PASS |
| ac_reads | `oltp_range_select` | 13.89ms | 13.61ms | 1.0× | 0.5% | PASS |
| ac_reads | `oltp_sum_range` | 13.64ms | 12.42ms | 0.9× | 0.6% | PASS |
| ac_reads | `oltp_order_range` | 2.92ms | 2.95ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 3.70ms | 3.78ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 4.41ms | 5.67ms | 1.3× | 0.9% | PASS |
| ac_reads | `select_random_points` | 20.26ms | 18.31ms | 0.9× | 0.9% | PASS |
| ac_reads | `select_random_ranges` | 6.33ms | 5.53ms | 0.9× | 0.5% | PASS |
| ac_reads | `covering_index_scan` | 6.59ms | 8.80ms | 1.3× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 29.17ms | 28.20ms | 1.0× | 0.4% | PASS |
| ac_reads | `index_join` | 10.56ms | 8.71ms | 0.8× | 1.3% | PASS |
| ac_reads | `index_join_scan` | 3.16ms | 5.76ms | 1.8× | 1.1% | PASS |
| ac_reads | `types_table_scan` | 850.26ms | 675.79ms | 0.8× | 0.4% | PASS |
| ac_reads | `table_scan` | 968.10ms | 745.86ms | 0.8× | 0.2% | PASS |
| ac_reads | `oltp_read_only` | 116.35ms | 116.79ms | 1.0× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 24.14ms | 30.50ms | 1.3× | 2.8% | PASS |
| ac_writes | `oltp_insert_ac` | 25.72ms | 43.77ms | 1.7× | 2.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.05ms | 73.34ms | 2.8× | 3.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.45ms | 40.99ms | 1.7× | 3.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.21ms | 57.95ms | 2.3× | 2.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.12ms | 54.68ms | 2.2× | 2.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 24.35ms | 42.01ms | 1.7× | 3.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.11ms | 62.81ms | 2.2× | 2.0% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 22.15ms | 21.11ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_range_select` | 8.91ms | 9.75ms | 1.1× | 6.8% | PASS |
| mem_reads | `oltp_sum_range` | 8.52ms | 9.05ms | 1.1× | 6.5% | PASS |
| mem_reads | `oltp_order_range` | 1.96ms | 2.10ms | 1.1× | 3.5% | PASS |
| mem_reads | `oltp_distinct_range` | 2.74ms | 2.79ms | 1.0× | 3.6% | PASS |
| mem_reads | `oltp_index_scan` | 2.29ms | 3.51ms | 1.5× | 3.5% | PASS |
| mem_reads | `select_random_points` | 14.12ms | 13.11ms | 0.9× | 3.8% | PASS |
| mem_reads | `select_random_ranges` | 3.50ms | 3.63ms | 1.0× | 3.5% | PASS |
| mem_reads | `covering_index_scan` | 4.44ms | 6.19ms | 1.4× | 0.4% | PASS |
| mem_reads | `groupby_scan` | 21.32ms | 22.01ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 7.53ms | 6.55ms | 0.9× | 5.3% | PASS |
| mem_reads | `index_join_scan` | 2.13ms | 3.84ms | 1.8× | 3.9% | PASS |
| mem_reads | `types_table_scan` | 710.25ms | 537.64ms | 0.8× | 0.3% | PASS |
| mem_reads | `table_scan` | 806.87ms | 592.85ms | 0.7× | 0.9% | PASS |
| mem_reads | `oltp_read_only` | 83.74ms | 84.78ms | 1.0× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.40ms | 179.59ms | 1.3× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 10.81ms | 21.30ms | 2.0× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 38.83ms | 77.72ms | 2.0× | 2.8% | PASS |
| mem_writes | `oltp_update_non_index` | 26.45ms | 45.85ms | 1.7× | 1.5% | PASS |
| mem_writes | `oltp_delete_insert` | 31.79ms | 57.13ms | 1.8× | 2.8% | PASS |
| mem_writes | `oltp_write_only` | 16.68ms | 33.06ms | 2.0× | 3.9% | PASS |
| mem_writes | `types_delete_insert` | 24.66ms | 28.27ms | 1.1× | 2.8% | PASS |
| mem_writes | `oltp_read_write` | 58.55ms | 78.76ms | 1.3× | 1.8% | PASS |
| file_reads | `oltp_point_select` | 43.72ms | 27.23ms | 0.6× | 1.7% | PASS |
| file_reads | `oltp_range_select` | 12.19ms | 10.64ms | 0.9× | 4.2% | PASS |
| file_reads | `oltp_sum_range` | 11.48ms | 10.07ms | 0.9× | 3.4% | PASS |
| file_reads | `oltp_order_range` | 2.25ms | 2.19ms | 1.0× | 4.1% | PASS |
| file_reads | `oltp_distinct_range` | 2.93ms | 2.88ms | 1.0× | 3.0% | PASS |
| file_reads | `oltp_index_scan` | 4.63ms | 4.21ms | 0.9× | 2.1% | PASS |
| file_reads | `select_random_points` | 17.05ms | 14.44ms | 0.8× | 3.7% | PASS |
| file_reads | `select_random_ranges` | 6.39ms | 4.50ms | 0.7× | 2.6% | PASS |
| file_reads | `covering_index_scan` | 6.61ms | 6.80ms | 1.0× | 0.8% | PASS |
| file_reads | `groupby_scan` | 21.63ms | 22.20ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 8.49ms | 6.81ms | 0.8× | 2.3% | PASS |
| file_reads | `index_join_scan` | 2.46ms | 4.42ms | 1.8× | 5.7% | PASS |
| file_reads | `types_table_scan` | 711.07ms | 538.61ms | 0.8× | 0.4% | PASS |
| file_reads | `table_scan` | 807.93ms | 594.49ms | 0.7× | 0.5% | PASS |
| file_reads | `oltp_read_only` | 114.07ms | 93.45ms | 0.8× | 0.5% | PASS |
| file_writes | `oltp_bulk_insert` | 203.60ms | 251.00ms | 1.2× | 2.7% | PASS |
| file_writes | `oltp_insert` | 26.24ms | 47.04ms | 1.8× | 1.8% | PASS |
| file_writes | `oltp_update_index` | 147.20ms | 168.09ms | 1.1× | 2.9% | PASS |
| file_writes | `oltp_update_non_index` | 123.26ms | 110.80ms | 0.9× | 0.9% | PASS |
| file_writes | `oltp_delete_insert` | 147.24ms | 131.27ms | 0.9× | 2.8% | PASS |
| file_writes | `oltp_write_only` | 106.95ms | 93.24ms | 0.9× | 2.3% | PASS |
| file_writes | `types_delete_insert` | 112.64ms | 71.25ms | 0.6× | 2.1% | PASS |
| file_writes | `oltp_read_write` | 148.78ms | 139.80ms | 0.9× | 3.2% | PASS |
| ac_reads | `oltp_point_select` | 29.23ms | 27.20ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 11.52ms | 11.05ms | 1.0× | 2.3% | PASS |
| ac_reads | `oltp_sum_range` | 11.29ms | 10.56ms | 0.9× | 2.1% | PASS |
| ac_reads | `oltp_order_range` | 2.34ms | 2.36ms | 1.0× | 2.4% | PASS |
| ac_reads | `oltp_distinct_range` | 2.97ms | 3.02ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 3.45ms | 4.79ms | 1.4× | 2.0% | PASS |
| ac_reads | `select_random_points` | 17.31ms | 15.86ms | 0.9× | 1.8% | PASS |
| ac_reads | `select_random_ranges` | 5.17ms | 4.58ms | 0.9× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 5.18ms | 6.93ms | 1.3× | 1.0% | PASS |
| ac_reads | `groupby_scan` | 21.52ms | 22.32ms | 1.0× | 0.6% | PASS |
| ac_reads | `index_join` | 9.16ms | 7.18ms | 0.8× | 4.9% | PASS |
| ac_reads | `index_join_scan` | 2.44ms | 4.69ms | 1.9× | 4.6% | PASS |
| ac_reads | `types_table_scan` | 708.93ms | 537.44ms | 0.8× | 0.5% | PASS |
| ac_reads | `table_scan` | 806.33ms | 594.55ms | 0.7× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 90.39ms | 91.20ms | 1.0× | 1.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 36.00ms | 41.86ms | 1.2× | 2.0% | PASS |
| ac_writes | `oltp_insert_ac` | 37.10ms | 66.24ms | 1.8× | 1.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 38.28ms | 86.56ms | 2.3× | 2.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 34.30ms | 53.51ms | 1.6× | 1.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 36.56ms | 68.70ms | 1.9× | 3.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 36.12ms | 66.65ms | 1.8× | 1.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 35.02ms | 53.39ms | 1.5× | 2.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 38.77ms | 70.65ms | 1.8× | 2.0% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.14ms | 23.75ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 13.37ms | 14.93ms | 1.1× | 2.7% | PASS |
| mem_reads | `oltp_sum_range` | 13.21ms | 13.82ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 2.61ms | 2.77ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.29ms | 3.50ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.06ms | 3.83ms | 1.3× | 2.4% | PASS |
| mem_reads | `select_random_points` | 19.70ms | 20.28ms | 1.0× | 1.8% | PASS |
| mem_reads | `select_random_ranges` | 4.98ms | 5.61ms | 1.1× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 4.77ms | 6.70ms | 1.4× | 0.5% | PASS |
| mem_reads | `groupby_scan` | 25.03ms | 27.03ms | 1.1× | 0.4% | PASS |
| mem_reads | `index_join` | 5.72ms | 7.87ms | 1.4× | 2.2% | PASS |
| mem_reads | `index_join_scan` | 2.85ms | 4.73ms | 1.7× | 3.6% | PASS |
| mem_reads | `types_table_scan` | 770.30ms | 556.42ms | 0.7× | 0.4% | PASS |
| mem_reads | `table_scan` | 873.43ms | 631.78ms | 0.7× | 1.6% | PASS |
| mem_reads | `oltp_read_only` | 96.44ms | 110.34ms | 1.1× | 0.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 150.66ms | 189.56ms | 1.3× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 12.33ms | 20.40ms | 1.7× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 44.07ms | 77.07ms | 1.7× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 31.64ms | 48.95ms | 1.5× | 2.2% | PASS |
| mem_writes | `oltp_delete_insert` | 33.05ms | 57.10ms | 1.7× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 18.12ms | 33.25ms | 1.8× | 1.5% | PASS |
| mem_writes | `types_delete_insert` | 20.78ms | 29.86ms | 1.4× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 64.47ms | 92.70ms | 1.4× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 42.93ms | 29.05ms | 0.7× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 16.00ms | 15.71ms | 1.0× | 1.0% | PASS |
| file_reads | `oltp_sum_range` | 15.47ms | 14.39ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 2.87ms | 2.83ms | 1.0× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 3.55ms | 3.56ms | 1.0× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 5.41ms | 4.68ms | 0.9× | 1.3% | PASS |
| file_reads | `select_random_points` | 23.02ms | 21.93ms | 1.0× | 1.0% | PASS |
| file_reads | `select_random_ranges` | 7.30ms | 6.35ms | 0.9× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 7.06ms | 7.34ms | 1.0× | 0.7% | PASS |
| file_reads | `groupby_scan` | 25.31ms | 27.11ms | 1.1× | 0.3% | PASS |
| file_reads | `index_join` | 7.08ms | 8.53ms | 1.2× | 1.4% | PASS |
| file_reads | `index_join_scan` | 3.17ms | 5.02ms | 1.6× | 1.5% | PASS |
| file_reads | `types_table_scan` | 773.79ms | 558.52ms | 0.7× | 0.5% | PASS |
| file_reads | `table_scan` | 891.08ms | 634.52ms | 0.7× | 1.3% | PASS |
| file_reads | `oltp_read_only` | 132.94ms | 119.03ms | 0.9× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 160.90ms | 199.34ms | 1.2× | 0.6% | PASS |
| file_writes | `oltp_insert` | 15.83ms | 24.17ms | 1.5× | 1.4% | PASS |
| file_writes | `oltp_update_index` | 60.58ms | 91.67ms | 1.5× | 1.2% | PASS |
| file_writes | `oltp_update_non_index` | 45.72ms | 57.09ms | 1.2× | 1.6% | PASS |
| file_writes | `oltp_delete_insert` | 46.82ms | 67.96ms | 1.5× | 2.0% | PASS |
| file_writes | `oltp_write_only` | 29.93ms | 42.95ms | 1.4× | 1.1% | PASS |
| file_writes | `types_delete_insert` | 29.91ms | 37.89ms | 1.3× | 1.2% | PASS |
| file_writes | `oltp_read_write` | 78.08ms | 102.71ms | 1.3× | 1.3% | PASS |
| ac_reads | `oltp_point_select` | 28.79ms | 29.52ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_range_select` | 15.07ms | 15.86ms | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_sum_range` | 14.40ms | 14.52ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_order_range` | 2.82ms | 2.87ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_distinct_range` | 3.50ms | 3.60ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_index_scan` | 4.10ms | 4.99ms | 1.2× | 1.4% | PASS |
| ac_reads | `select_random_points` | 22.05ms | 22.40ms | 1.0× | 0.6% | PASS |
| ac_reads | `select_random_ranges` | 5.94ms | 6.50ms | 1.1× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 5.58ms | 7.46ms | 1.3× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 25.23ms | 27.17ms | 1.1× | 0.3% | PASS |
| ac_reads | `index_join` | 6.36ms | 8.53ms | 1.3× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.08ms | 4.99ms | 1.6× | 1.4% | PASS |
| ac_reads | `types_table_scan` | 771.42ms | 558.67ms | 0.7× | 0.4% | PASS |
| ac_reads | `table_scan` | 890.01ms | 633.74ms | 0.7× | 1.2% | PASS |
| ac_reads | `oltp_read_only` | 113.89ms | 119.36ms | 1.0× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.86ms | 12.89ms | 1.5× | 0.7% | PASS |
| ac_writes | `oltp_insert_ac` | 10.42ms | 21.61ms | 2.1× | 5.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.75ms | 29.08ms | 2.7× | 3.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.03ms | 16.25ms | 1.8× | 1.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.73ms | 22.32ms | 2.3× | 1.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.92ms | 21.91ms | 2.2× | 1.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.70ms | 16.80ms | 1.9× | 1.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.33ms | 27.28ms | 2.0× | 1.1% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 49s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 22.63ms | 38.00ms | 59.6% | 1.5% | PASS |
| `status_dirty_many_tables` | 25.23ms | 42.00ms | 60.1% | 1.0% | PASS |
| `diff_regular_working_one_table` | 21.68ms | 33.00ms | 65.7% | 1.2% | PASS |
| `diff_regular_working_many_tables` | 28.47ms | 50.00ms | 56.9% | 1.2% | PASS |
| `diff_stat_working_many_tables` | 28.23ms | 48.00ms | 58.8% | 1.0% | PASS |
| `diff_schema_working_many_tables` | 28.49ms | 48.00ms | 59.4% | 1.1% | PASS |
| `branch_list_many_branches` | 15.76ms | 25.00ms | 63.0% | 1.3% | PASS |
| `branch_create_delete` | 17.04ms | 27.00ms | 63.1% | 1.4% | PASS |
| `at_literal_deep_history` | 16.69ms | 28.00ms | 59.6% | 1.5% | PASS |
| `diff_literal_deep_history` | 16.98ms | 28.00ms | 60.7% | 1.3% | PASS |
| `history_literal_deep_history` | 17.41ms | 30.00ms | 58.0% | 0.6% | PASS |
| `checkout_branch_clean` | 22.29ms | 43.00ms | 51.8% | 1.2% | PASS |
| `merge_data_no_conflicts` | 18.27ms | 33.00ms | 55.4% | 1.2% | PASS |
| `merge_data_secondary_index` | 619.37ms | 944.00ms | 65.6% | 0.8% | PASS |
| `merge_schema_no_conflicts` | 14.95ms | 24.00ms | 62.3% | 1.5% | PASS |
| `merge_data_conflicts` | 20.69ms | 33.00ms | 62.7% | 0.9% | PASS |
| `merge_data_conflicts_with_resolve` | 21.23ms | 34.00ms | 62.4% | 0.9% | PASS |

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
| copy_fsync | candidate | 48.991 | 48.603–62.421 | 44.950 | 2041.19 | 107968301 |
| push_initial | candidate | 305.223 | 299.438–311.537 | 303.926 | 327.63 | 107956807 |
| clone_initial | candidate | 340.732 | 337.587–342.367 | 327.127 | 293.49 | 108475105 |
| push_noop | candidate | 0.381 | 0.328–0.403 | 0.198 | — | 0 |
| fetch_noop | candidate | 0.088 | 0.080–0.108 | 0.088 | — | 0 |
| push_incremental | candidate | 41.950 | 41.542–44.682 | 40.875 | 23.84 | 7909775 |
| fetch_incremental | candidate | 50.536 | 49.465–52.016 | 48.725 | 19.79 | 7910084 |
| pull_fast_forward | candidate | 51.031 | 50.688–51.882 | 49.053 | 19.60 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.55 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.36 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.70 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.70 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.70 | 10.743 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.70 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.70 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 5659.292 | 5637.599–5661.778 | 312.255 | 176.70 | 1087718066 |
| push_initial | candidate | 8929.242 | 8928.014–8995.134 | 3829.427 | 111.99 | 1079566310 |
| clone_initial | candidate | 9306.169 | 9248.825–9519.740 | 3939.468 | 107.46 | 1102407396 |
| push_noop | candidate | 0.689 | 0.673–1.006 | 0.287 | — | 0 |
| fetch_noop | candidate | 0.152 | 0.148–0.172 | 0.156 | — | 0 |
| push_incremental | candidate | 336.254 | 299.654–354.935 | 207.816 | 2.97 | 15806003 |
| fetch_incremental | candidate | 387.888 | 293.307–397.917 | 214.730 | 2.58 | 15806513 |
| pull_fast_forward | candidate | 430.526 | 395.412–521.320 | 209.229 | 2.32 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.65 | 2092.531 | 1087.622 | 263657 | 20541 |
| clone_initial | candidate | 131.64 | 2179.329 | 1133.868 | 284323 | 32259 |
| push_noop | candidate | 44.36 | 0.074 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 44.36 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.38 | 47.935 | 15.928 | 10407 | 313 |
| fetch_incremental | candidate | 50.45 | 63.511 | 15.928 | 14205 | 313 |
| pull_fast_forward | candidate | 50.44 | 63.514 | 16.978 | 14221 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
