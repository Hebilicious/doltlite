# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-31 19:20 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/53008166141)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.10× | 1.6% | **PASS** |
| Writes | 1.66× | 1.8% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.83× | 1.6% | **PASS** |
| Writes | 1.14× | 2.0% | **PASS** |
| Autocommit writes | 2.13× | 4.2% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.13× | 1.9% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.07× | 1.7% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.01× | 1.6% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.19× | 0.9% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.57× | 1.9% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.75× | 1.8% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.60× | 2.1% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.71× | 0.8% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.77× | 2.0% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.81× | 1.6% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.75× | 1.6% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 1.00× | 1.3% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 0.92× | 1.8% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.16× | 3.3% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.04× | 10.8% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.43× | 1.4% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.03× | 2.0% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.00× | 1.6% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 0.96× | 1.0% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.14× | 1.2% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.18× | 3.6% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 1.98× | 3.9% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.32× | 39.7% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.04× | 3.9% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 17.15ms | 19.16ms | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_range_select` | 6.80ms | 7.55ms | 1.1× | 2.8% | PASS |
| mem_reads | `oltp_sum_range` | 6.18ms | 7.04ms | 1.1× | 2.1% | PASS |
| mem_reads | `oltp_order_range` | 1.71ms | 1.87ms | 1.1× | 1.8% | PASS |
| mem_reads | `oltp_distinct_range` | 2.21ms | 2.41ms | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_index_scan` | 2.52ms | 3.28ms | 1.3× | 3.2% | PASS |
| mem_reads | `select_random_points` | 9.09ms | 8.47ms | 0.9× | 3.6% | PASS |
| mem_reads | `select_random_ranges` | 2.89ms | 2.96ms | 1.0× | 2.3% | PASS |
| mem_reads | `covering_index_scan` | 4.12ms | 5.57ms | 1.4× | 1.9% | PASS |
| mem_reads | `groupby_scan` | 17.70ms | 18.28ms | 1.0× | 1.4% | PASS |
| mem_reads | `index_join` | 3.65ms | 5.50ms | 1.5× | 5.5% | PASS |
| mem_reads | `index_join_scan` | 2.39ms | 4.18ms | 1.8× | 9.0% | PASS |
| mem_reads | `types_table_scan` | 683.60ms | 423.20ms | 0.6× | 1.0% | PASS |
| mem_reads | `table_scan` | 779.46ms | 500.37ms | 0.6× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 58.19ms | 65.39ms | 1.1× | 1.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 111.70ms | 164.45ms | 1.5× | 1.4% | PASS |
| mem_writes | `oltp_insert` | 9.48ms | 15.72ms | 1.7× | 1.4% | PASS |
| mem_writes | `oltp_update_index` | 32.17ms | 56.70ms | 1.8× | 2.2% | PASS |
| mem_writes | `oltp_update_non_index` | 22.26ms | 34.13ms | 1.5× | 2.4% | PASS |
| mem_writes | `oltp_delete_insert` | 27.40ms | 43.32ms | 1.6× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 13.60ms | 26.20ms | 1.9× | 2.1% | PASS |
| mem_writes | `types_delete_insert` | 16.11ms | 18.04ms | 1.1× | 1.8% | PASS |
| mem_writes | `oltp_read_write` | 36.85ms | 56.09ms | 1.5× | 2.1% | PASS |
| file_reads | `oltp_point_select` | 68.78ms | 31.53ms | 0.5× | 1.4% | PASS |
| file_reads | `oltp_range_select` | 12.03ms | 8.61ms | 0.7× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 11.65ms | 8.38ms | 0.7× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 2.33ms | 2.08ms | 0.9× | 1.9% | PASS |
| file_reads | `oltp_distinct_range` | 2.79ms | 2.57ms | 0.9× | 2.3% | PASS |
| file_reads | `oltp_index_scan` | 8.29ms | 4.94ms | 0.6× | 3.0% | PASS |
| file_reads | `select_random_points` | 14.70ms | 9.96ms | 0.7× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 8.37ms | 4.43ms | 0.5× | 1.6% | PASS |
| file_reads | `covering_index_scan` | 10.31ms | 7.37ms | 0.7× | 3.0% | PASS |
| file_reads | `groupby_scan` | 18.40ms | 18.60ms | 1.0× | 2.0% | PASS |
| file_reads | `index_join` | 6.96ms | 6.79ms | 1.0× | 4.1% | PASS |
| file_reads | `index_join_scan` | 2.95ms | 4.28ms | 1.4× | 3.3% | PASS |
| file_reads | `types_table_scan` | 684.08ms | 425.75ms | 0.6× | 2.0% | PASS |
| file_reads | `table_scan` | 782.84ms | 498.61ms | 0.6× | 2.1% | PASS |
| file_reads | `oltp_read_only` | 135.75ms | 84.44ms | 0.6× | 2.1% | PASS |
| file_writes | `oltp_bulk_insert` | 159.18ms | 214.21ms | 1.3× | 1.4% | PASS |
| file_writes | `oltp_insert` | 24.88ms | 29.92ms | 1.2× | 1.6% | PASS |
| file_writes | `oltp_update_index` | 137.15ms | 120.89ms | 0.9× | 1.8% | PASS |
| file_writes | `oltp_update_non_index` | 114.60ms | 82.62ms | 0.7× | 2.0% | PASS |
| file_writes | `oltp_delete_insert` | 119.11ms | 99.20ms | 0.8× | 2.1% | PASS |
| file_writes | `oltp_write_only` | 90.62ms | 74.18ms | 0.8× | 1.5% | PASS |
| file_writes | `types_delete_insert` | 77.41ms | 52.36ms | 0.7× | 1.9% | PASS |
| file_writes | `oltp_read_write` | 123.36ms | 111.39ms | 0.9× | 3.3% | PASS |
| ac_reads | `oltp_point_select` | 35.53ms | 34.03ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 9.32ms | 9.47ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_sum_range` | 8.63ms | 8.88ms | 1.0× | 2.3% | PASS |
| ac_reads | `oltp_order_range` | 2.02ms | 2.10ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_distinct_range` | 2.53ms | 2.63ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_index_scan` | 4.97ms | 5.45ms | 1.1× | 2.0% | PASS |
| ac_reads | `select_random_points` | 12.24ms | 10.63ms | 0.9× | 3.4% | PASS |
| ac_reads | `select_random_ranges` | 5.08ms | 4.71ms | 0.9× | 2.0% | PASS |
| ac_reads | `covering_index_scan` | 6.90ms | 8.11ms | 1.2× | 1.9% | PASS |
| ac_reads | `groupby_scan` | 18.97ms | 19.44ms | 1.0× | 1.5% | PASS |
| ac_reads | `index_join` | 5.41ms | 7.15ms | 1.3× | 3.1% | PASS |
| ac_reads | `index_join_scan` | 2.83ms | 4.67ms | 1.6× | 3.5% | PASS |
| ac_reads | `types_table_scan` | 724.05ms | 444.93ms | 0.6× | 2.0% | PASS |
| ac_reads | `table_scan` | 796.92ms | 501.76ms | 0.6× | 1.9% | PASS |
| ac_reads | `oltp_read_only` | 88.50ms | 86.70ms | 1.0× | 2.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.53ms | 31.16ms | 1.5× | 3.0% | PASS |
| ac_writes | `oltp_insert_ac` | 22.92ms | 47.22ms | 2.1× | 4.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.64ms | 66.42ms | 2.8× | 3.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.25ms | 43.47ms | 2.0× | 5.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.91ms | 51.83ms | 2.4× | 3.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.18ms | 51.87ms | 2.3× | 3.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.75ms | 43.01ms | 2.1× | 3.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.19ms | 57.52ms | 2.2× | 5.5% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 36.51ms | 38.13ms | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 17.09ms | 15.23ms | 0.9× | 2.1% | PASS |
| mem_reads | `oltp_sum_range` | 15.38ms | 14.87ms | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_order_range` | 3.26ms | 3.30ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 4.37ms | 4.40ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_index_scan` | 4.00ms | 6.22ms | 1.6× | 1.2% | PASS |
| mem_reads | `select_random_points` | 22.61ms | 21.58ms | 1.0× | 2.5% | PASS |
| mem_reads | `select_random_ranges` | 6.81ms | 6.60ms | 1.0× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 7.71ms | 11.11ms | 1.4× | 1.7% | PASS |
| mem_reads | `groupby_scan` | 34.68ms | 34.15ms | 1.0× | 1.1% | PASS |
| mem_reads | `index_join` | 10.52ms | 9.84ms | 0.9× | 2.1% | PASS |
| mem_reads | `index_join_scan` | 3.80ms | 6.23ms | 1.6× | 1.7% | PASS |
| mem_reads | `types_table_scan` | 1.13s | 898.74ms | 0.8× | 1.9% | PASS |
| mem_reads | `table_scan` | 1.25s | 993.49ms | 0.8× | 1.7% | PASS |
| mem_reads | `oltp_read_only` | 140.17ms | 141.91ms | 1.0× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 244.46ms | 343.26ms | 1.4× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 18.05ms | 38.67ms | 2.1× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 67.12ms | 139.51ms | 2.1× | 2.0% | PASS |
| mem_writes | `oltp_update_non_index` | 50.20ms | 85.56ms | 1.7× | 1.9% | PASS |
| mem_writes | `oltp_delete_insert` | 54.89ms | 102.82ms | 1.9× | 1.9% | PASS |
| mem_writes | `oltp_write_only` | 28.35ms | 59.97ms | 2.1× | 1.6% | PASS |
| mem_writes | `types_delete_insert` | 40.18ms | 52.21ms | 1.3× | 1.8% | PASS |
| mem_writes | `oltp_read_write` | 100.33ms | 141.15ms | 1.4× | 1.9% | PASS |
| file_reads | `oltp_point_select` | 108.20ms | 56.40ms | 0.5× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 25.40ms | 17.38ms | 0.7× | 2.7% | PASS |
| file_reads | `oltp_sum_range` | 23.21ms | 17.11ms | 0.7× | 1.7% | PASS |
| file_reads | `oltp_order_range` | 4.22ms | 3.60ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 5.34ms | 4.73ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_index_scan` | 11.36ms | 8.39ms | 0.7× | 1.3% | PASS |
| file_reads | `select_random_points` | 31.29ms | 24.42ms | 0.8× | 2.4% | PASS |
| file_reads | `select_random_ranges` | 14.44ms | 8.72ms | 0.6× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 15.37ms | 13.31ms | 0.9× | 1.3% | PASS |
| file_reads | `groupby_scan` | 35.87ms | 34.70ms | 1.0× | 1.2% | PASS |
| file_reads | `index_join` | 15.19ms | 11.54ms | 0.8× | 2.8% | PASS |
| file_reads | `index_join_scan` | 4.88ms | 6.81ms | 1.4× | 2.4% | PASS |
| file_reads | `types_table_scan` | 1.11s | 896.28ms | 0.8× | 2.1% | PASS |
| file_reads | `table_scan` | 1.27s | 991.96ms | 0.8× | 2.0% | PASS |
| file_reads | `oltp_read_only` | 248.27ms | 170.23ms | 0.7× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 269.35ms | 360.52ms | 1.3× | 0.9% | PASS |
| file_writes | `oltp_insert` | 25.75ms | 44.47ms | 1.7× | 2.0% | PASS |
| file_writes | `oltp_update_index` | 135.78ms | 160.40ms | 1.2× | 4.5% | PASS |
| file_writes | `oltp_update_non_index` | 112.83ms | 102.16ms | 0.9× | 12.1% | PASS |
| file_writes | `oltp_delete_insert` | 97.39ms | 120.33ms | 1.2× | 1.1% | PASS |
| file_writes | `oltp_write_only` | 80.36ms | 75.26ms | 0.9× | 8.3% | PASS |
| file_writes | `types_delete_insert` | 74.50ms | 64.68ms | 0.9× | 2.1% | PASS |
| file_writes | `oltp_read_write` | 145.59ms | 155.94ms | 1.1× | 5.9% | PASS |
| ac_reads | `oltp_point_select` | 60.06ms | 56.12ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 20.30ms | 17.34ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 18.43ms | 17.02ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_order_range` | 3.72ms | 3.59ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 4.81ms | 4.74ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 6.67ms | 8.39ms | 1.3× | 1.9% | PASS |
| ac_reads | `select_random_points` | 26.62ms | 24.49ms | 0.9× | 2.0% | PASS |
| ac_reads | `select_random_ranges` | 9.51ms | 8.67ms | 0.9× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 10.56ms | 13.32ms | 1.3× | 1.6% | PASS |
| ac_reads | `groupby_scan` | 34.96ms | 34.61ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 12.74ms | 11.63ms | 0.9× | 1.8% | PASS |
| ac_reads | `index_join_scan` | 4.31ms | 6.83ms | 1.6× | 1.9% | PASS |
| ac_reads | `types_table_scan` | 1.10s | 891.19ms | 0.8× | 1.9% | PASS |
| ac_reads | `table_scan` | 1.28s | 996.21ms | 0.8× | 2.0% | PASS |
| ac_reads | `oltp_read_only` | 179.60ms | 171.08ms | 1.0× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.82ms | 33.33ms | 1.5× | 4.8% | PASS |
| ac_writes | `oltp_insert_ac` | 25.02ms | 44.78ms | 1.8× | 3.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.76ms | 66.71ms | 2.6× | 3.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.73ms | 40.92ms | 1.9× | 3.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.03ms | 55.82ms | 2.2× | 4.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.96ms | 53.45ms | 2.1× | 4.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.68ms | 41.71ms | 1.8× | 3.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.16ms | 61.23ms | 2.0× | 3.0% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.36ms | 28.69ms | 1.0× | 4.1% | PASS |
| mem_reads | `oltp_range_select` | 15.71ms | 12.49ms | 0.8× | 2.0% | PASS |
| mem_reads | `oltp_sum_range` | 13.96ms | 11.92ms | 0.9× | 1.6% | PASS |
| mem_reads | `oltp_order_range` | 2.91ms | 2.80ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.73ms | 3.61ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_index_scan` | 3.36ms | 5.16ms | 1.5× | 1.3% | PASS |
| mem_reads | `select_random_points` | 20.52ms | 16.82ms | 0.8× | 4.3% | PASS |
| mem_reads | `select_random_ranges` | 5.77ms | 5.02ms | 0.9× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 6.07ms | 8.40ms | 1.4× | 1.1% | PASS |
| mem_reads | `groupby_scan` | 29.67ms | 29.27ms | 1.0× | 0.8% | PASS |
| mem_reads | `index_join` | 9.51ms | 8.07ms | 0.8× | 3.0% | PASS |
| mem_reads | `index_join_scan` | 3.27ms | 5.32ms | 1.6× | 3.3% | PASS |
| mem_reads | `types_table_scan` | 868.77ms | 732.48ms | 0.8× | 1.1% | PASS |
| mem_reads | `table_scan` | 980.70ms | 803.40ms | 0.8× | 2.7% | PASS |
| mem_reads | `oltp_read_only` | 126.88ms | 114.97ms | 0.9× | 2.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 188.46ms | 257.37ms | 1.4× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 14.65ms | 29.30ms | 2.0× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 53.22ms | 101.16ms | 1.9× | 2.2% | PASS |
| mem_writes | `oltp_update_non_index` | 44.60ms | 66.11ms | 1.5× | 2.6% | PASS |
| mem_writes | `oltp_delete_insert` | 47.13ms | 80.22ms | 1.7× | 2.5% | PASS |
| mem_writes | `oltp_write_only` | 23.34ms | 44.31ms | 1.9× | 2.1% | PASS |
| mem_writes | `types_delete_insert` | 31.60ms | 36.44ms | 1.2× | 1.9% | PASS |
| mem_writes | `oltp_read_write` | 77.17ms | 100.68ms | 1.3× | 2.5% | PASS |
| file_reads | `oltp_point_select` | 98.08ms | 45.04ms | 0.5× | 1.3% | PASS |
| file_reads | `oltp_range_select` | 22.01ms | 14.00ms | 0.6× | 2.2% | PASS |
| file_reads | `oltp_sum_range` | 20.97ms | 13.79ms | 0.7× | 3.0% | PASS |
| file_reads | `oltp_order_range` | 3.66ms | 3.01ms | 0.8× | 0.8% | PASS |
| file_reads | `oltp_distinct_range` | 4.48ms | 3.83ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 10.49ms | 6.97ms | 0.7× | 1.8% | PASS |
| file_reads | `select_random_points` | 25.63ms | 18.07ms | 0.7× | 3.7% | PASS |
| file_reads | `select_random_ranges` | 12.83ms | 6.81ms | 0.5× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 13.43ms | 10.13ms | 0.8× | 1.6% | PASS |
| file_reads | `groupby_scan` | 30.04ms | 29.31ms | 1.0× | 1.5% | PASS |
| file_reads | `index_join` | 13.70ms | 9.66ms | 0.7× | 3.1% | PASS |
| file_reads | `index_join_scan` | 4.10ms | 5.53ms | 1.3× | 1.8% | PASS |
| file_reads | `types_table_scan` | 933.02ms | 760.38ms | 0.8× | 2.6% | PASS |
| file_reads | `table_scan` | 1.09s | 844.48ms | 0.8× | 1.5% | PASS |
| file_reads | `oltp_read_only` | 224.14ms | 135.93ms | 0.6× | 1.6% | PASS |
| file_writes | `oltp_bulk_insert` | 274.62ms | 344.42ms | 1.3× | 10.6% | PASS |
| file_writes | `oltp_insert` | 30.12ms | 54.10ms | 1.8× | 6.6% | PASS |
| file_writes | `oltp_update_index` | 175.93ms | 190.78ms | 1.1× | 10.2% | PASS |
| file_writes | `oltp_update_non_index` | 161.30ms | 132.30ms | 0.8× | 21.1% | PASS |
| file_writes | `oltp_delete_insert` | 180.79ms | 151.60ms | 0.8× | 11.0% | PASS |
| file_writes | `oltp_write_only` | 129.20ms | 117.13ms | 0.9× | 17.0% | PASS |
| file_writes | `types_delete_insert` | 128.63ms | 81.70ms | 0.6× | 12.2% | PASS |
| file_writes | `oltp_read_write` | 183.85ms | 164.57ms | 0.9× | 6.0% | PASS |
| ac_reads | `oltp_point_select` | 50.97ms | 45.06ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_range_select` | 16.48ms | 13.81ms | 0.8× | 0.9% | PASS |
| ac_reads | `oltp_sum_range` | 15.30ms | 13.32ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_order_range` | 3.19ms | 2.99ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 4.00ms | 3.81ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_index_scan` | 5.90ms | 6.89ms | 1.2× | 1.0% | PASS |
| ac_reads | `select_random_points` | 20.27ms | 17.75ms | 0.9× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 8.00ms | 6.75ms | 0.8× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 8.74ms | 10.09ms | 1.2× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 29.01ms | 29.19ms | 1.0× | 1.0% | PASS |
| ac_reads | `index_join` | 10.64ms | 9.30ms | 0.9× | 1.5% | PASS |
| ac_reads | `index_join_scan` | 3.73ms | 5.51ms | 1.5× | 2.0% | PASS |
| ac_reads | `types_table_scan` | 860.34ms | 724.91ms | 0.8× | 0.6% | PASS |
| ac_reads | `table_scan` | 958.48ms | 792.59ms | 0.8× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 141.62ms | 129.89ms | 0.9× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 29.44ms | 38.76ms | 1.3× | 44.0% | PASS |
| ac_writes | `oltp_insert_ac` | 29.22ms | 69.36ms | 2.4× | 19.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 30.66ms | 99.23ms | 3.2× | 39.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 27.25ms | 56.22ms | 2.1× | 46.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.86ms | 67.33ms | 2.5× | 35.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 30.93ms | 78.67ms | 2.5× | 34.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 27.85ms | 66.70ms | 2.4× | 49.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 40.84ms | 92.48ms | 2.3× | 40.0% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 31.49ms | 36.67ms | 1.2× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 17.75ms | 19.86ms | 1.1× | 0.6% | PASS |
| mem_reads | `oltp_sum_range` | 16.47ms | 18.16ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 3.23ms | 3.51ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 4.09ms | 4.47ms | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_index_scan` | 4.18ms | 5.94ms | 1.4× | 1.1% | PASS |
| mem_reads | `select_random_points` | 26.55ms | 29.18ms | 1.1× | 0.6% | PASS |
| mem_reads | `select_random_ranges` | 6.77ms | 8.00ms | 1.2× | 0.9% | PASS |
| mem_reads | `covering_index_scan` | 6.62ms | 9.64ms | 1.5× | 1.0% | PASS |
| mem_reads | `groupby_scan` | 33.31ms | 34.48ms | 1.0× | 0.5% | PASS |
| mem_reads | `index_join` | 7.06ms | 10.89ms | 1.5× | 1.5% | PASS |
| mem_reads | `index_join_scan` | 3.38ms | 5.96ms | 1.8× | 1.8% | PASS |
| mem_reads | `types_table_scan` | 1.01s | 853.80ms | 0.8× | 0.5% | PASS |
| mem_reads | `table_scan` | 1.21s | 972.98ms | 0.8× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 139.90ms | 155.07ms | 1.1× | 0.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 219.12ms | 289.49ms | 1.3× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 17.06ms | 31.26ms | 1.8× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 62.36ms | 121.08ms | 1.9× | 0.7% | PASS |
| mem_writes | `oltp_update_non_index` | 46.57ms | 75.25ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_delete_insert` | 45.38ms | 86.72ms | 1.9× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 24.64ms | 50.46ms | 2.0× | 1.2% | PASS |
| mem_writes | `types_delete_insert` | 28.93ms | 44.56ms | 1.5× | 1.0% | PASS |
| mem_writes | `oltp_read_write` | 94.69ms | 138.48ms | 1.5× | 0.7% | PASS |
| file_reads | `oltp_point_select` | 61.38ms | 44.80ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 21.13ms | 21.01ms | 1.0× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 20.05ms | 19.45ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 3.67ms | 3.73ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 4.54ms | 4.68ms | 1.0× | 1.7% | PASS |
| file_reads | `oltp_index_scan` | 7.51ms | 6.82ms | 0.9× | 1.4% | PASS |
| file_reads | `select_random_points` | 30.25ms | 30.32ms | 1.0× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 10.19ms | 9.14ms | 0.9× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 10.10ms | 10.67ms | 1.1× | 1.5% | PASS |
| file_reads | `groupby_scan` | 33.88ms | 34.65ms | 1.0× | 0.5% | PASS |
| file_reads | `index_join` | 9.26ms | 11.61ms | 1.3× | 1.6% | PASS |
| file_reads | `index_join_scan` | 3.92ms | 6.19ms | 1.6× | 1.9% | PASS |
| file_reads | `types_table_scan` | 1.01s | 852.77ms | 0.8× | 0.9% | PASS |
| file_reads | `table_scan` | 1.21s | 973.90ms | 0.8× | 0.7% | PASS |
| file_reads | `oltp_read_only` | 183.10ms | 166.68ms | 0.9× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 232.96ms | 299.91ms | 1.3× | 0.4% | PASS |
| file_writes | `oltp_insert` | 22.00ms | 34.65ms | 1.6× | 1.3% | PASS |
| file_writes | `oltp_update_index` | 80.50ms | 127.85ms | 1.6× | 1.1% | PASS |
| file_writes | `oltp_update_non_index` | 62.45ms | 80.08ms | 1.3× | 1.0% | PASS |
| file_writes | `oltp_delete_insert` | 61.43ms | 93.34ms | 1.5× | 1.4% | PASS |
| file_writes | `oltp_write_only` | 38.91ms | 58.64ms | 1.5× | 2.1% | PASS |
| file_writes | `types_delete_insert` | 39.57ms | 51.84ms | 1.3× | 1.4% | PASS |
| file_writes | `oltp_read_write` | 109.36ms | 146.67ms | 1.3× | 1.4% | PASS |
| ac_reads | `oltp_point_select` | 40.93ms | 44.26ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 18.79ms | 20.85ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_sum_range` | 17.74ms | 19.38ms | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_order_range` | 3.43ms | 3.72ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 4.31ms | 4.67ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 5.53ms | 6.81ms | 1.2× | 1.2% | PASS |
| ac_reads | `select_random_points` | 27.83ms | 30.57ms | 1.1× | 1.4% | PASS |
| ac_reads | `select_random_ranges` | 7.96ms | 9.13ms | 1.1× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 7.94ms | 10.60ms | 1.3× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 33.52ms | 34.71ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 8.08ms | 11.56ms | 1.4× | 1.5% | PASS |
| ac_reads | `index_join_scan` | 3.73ms | 6.26ms | 1.7× | 2.7% | PASS |
| ac_reads | `types_table_scan` | 1.02s | 855.83ms | 0.8× | 0.7% | PASS |
| ac_reads | `table_scan` | 1.21s | 973.78ms | 0.8× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 154.24ms | 167.82ms | 1.1× | 0.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 16.53ms | 24.10ms | 1.5× | 3.0% | PASS |
| ac_writes | `oltp_insert_ac` | 18.45ms | 38.22ms | 2.1× | 3.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.08ms | 51.77ms | 2.5× | 5.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.48ms | 32.33ms | 1.8× | 4.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 17.96ms | 42.02ms | 2.3× | 4.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 18.29ms | 39.84ms | 2.2× | 3.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 15.82ms | 30.87ms | 2.0× | 4.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 23.00ms | 48.55ms | 2.1× | 3.4% | PASS |

</details>

</details>

## Version-control latency

Wall time: 5m 48s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 23.48ms | 38.00ms | 61.8% | 2.4% | PASS |
| `status_dirty_many_tables` | 24.99ms | 42.00ms | 59.5% | 2.3% | PASS |
| `diff_regular_working_one_table` | 22.71ms | 33.00ms | 68.8% | 2.7% | PASS |
| `diff_regular_working_many_tables` | 28.82ms | 50.00ms | 57.6% | 2.2% | PASS |
| `diff_stat_working_many_tables` | 29.30ms | 48.00ms | 61.0% | 2.3% | PASS |
| `diff_schema_working_many_tables` | 30.01ms | 48.00ms | 62.5% | 1.6% | PASS |
| `branch_list_many_branches` | 17.96ms | 25.00ms | 71.8% | 2.6% | PASS |
| `branch_create_delete` | 20.56ms | 27.00ms | 76.2% | 3.6% | PASS |
| `at_literal_deep_history` | 19.89ms | 28.00ms | 71.0% | 2.5% | PASS |
| `diff_literal_deep_history` | 19.84ms | 28.00ms | 70.8% | 2.3% | PASS |
| `history_literal_deep_history` | 20.81ms | 30.00ms | 69.4% | 2.3% | PASS |
| `checkout_branch_clean` | 24.68ms | 43.00ms | 57.4% | 1.5% | PASS |
| `merge_data_no_conflicts` | 22.20ms | 33.00ms | 67.3% | 1.7% | PASS |
| `merge_data_secondary_index` | 695.18ms | 944.00ms | 73.6% | 2.4% | PASS |
| `merge_schema_no_conflicts` | 16.91ms | 24.00ms | 70.4% | 1.9% | PASS |
| `merge_data_conflicts` | 22.96ms | 33.00ms | 69.6% | 2.0% | PASS |
| `merge_data_conflicts_with_resolve` | 23.63ms | 34.00ms | 69.5% | 2.1% | PASS |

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
| copy_fsync | candidate | 452.202 | 396.207–513.910 | 32.828 | 221.14 | 107968301 |
| push_initial | candidate | 702.408 | 700.074–769.543 | 347.338 | 142.37 | 107956807 |
| clone_initial | candidate | 708.669 | 700.099–723.688 | 347.937 | 141.11 | 108475105 |
| push_noop | candidate | 0.539 | 0.514–0.578 | 0.284 | — | 0 |
| fetch_noop | candidate | 0.125 | 0.117–0.132 | 0.127 | — | 0 |
| push_incremental | candidate | 66.043 | 59.646–71.774 | 43.741 | 15.14 | 7909775 |
| fetch_incremental | candidate | 72.765 | 65.759–75.428 | 53.122 | 13.74 | 7910084 |
| pull_fast_forward | candidate | 72.113 | 66.505–76.385 | 54.450 | 13.87 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.55 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.39 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.62 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.62 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.62 | 10.738 | 7.910 | 1374 | 125 |
| fetch_incremental | candidate | 41.62 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.62 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 5390.263 | 5376.040–5391.549 | 312.158 | 185.52 | 1087718066 |
| push_initial | candidate | 7545.689 | 7483.585–7889.064 | 3761.275 | 132.53 | 1079566310 |
| clone_initial | candidate | 8607.348 | 8202.928–9509.345 | 3914.781 | 116.18 | 1102407396 |
| push_noop | candidate | 0.679 | 0.635–0.718 | 0.295 | — | 0 |
| fetch_noop | candidate | 0.134 | 0.127–0.148 | 0.136 | — | 0 |
| push_incremental | candidate | 314.712 | 280.279–344.791 | 202.415 | 3.18 | 15806003 |
| fetch_incremental | candidate | 306.174 | 280.718–483.796 | 209.744 | 3.27 | 15806513 |
| pull_fast_forward | candidate | 291.757 | 287.792–343.937 | 208.592 | 3.43 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.76 | 2091.469 | 1087.622 | 263398 | 20541 |
| clone_initial | candidate | 131.78 | 2178.267 | 1133.868 | 284064 | 32259 |
| push_noop | candidate | 44.38 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.38 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.28 | 46.489 | 15.928 | 10054 | 313 |
| fetch_incremental | candidate | 50.57 | 62.117 | 15.928 | 13865 | 313 |
| pull_fast_forward | candidate | 50.56 | 62.120 | 16.978 | 13881 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
