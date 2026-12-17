# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-17 17:46 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/50094979506)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.08× | 1.7% | **PASS** |
| Writes | 1.64× | 1.6% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.83× | 1.6% | **PASS** |
| Writes | 1.23× | 1.9% | **FAIL** |
| Autocommit writes | 2.02× | 4.9% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.12× | 1.2% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.01× | 1.9% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.07× | 1.8% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.13× | 1.8% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.57× | 1.3% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.64× | 2.2% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.72× | 2.0% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.61× | 1.2% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.91× | 1.0% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.76× | 2.5% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.81× | 1.6% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.83× | 1.1% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.31× | 1.6% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.07× | 5.3% | **FAIL** |
| File-backed | Writes | blobpk | 8 | 55 | 1.29× | 2.1% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.26× | 1.3% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.07× | 1.3% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 0.94× | 3.2% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.00× | 1.9% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.04× | 1.2% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.07× | 1.7% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 1.69× | 5.1% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 1.99× | 6.5% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.34× | 4.6% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.58ms | 17.48ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 7.74ms | 8.40ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_sum_range` | 7.00ms | 7.92ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 1.96ms | 2.08ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 2.60ms | 2.80ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 2.67ms | 3.33ms | 1.2× | 2.0% | PASS |
| mem_reads | `select_random_points` | 9.85ms | 8.79ms | 0.9× | 2.6% | PASS |
| mem_reads | `select_random_ranges` | 3.02ms | 3.11ms | 1.0× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 4.76ms | 6.56ms | 1.4× | 0.5% | PASS |
| mem_reads | `groupby_scan` | 21.51ms | 22.35ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 4.15ms | 5.90ms | 1.4× | 1.7% | PASS |
| mem_reads | `index_join_scan` | 2.15ms | 3.84ms | 1.8× | 3.9% | PASS |
| mem_reads | `types_table_scan` | 753.40ms | 499.41ms | 0.7× | 0.2% | PASS |
| mem_reads | `table_scan` | 850.75ms | 576.98ms | 0.7× | 0.5% | PASS |
| mem_reads | `oltp_read_only` | 70.14ms | 78.52ms | 1.1× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 108.13ms | 157.18ms | 1.5× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 9.62ms | 15.74ms | 1.6× | 0.5% | PASS |
| mem_writes | `oltp_update_index` | 32.86ms | 58.10ms | 1.8× | 1.5% | PASS |
| mem_writes | `oltp_update_non_index` | 21.45ms | 33.66ms | 1.6× | 1.7% | PASS |
| mem_writes | `oltp_delete_insert` | 29.94ms | 45.43ms | 1.5× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 14.31ms | 26.72ms | 1.9× | 1.6% | PASS |
| mem_writes | `types_delete_insert` | 16.05ms | 19.50ms | 1.2× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 42.93ms | 63.30ms | 1.5× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 37.21ms | 22.56ms | 0.6× | 0.4% | PASS |
| file_reads | `oltp_range_select` | 10.06ms | 9.11ms | 0.9× | 0.7% | PASS |
| file_reads | `oltp_sum_range` | 9.40ms | 8.77ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 2.24ms | 2.20ms | 1.0× | 2.9% | PASS |
| file_reads | `oltp_distinct_range` | 2.90ms | 2.91ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_index_scan` | 4.96ms | 4.01ms | 0.8× | 1.5% | PASS |
| file_reads | `select_random_points` | 12.39ms | 9.68ms | 0.8× | 2.1% | PASS |
| file_reads | `select_random_ranges` | 5.19ms | 3.58ms | 0.7× | 2.1% | PASS |
| file_reads | `covering_index_scan` | 7.02ms | 7.07ms | 1.0× | 0.4% | PASS |
| file_reads | `groupby_scan` | 22.02ms | 22.39ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 5.39ms | 6.19ms | 1.1× | 1.6% | PASS |
| file_reads | `index_join_scan` | 2.57ms | 4.23ms | 1.6× | 3.7% | PASS |
| file_reads | `types_table_scan` | 755.28ms | 500.63ms | 0.7× | 0.3% | PASS |
| file_reads | `table_scan` | 851.33ms | 575.38ms | 0.7× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 99.46ms | 84.58ms | 0.9× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 116.49ms | 166.36ms | 1.4× | 1.0% | PASS |
| file_writes | `oltp_insert` | 12.85ms | 18.11ms | 1.4× | 1.4% | PASS |
| file_writes | `oltp_update_index` | 46.76ms | 68.71ms | 1.5× | 1.8% | PASS |
| file_writes | `oltp_update_non_index` | 33.14ms | 39.17ms | 1.2× | 2.1% | PASS |
| file_writes | `oltp_delete_insert` | 40.39ms | 52.13ms | 1.3× | 1.6% | PASS |
| file_writes | `oltp_write_only` | 25.23ms | 34.67ms | 1.4× | 1.7% | PASS |
| file_writes | `types_delete_insert` | 23.63ms | 24.66ms | 1.0× | 2.0% | PASS |
| file_writes | `oltp_read_write` | 53.73ms | 71.05ms | 1.3× | 1.3% | PASS |
| ac_reads | `oltp_point_select` | 22.43ms | 22.45ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 8.43ms | 8.98ms | 1.1× | 1.9% | PASS |
| ac_reads | `oltp_sum_range` | 7.90ms | 8.72ms | 1.1× | 1.5% | PASS |
| ac_reads | `oltp_order_range` | 2.12ms | 2.18ms | 1.0× | 2.1% | PASS |
| ac_reads | `oltp_distinct_range` | 2.82ms | 2.92ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 3.70ms | 4.29ms | 1.2× | 1.7% | PASS |
| ac_reads | `select_random_points` | 11.51ms | 10.00ms | 0.9× | 1.4% | PASS |
| ac_reads | `select_random_ranges` | 3.91ms | 3.78ms | 1.0× | 1.3% | PASS |
| ac_reads | `covering_index_scan` | 5.59ms | 7.21ms | 1.3× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 21.86ms | 22.62ms | 1.0× | 0.6% | PASS |
| ac_reads | `index_join` | 4.75ms | 6.37ms | 1.3× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 2.39ms | 4.13ms | 1.7× | 3.2% | PASS |
| ac_reads | `types_table_scan` | 753.75ms | 500.00ms | 0.7× | 0.2% | PASS |
| ac_reads | `table_scan` | 852.29ms | 575.95ms | 0.7× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 80.58ms | 86.27ms | 1.1× | 0.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.49ms | 12.85ms | 1.5× | 0.8% | PASS |
| ac_writes | `oltp_insert_ac` | 9.50ms | 19.00ms | 2.0× | 1.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.23ms | 27.50ms | 2.7× | 2.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.65ms | 15.99ms | 1.8× | 1.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.43ms | 21.72ms | 2.3× | 1.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.44ms | 21.04ms | 2.2× | 1.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.40ms | 16.36ms | 1.9× | 2.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.74ms | 24.89ms | 2.1× | 1.8% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.19ms | 23.93ms | 0.9× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 11.87ms | 10.39ms | 0.9× | 1.8% | PASS |
| mem_reads | `oltp_sum_range` | 11.88ms | 10.51ms | 0.9× | 1.7% | PASS |
| mem_reads | `oltp_order_range` | 2.38ms | 2.25ms | 0.9× | 1.8% | PASS |
| mem_reads | `oltp_distinct_range` | 2.82ms | 2.72ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_index_scan` | 2.73ms | 4.61ms | 1.7× | 1.9% | PASS |
| mem_reads | `select_random_points` | 19.84ms | 15.33ms | 0.8× | 1.7% | PASS |
| mem_reads | `select_random_ranges` | 4.76ms | 4.03ms | 0.8× | 1.8% | PASS |
| mem_reads | `covering_index_scan` | 4.04ms | 6.39ms | 1.6× | 2.2% | PASS |
| mem_reads | `groupby_scan` | 22.48ms | 19.93ms | 0.9× | 1.0% | PASS |
| mem_reads | `index_join` | 8.46ms | 7.06ms | 0.8× | 3.0% | PASS |
| mem_reads | `index_join_scan` | 2.90ms | 5.02ms | 1.7× | 4.3% | PASS |
| mem_reads | `types_table_scan` | 719.22ms | 510.24ms | 0.7× | 3.6% | PASS |
| mem_reads | `table_scan` | 963.57ms | 673.43ms | 0.7× | 4.0% | PASS |
| mem_reads | `oltp_read_only` | 103.80ms | 90.85ms | 0.9× | 3.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 143.35ms | 201.79ms | 1.4× | 2.0% | PASS |
| mem_writes | `oltp_insert` | 10.86ms | 24.50ms | 2.3× | 2.1% | PASS |
| mem_writes | `oltp_update_index` | 47.73ms | 92.31ms | 1.9× | 2.8% | PASS |
| mem_writes | `oltp_update_non_index` | 34.72ms | 52.98ms | 1.5× | 2.2% | PASS |
| mem_writes | `oltp_delete_insert` | 36.99ms | 63.47ms | 1.7× | 2.1% | PASS |
| mem_writes | `oltp_write_only` | 20.04ms | 38.64ms | 1.9× | 2.4% | PASS |
| mem_writes | `types_delete_insert` | 27.90ms | 31.65ms | 1.1× | 2.2% | PASS |
| mem_writes | `oltp_read_write` | 69.91ms | 86.26ms | 1.2× | 3.5% | PASS |
| file_reads | `oltp_point_select` | 83.44ms | 38.94ms | 0.5× | 2.2% | PASS |
| file_reads | `oltp_range_select` | 17.02ms | 11.31ms | 0.7× | 3.0% | PASS |
| file_reads | `oltp_sum_range` | 16.71ms | 11.15ms | 0.7× | 3.6% | PASS |
| file_reads | `oltp_order_range` | 3.04ms | 2.45ms | 0.8× | 2.3% | PASS |
| file_reads | `oltp_distinct_range` | 3.50ms | 2.96ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_index_scan` | 8.58ms | 5.93ms | 0.7× | 2.9% | PASS |
| file_reads | `select_random_points` | 23.19ms | 15.95ms | 0.7× | 5.3% | PASS |
| file_reads | `select_random_ranges` | 10.68ms | 5.62ms | 0.5× | 2.4% | PASS |
| file_reads | `covering_index_scan` | 10.33ms | 8.43ms | 0.8× | 3.3% | PASS |
| file_reads | `groupby_scan` | 24.19ms | 21.26ms | 0.9× | 2.5% | PASS |
| file_reads | `index_join` | 12.73ms | 8.57ms | 0.7× | 4.9% | PASS |
| file_reads | `index_join_scan` | 3.73ms | 5.93ms | 1.6× | 7.5% | PASS |
| file_reads | `types_table_scan` | 843.02ms | 627.53ms | 0.7× | 1.8% | PASS |
| file_reads | `table_scan` | 1.01s | 721.86ms | 0.7× | 1.4% | PASS |
| file_reads | `oltp_read_only` | 191.84ms | 117.58ms | 0.6× | 1.6% | PASS |
| file_writes | `oltp_bulk_insert` | 233.69ms | 278.63ms | 1.2× | 6.6% | PASS |
| file_writes | `oltp_insert` | 20.07ms | 46.25ms | 2.3× | 6.0% | FAIL |
| file_writes | `oltp_update_index` | 176.35ms | 189.38ms | 1.1× | 4.7% | PASS |
| file_writes | `oltp_update_non_index` | 141.21ms | 119.12ms | 0.8× | 4.4% | PASS |
| file_writes | `oltp_delete_insert` | 181.36ms | 146.96ms | 0.8× | 6.9% | PASS |
| file_writes | `oltp_write_only` | 121.06ms | 100.42ms | 0.8× | 5.4% | PASS |
| file_writes | `types_delete_insert` | 143.80ms | 81.60ms | 0.6× | 5.2% | PASS |
| file_writes | `oltp_read_write` | 181.01ms | 160.01ms | 0.9× | 5.1% | PASS |
| ac_reads | `oltp_point_select` | 47.55ms | 40.25ms | 0.8× | 3.0% | PASS |
| ac_reads | `oltp_range_select` | 14.61ms | 12.55ms | 0.9× | 3.0% | PASS |
| ac_reads | `oltp_sum_range` | 14.71ms | 12.82ms | 0.9× | 3.2% | PASS |
| ac_reads | `oltp_order_range` | 2.83ms | 2.55ms | 0.9× | 3.5% | PASS |
| ac_reads | `oltp_distinct_range` | 3.31ms | 3.10ms | 0.9× | 3.0% | PASS |
| ac_reads | `oltp_index_scan` | 5.22ms | 6.35ms | 1.2× | 2.9% | PASS |
| ac_reads | `select_random_points` | 22.67ms | 17.49ms | 0.8× | 3.9% | PASS |
| ac_reads | `select_random_ranges` | 7.34ms | 5.82ms | 0.8× | 2.3% | PASS |
| ac_reads | `covering_index_scan` | 6.83ms | 8.79ms | 1.3× | 3.4% | PASS |
| ac_reads | `groupby_scan` | 24.01ms | 21.82ms | 0.9× | 2.7% | PASS |
| ac_reads | `index_join` | 10.65ms | 8.46ms | 0.8× | 4.7% | PASS |
| ac_reads | `index_join_scan` | 3.33ms | 5.55ms | 1.7× | 4.5% | PASS |
| ac_reads | `types_table_scan` | 665.37ms | 471.09ms | 0.7× | 1.5% | PASS |
| ac_reads | `table_scan` | 817.30ms | 567.64ms | 0.7× | 3.4% | PASS |
| ac_reads | `oltp_read_only` | 124.79ms | 106.60ms | 0.9× | 3.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.07ms | 29.11ms | 1.3× | 4.9% | PASS |
| ac_writes | `oltp_insert_ac` | 24.69ms | 36.44ms | 1.5× | 5.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.79ms | 60.13ms | 2.3× | 5.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.65ms | 35.14ms | 1.6× | 4.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.27ms | 46.94ms | 1.9× | 5.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.71ms | 45.19ms | 1.8× | 4.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.15ms | 35.31ms | 1.5× | 5.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.98ms | 49.17ms | 1.8× | 6.3% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 35.85ms | 37.84ms | 1.1× | 2.5% | PASS |
| mem_reads | `oltp_range_select` | 16.71ms | 15.05ms | 0.9× | 1.5% | PASS |
| mem_reads | `oltp_sum_range` | 15.01ms | 14.48ms | 1.0× | 2.3% | PASS |
| mem_reads | `oltp_order_range` | 3.21ms | 3.31ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 4.34ms | 4.41ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_index_scan` | 4.01ms | 6.29ms | 1.6× | 2.4% | PASS |
| mem_reads | `select_random_points` | 22.35ms | 20.97ms | 0.9× | 3.9% | PASS |
| mem_reads | `select_random_ranges` | 6.70ms | 6.50ms | 1.0× | 2.2% | PASS |
| mem_reads | `covering_index_scan` | 7.78ms | 11.07ms | 1.4× | 1.2% | PASS |
| mem_reads | `groupby_scan` | 34.15ms | 33.98ms | 1.0× | 0.9% | PASS |
| mem_reads | `index_join` | 10.48ms | 10.02ms | 1.0× | 3.3% | PASS |
| mem_reads | `index_join_scan` | 3.78ms | 6.18ms | 1.6× | 3.1% | PASS |
| mem_reads | `types_table_scan` | 1.06s | 882.41ms | 0.8× | 1.8% | PASS |
| mem_reads | `table_scan` | 1.20s | 988.31ms | 0.8× | 1.7% | PASS |
| mem_reads | `oltp_read_only` | 139.51ms | 140.93ms | 1.0× | 1.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 246.09ms | 342.13ms | 1.4× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 18.70ms | 38.82ms | 2.1× | 1.4% | PASS |
| mem_writes | `oltp_update_index` | 65.63ms | 133.72ms | 2.0× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 49.65ms | 83.06ms | 1.7× | 2.0% | PASS |
| mem_writes | `oltp_delete_insert` | 54.18ms | 100.72ms | 1.9× | 2.2% | PASS |
| mem_writes | `oltp_write_only` | 28.77ms | 59.24ms | 2.1× | 1.6% | PASS |
| mem_writes | `types_delete_insert` | 39.35ms | 50.97ms | 1.3× | 2.0% | PASS |
| mem_writes | `oltp_read_write` | 99.97ms | 138.93ms | 1.4× | 2.6% | PASS |
| file_reads | `oltp_point_select` | 107.44ms | 55.79ms | 0.5× | 1.7% | PASS |
| file_reads | `oltp_range_select` | 24.72ms | 17.31ms | 0.7× | 2.1% | PASS |
| file_reads | `oltp_sum_range` | 22.76ms | 16.82ms | 0.7× | 1.5% | PASS |
| file_reads | `oltp_order_range` | 4.33ms | 3.64ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 5.45ms | 4.73ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 11.30ms | 8.40ms | 0.7× | 1.6% | PASS |
| file_reads | `select_random_points` | 31.31ms | 24.11ms | 0.8× | 4.0% | PASS |
| file_reads | `select_random_ranges` | 14.25ms | 8.55ms | 0.6× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 15.34ms | 13.27ms | 0.9× | 1.5% | PASS |
| file_reads | `groupby_scan` | 35.55ms | 34.46ms | 1.0× | 1.1% | PASS |
| file_reads | `index_join` | 15.10ms | 11.87ms | 0.8× | 3.0% | PASS |
| file_reads | `index_join_scan` | 4.82ms | 6.62ms | 1.4× | 2.3% | PASS |
| file_reads | `types_table_scan` | 1.06s | 889.23ms | 0.8× | 1.7% | PASS |
| file_reads | `table_scan` | 1.19s | 986.46ms | 0.8× | 2.0% | PASS |
| file_reads | `oltp_read_only` | 251.38ms | 170.42ms | 0.7× | 1.3% | PASS |
| file_writes | `oltp_bulk_insert` | 268.51ms | 359.07ms | 1.3× | 1.0% | PASS |
| file_writes | `oltp_insert` | 26.33ms | 44.31ms | 1.7× | 1.3% | PASS |
| file_writes | `oltp_update_index` | 101.32ms | 156.03ms | 1.5× | 2.4% | PASS |
| file_writes | `oltp_update_non_index` | 87.78ms | 98.88ms | 1.1× | 5.1% | PASS |
| file_writes | `oltp_delete_insert` | 89.93ms | 118.15ms | 1.3× | 1.8% | PASS |
| file_writes | `oltp_write_only` | 61.11ms | 74.36ms | 1.2× | 2.6% | PASS |
| file_writes | `types_delete_insert` | 66.59ms | 62.33ms | 0.9× | 1.8% | PASS |
| file_writes | `oltp_read_write` | 136.23ms | 154.00ms | 1.1× | 3.0% | PASS |
| ac_reads | `oltp_point_select` | 60.79ms | 55.78ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_range_select` | 19.98ms | 17.18ms | 0.9× | 1.9% | PASS |
| ac_reads | `oltp_sum_range` | 18.11ms | 16.85ms | 0.9× | 2.5% | PASS |
| ac_reads | `oltp_order_range` | 3.86ms | 3.63ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_distinct_range` | 4.96ms | 4.74ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 6.75ms | 8.47ms | 1.3× | 1.9% | PASS |
| ac_reads | `select_random_points` | 26.42ms | 24.21ms | 0.9× | 2.5% | PASS |
| ac_reads | `select_random_ranges` | 9.49ms | 8.64ms | 0.9× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 10.70ms | 13.23ms | 1.2× | 1.7% | PASS |
| ac_reads | `groupby_scan` | 35.07ms | 34.48ms | 1.0× | 1.1% | PASS |
| ac_reads | `index_join` | 12.61ms | 11.86ms | 0.9× | 2.7% | PASS |
| ac_reads | `index_join_scan` | 4.29ms | 6.69ms | 1.6× | 2.3% | PASS |
| ac_reads | `types_table_scan` | 1.06s | 886.62ms | 0.8× | 1.1% | PASS |
| ac_reads | `table_scan` | 1.20s | 988.35ms | 0.8× | 2.1% | PASS |
| ac_reads | `oltp_read_only` | 183.19ms | 170.84ms | 0.9× | 2.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.55ms | 34.98ms | 1.5× | 7.9% | PASS |
| ac_writes | `oltp_insert_ac` | 25.80ms | 53.81ms | 2.1× | 5.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.74ms | 70.56ms | 2.6× | 5.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.59ms | 45.35ms | 1.9× | 6.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 27.14ms | 57.74ms | 2.1× | 7.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 27.20ms | 56.27ms | 2.1× | 6.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 24.78ms | 43.59ms | 1.8× | 7.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.94ms | 62.92ms | 1.9× | 5.0% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 34.24ms | 37.91ms | 1.1× | 2.0% | PASS |
| mem_reads | `oltp_range_select` | 20.60ms | 21.93ms | 1.1× | 2.5% | PASS |
| mem_reads | `oltp_sum_range` | 17.54ms | 20.52ms | 1.2× | 1.8% | PASS |
| mem_reads | `oltp_order_range` | 3.69ms | 3.97ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 4.83ms | 5.13ms | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_index_scan` | 4.64ms | 6.09ms | 1.3× | 2.0% | PASS |
| mem_reads | `select_random_points` | 27.65ms | 27.98ms | 1.0× | 1.8% | PASS |
| mem_reads | `select_random_ranges` | 7.51ms | 8.08ms | 1.1× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 7.73ms | 10.60ms | 1.4× | 1.5% | PASS |
| mem_reads | `groupby_scan` | 39.31ms | 41.80ms | 1.1× | 1.2% | PASS |
| mem_reads | `index_join` | 7.77ms | 10.68ms | 1.4× | 2.6% | PASS |
| mem_reads | `index_join_scan` | 4.22ms | 6.56ms | 1.6× | 4.0% | PASS |
| mem_reads | `types_table_scan` | 1.11s | 932.93ms | 0.8× | 1.2% | PASS |
| mem_reads | `table_scan` | 1.42s | 1.04s | 0.7× | 3.2% | PASS |
| mem_reads | `oltp_read_only` | 161.76ms | 173.40ms | 1.1× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 251.10ms | 325.26ms | 1.3× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 19.54ms | 34.97ms | 1.8× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 69.75ms | 123.65ms | 1.8× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 54.50ms | 83.10ms | 1.5× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 51.51ms | 93.27ms | 1.8× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 29.08ms | 56.55ms | 1.9× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 35.01ms | 48.59ms | 1.4× | 1.0% | PASS |
| mem_writes | `oltp_read_write` | 110.06ms | 151.50ms | 1.4× | 2.3% | PASS |
| file_reads | `oltp_point_select` | 125.67ms | 59.70ms | 0.5× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 30.95ms | 24.71ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 28.02ms | 23.55ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 4.76ms | 4.29ms | 0.9× | 0.7% | PASS |
| file_reads | `oltp_distinct_range` | 5.85ms | 5.42ms | 0.9× | 0.5% | PASS |
| file_reads | `oltp_index_scan` | 13.87ms | 8.39ms | 0.6× | 1.1% | PASS |
| file_reads | `select_random_points` | 37.45ms | 30.57ms | 0.8× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 16.67ms | 10.48ms | 0.6× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 17.14ms | 12.86ms | 0.8× | 0.9% | PASS |
| file_reads | `groupby_scan` | 40.27ms | 42.49ms | 1.1× | 1.2% | PASS |
| file_reads | `index_join` | 13.12ms | 12.69ms | 1.0× | 1.9% | PASS |
| file_reads | `index_join_scan` | 5.13ms | 6.83ms | 1.3× | 2.8% | PASS |
| file_reads | `types_table_scan` | 1.20s | 949.89ms | 0.8× | 2.4% | PASS |
| file_reads | `table_scan` | 1.26s | 1.02s | 0.8× | 1.0% | PASS |
| file_reads | `oltp_read_only` | 278.79ms | 196.51ms | 0.7× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 268.01ms | 334.42ms | 1.2× | 0.8% | PASS |
| file_writes | `oltp_insert` | 26.54ms | 39.01ms | 1.5× | 1.0% | PASS |
| file_writes | `oltp_update_index` | 99.69ms | 133.63ms | 1.3× | 1.1% | PASS |
| file_writes | `oltp_update_non_index` | 80.59ms | 88.64ms | 1.1× | 1.9% | PASS |
| file_writes | `oltp_delete_insert` | 77.89ms | 101.55ms | 1.3× | 1.2% | PASS |
| file_writes | `oltp_write_only` | 51.88ms | 65.80ms | 1.3× | 2.2% | PASS |
| file_writes | `types_delete_insert` | 51.94ms | 57.18ms | 1.1× | 1.7% | PASS |
| file_writes | `oltp_read_write` | 124.41ms | 154.43ms | 1.2× | 1.3% | PASS |
| ac_reads | `oltp_point_select` | 63.82ms | 59.10ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 23.65ms | 24.25ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_sum_range` | 21.64ms | 23.32ms | 1.1× | 1.5% | PASS |
| ac_reads | `oltp_order_range` | 4.19ms | 4.30ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 5.27ms | 5.43ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_index_scan` | 8.06ms | 8.50ms | 1.1× | 1.7% | PASS |
| ac_reads | `select_random_points` | 31.86ms | 30.91ms | 1.0× | 2.2% | PASS |
| ac_reads | `select_random_ranges` | 10.69ms | 10.53ms | 1.0× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 11.21ms | 13.01ms | 1.2× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 39.55ms | 42.28ms | 1.1× | 1.1% | PASS |
| ac_reads | `index_join` | 9.93ms | 12.37ms | 1.2× | 1.7% | PASS |
| ac_reads | `index_join_scan` | 4.62ms | 7.05ms | 1.5× | 2.7% | PASS |
| ac_reads | `types_table_scan` | 1.24s | 985.46ms | 0.8× | 1.0% | PASS |
| ac_reads | `table_scan` | 1.51s | 1.07s | 0.7× | 1.1% | PASS |
| ac_reads | `oltp_read_only` | 204.50ms | 204.47ms | 1.0× | 1.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 16.24ms | 28.17ms | 1.7× | 5.7% | PASS |
| ac_writes | `oltp_insert_ac` | 17.81ms | 42.43ms | 2.4× | 3.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 19.84ms | 57.42ms | 2.9× | 4.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 16.20ms | 35.50ms | 2.2× | 4.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 18.36ms | 46.68ms | 2.5× | 5.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 18.05ms | 45.44ms | 2.5× | 4.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 15.29ms | 34.23ms | 2.2× | 4.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.50ms | 55.12ms | 2.2× | 4.5% | PASS |

</details>

</details>

## Version-control latency

Wall time: 6m 12s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 25.41ms | 38.00ms | 66.9% | 0.8% | PASS |
| `status_dirty_many_tables` | 27.98ms | 42.00ms | 66.6% | 0.7% | PASS |
| `diff_regular_working_one_table` | 24.40ms | 33.00ms | 73.9% | 1.1% | PASS |
| `diff_regular_working_many_tables` | 31.97ms | 50.00ms | 63.9% | 0.6% | PASS |
| `diff_stat_working_many_tables` | 32.17ms | 48.00ms | 67.0% | 1.1% | PASS |
| `diff_schema_working_many_tables` | 32.27ms | 48.00ms | 67.2% | 1.0% | PASS |
| `branch_list_many_branches` | 19.27ms | 25.00ms | 77.1% | 1.6% | PASS |
| `branch_create_delete` | 22.05ms | 27.00ms | 81.7% | 2.9% | PASS |
| `at_literal_deep_history` | 20.63ms | 28.00ms | 73.7% | 1.1% | PASS |
| `diff_literal_deep_history` | 20.53ms | 28.00ms | 73.3% | 1.3% | PASS |
| `history_literal_deep_history` | 21.79ms | 30.00ms | 72.6% | 1.3% | PASS |
| `checkout_branch_clean` | 26.00ms | 43.00ms | 60.5% | 0.8% | PASS |
| `merge_data_no_conflicts` | 22.88ms | 33.00ms | 69.3% | 1.3% | PASS |
| `merge_data_secondary_index` | 743.08ms | 944.00ms | 78.7% | 0.7% | PASS |
| `merge_schema_no_conflicts` | 17.99ms | 24.00ms | 75.0% | 2.1% | PASS |
| `merge_data_conflicts` | 24.49ms | 33.00ms | 74.2% | 0.9% | PASS |
| `merge_data_conflicts_with_resolve` | 25.15ms | 34.00ms | 74.0% | 0.7% | PASS |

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
| copy_fsync | candidate | 405.180 | 404.902–536.280 | 31.836 | 246.80 | 107968301 |
| push_initial | candidate | 750.117 | 719.436–837.826 | 348.345 | 133.31 | 107956807 |
| clone_initial | candidate | 879.138 | 834.520–904.711 | 371.111 | 113.75 | 108475105 |
| push_noop | candidate | 0.555 | 0.542–0.837 | 0.303 | — | 0 |
| fetch_noop | candidate | 0.152 | 0.143–0.173 | 0.154 | — | 0 |
| push_incremental | candidate | 67.637 | 65.102–77.609 | 47.815 | 14.78 | 7909775 |
| fetch_incremental | candidate | 82.430 | 70.004–137.141 | 57.163 | 12.13 | 7910084 |
| pull_fast_forward | candidate | 73.519 | 72.570–142.182 | 57.929 | 13.60 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.49 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.36 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.75 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.75 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.75 | 10.741 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.75 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.75 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 4149.846 | 3230.165–4155.146 | 569.774 | 240.97 | 1087718066 |
| push_initial | candidate | 5980.130 | 5867.930–6576.158 | 3318.773 | 167.22 | 1079566310 |
| clone_initial | candidate | 4512.855 | 4355.911–4557.168 | 3444.979 | 221.59 | 1102407396 |
| push_noop | candidate | 0.464 | 0.428–0.482 | 0.212 | — | 0 |
| fetch_noop | candidate | 0.083 | 0.078–0.083 | 0.084 | — | 0 |
| push_incremental | candidate | 183.973 | 179.197–186.408 | 180.781 | 5.44 | 15806003 |
| fetch_incremental | candidate | 188.581 | 188.000–191.739 | 185.082 | 5.30 | 15806513 |
| pull_fast_forward | candidate | 190.763 | 190.541–192.124 | 186.573 | 5.24 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.71 | 2091.748 | 1087.622 | 263466 | 20541 |
| clone_initial | candidate | 131.61 | 2178.546 | 1133.868 | 284132 | 32259 |
| push_noop | candidate | 44.17 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.17 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.41 | 46.209 | 15.928 | 9986 | 313 |
| fetch_incremental | candidate | 50.61 | 61.789 | 15.928 | 13785 | 313 |
| pull_fast_forward | candidate | 50.54 | 61.792 | 16.978 | 13801 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
