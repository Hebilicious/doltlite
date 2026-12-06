# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-06 20:01 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/47683071836)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.10× | 1.5% | **PASS** |
| Writes | 1.65× | 1.4% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.80× | 1.3% | **PASS** |
| Writes | 1.11× | 2.0% | **PASS** |
| Autocommit writes | 2.09× | 7.3% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.10× | 1.3% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.09× | 1.7% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.04× | 1.7% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.15× | 1.3% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.54× | 1.5% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.78× | 1.4% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.62× | 1.5% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.66× | 1.2% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.76× | 1.1% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.81× | 1.5% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.76× | 1.1% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.87× | 1.3% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 0.95× | 1.8% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.15× | 4.0% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.07× | 6.3% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.29× | 1.6% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.00× | 1.2% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.01× | 1.8% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 0.96× | 1.5% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.08× | 1.5% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.52× | 7.9% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.00× | 6.3% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 1.80× | 20.5% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.03× | 5.9% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.53ms | 22.40ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_range_select` | 8.71ms | 9.20ms | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_sum_range` | 7.59ms | 8.48ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_order_range` | 2.19ms | 2.35ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.04ms | 3.20ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.18ms | 4.11ms | 1.3× | 2.0% | PASS |
| mem_reads | `select_random_points` | 10.69ms | 9.39ms | 0.9× | 2.4% | PASS |
| mem_reads | `select_random_ranges` | 3.72ms | 3.73ms | 1.0× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 5.90ms | 7.78ms | 1.3× | 1.1% | PASS |
| mem_reads | `groupby_scan` | 25.30ms | 26.70ms | 1.1× | 0.9% | PASS |
| mem_reads | `index_join` | 4.53ms | 6.37ms | 1.4× | 2.9% | PASS |
| mem_reads | `index_join_scan` | 2.68ms | 4.56ms | 1.7× | 1.9% | PASS |
| mem_reads | `types_table_scan` | 885.51ms | 656.94ms | 0.7× | 2.1% | PASS |
| mem_reads | `table_scan` | 1.10s | 751.10ms | 0.7× | 1.1% | PASS |
| mem_reads | `oltp_read_only` | 86.08ms | 91.46ms | 1.1× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 141.97ms | 207.78ms | 1.5× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 12.38ms | 20.32ms | 1.6× | 1.3% | PASS |
| mem_writes | `oltp_update_index` | 41.36ms | 71.83ms | 1.7× | 2.0% | PASS |
| mem_writes | `oltp_update_non_index` | 28.97ms | 43.29ms | 1.5× | 1.5% | PASS |
| mem_writes | `oltp_delete_insert` | 37.06ms | 56.66ms | 1.5× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 18.30ms | 33.94ms | 1.9× | 1.4% | PASS |
| mem_writes | `types_delete_insert` | 20.59ms | 23.97ms | 1.2× | 1.6% | PASS |
| mem_writes | `oltp_read_write` | 52.67ms | 75.89ms | 1.4× | 1.8% | PASS |
| file_reads | `oltp_point_select` | 89.54ms | 38.85ms | 0.4× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 16.15ms | 11.05ms | 0.7× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 15.24ms | 10.41ms | 0.7× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 3.03ms | 2.62ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_distinct_range` | 3.86ms | 3.46ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 10.51ms | 6.03ms | 0.6× | 1.2% | PASS |
| file_reads | `select_random_points` | 18.60ms | 11.56ms | 0.6× | 2.3% | PASS |
| file_reads | `select_random_ranges` | 10.89ms | 5.50ms | 0.5× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 13.44ms | 9.72ms | 0.7× | 0.7% | PASS |
| file_reads | `groupby_scan` | 26.10ms | 27.02ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 8.59ms | 7.73ms | 0.9× | 1.2% | PASS |
| file_reads | `index_join_scan` | 3.50ms | 4.72ms | 1.4× | 2.4% | PASS |
| file_reads | `types_table_scan` | 875.76ms | 662.17ms | 0.8× | 1.6% | PASS |
| file_reads | `table_scan` | 1.04s | 741.18ms | 0.7× | 1.3% | PASS |
| file_reads | `oltp_read_only` | 185.91ms | 115.07ms | 0.6× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 193.35ms | 258.60ms | 1.3× | 2.0% | PASS |
| file_writes | `oltp_insert` | 25.77ms | 34.27ms | 1.3× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 144.45ms | 131.42ms | 0.9× | 2.7% | PASS |
| file_writes | `oltp_update_non_index` | 117.68ms | 87.32ms | 0.7× | 1.8% | PASS |
| file_writes | `oltp_delete_insert` | 123.92ms | 104.82ms | 0.8× | 1.8% | PASS |
| file_writes | `oltp_write_only` | 93.06ms | 77.55ms | 0.8× | 1.7% | PASS |
| file_writes | `types_delete_insert` | 78.67ms | 55.22ms | 0.7× | 1.7% | PASS |
| file_writes | `oltp_read_write` | 133.63ms | 120.27ms | 0.9× | 4.3% | PASS |
| ac_reads | `oltp_point_select` | 43.05ms | 39.21ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 11.63ms | 11.15ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 10.50ms | 10.42ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 2.61ms | 2.61ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 3.40ms | 3.45ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_index_scan` | 5.92ms | 6.03ms | 1.0× | 1.1% | PASS |
| ac_reads | `select_random_points` | 13.77ms | 11.42ms | 0.8× | 2.0% | PASS |
| ac_reads | `select_random_ranges` | 6.28ms | 5.50ms | 0.9× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 8.81ms | 9.77ms | 1.1× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 25.55ms | 27.11ms | 1.1× | 0.8% | PASS |
| ac_reads | `index_join` | 6.31ms | 7.97ms | 1.3× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 3.11ms | 4.85ms | 1.6× | 2.6% | PASS |
| ac_reads | `types_table_scan` | 899.58ms | 667.67ms | 0.7× | 1.3% | PASS |
| ac_reads | `table_scan` | 1.10s | 757.69ms | 0.7× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 122.11ms | 116.28ms | 1.0× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 16.36ms | 28.63ms | 1.8× | 7.6% | PASS |
| ac_writes | `oltp_insert_ac` | 18.69ms | 44.99ms | 2.4× | 8.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.11ms | 67.09ms | 3.3× | 6.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 16.93ms | 39.95ms | 2.4× | 5.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 18.99ms | 52.69ms | 2.8× | 7.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 18.69ms | 53.02ms | 2.8× | 11.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 16.48ms | 39.91ms | 2.4× | 10.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.01ms | 58.81ms | 2.4× | 18.8% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 36.19ms | 38.66ms | 1.1× | 2.5% | PASS |
| mem_reads | `oltp_range_select` | 16.95ms | 15.84ms | 0.9× | 2.4% | PASS |
| mem_reads | `oltp_sum_range` | 15.59ms | 15.76ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_order_range` | 3.32ms | 3.38ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 4.45ms | 4.47ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_index_scan` | 4.10ms | 6.61ms | 1.6× | 2.1% | PASS |
| mem_reads | `select_random_points` | 24.36ms | 22.90ms | 0.9× | 3.8% | PASS |
| mem_reads | `select_random_ranges` | 6.87ms | 6.79ms | 1.0× | 1.8% | PASS |
| mem_reads | `covering_index_scan` | 7.76ms | 11.36ms | 1.5× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 34.79ms | 34.59ms | 1.0× | 1.1% | PASS |
| mem_reads | `index_join` | 10.57ms | 10.33ms | 1.0× | 2.0% | PASS |
| mem_reads | `index_join_scan` | 3.75ms | 6.64ms | 1.8× | 2.6% | PASS |
| mem_reads | `types_table_scan` | 1.21s | 937.96ms | 0.8× | 0.8% | PASS |
| mem_reads | `table_scan` | 1.37s | 1.04s | 0.8× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 152.44ms | 149.31ms | 1.0× | 1.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 245.69ms | 348.10ms | 1.4× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 18.60ms | 40.81ms | 2.2× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 71.33ms | 149.76ms | 2.1× | 1.1% | PASS |
| mem_writes | `oltp_update_non_index` | 53.74ms | 90.52ms | 1.7× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 56.49ms | 105.96ms | 1.9× | 1.7% | PASS |
| mem_writes | `oltp_write_only` | 28.39ms | 60.91ms | 2.1× | 1.6% | PASS |
| mem_writes | `types_delete_insert` | 38.41ms | 51.83ms | 1.3× | 1.7% | PASS |
| mem_writes | `oltp_read_write` | 99.77ms | 143.13ms | 1.4× | 2.3% | PASS |
| file_reads | `oltp_point_select` | 111.41ms | 58.12ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 25.68ms | 18.11ms | 0.7× | 1.9% | PASS |
| file_reads | `oltp_sum_range` | 23.31ms | 17.61ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_order_range` | 4.26ms | 3.62ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 5.38ms | 4.75ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_index_scan` | 11.62ms | 8.63ms | 0.7× | 1.4% | PASS |
| file_reads | `select_random_points` | 35.12ms | 25.92ms | 0.7× | 2.7% | PASS |
| file_reads | `select_random_ranges` | 14.53ms | 8.72ms | 0.6× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 15.69ms | 13.56ms | 0.9× | 1.0% | PASS |
| file_reads | `groupby_scan` | 36.13ms | 35.53ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 15.94ms | 12.22ms | 0.8× | 2.7% | PASS |
| file_reads | `index_join_scan` | 4.73ms | 6.85ms | 1.4× | 2.8% | PASS |
| file_reads | `types_table_scan` | 1.05s | 878.37ms | 0.8× | 1.0% | PASS |
| file_reads | `table_scan` | 1.31s | 1.00s | 0.8× | 2.3% | PASS |
| file_reads | `oltp_read_only` | 251.09ms | 170.61ms | 0.7× | 1.7% | PASS |
| file_writes | `oltp_bulk_insert` | 269.37ms | 361.40ms | 1.3× | 1.1% | PASS |
| file_writes | `oltp_insert` | 26.11ms | 44.99ms | 1.7× | 1.7% | PASS |
| file_writes | `oltp_update_index` | 134.15ms | 161.77ms | 1.2× | 6.1% | PASS |
| file_writes | `oltp_update_non_index` | 119.42ms | 103.26ms | 0.9× | 9.5% | PASS |
| file_writes | `oltp_delete_insert` | 101.21ms | 122.96ms | 1.2× | 1.3% | PASS |
| file_writes | `oltp_write_only` | 81.63ms | 77.24ms | 0.9× | 11.4% | PASS |
| file_writes | `types_delete_insert` | 75.45ms | 65.32ms | 0.9× | 1.8% | PASS |
| file_writes | `oltp_read_write` | 151.51ms | 157.62ms | 1.0× | 10.4% | PASS |
| ac_reads | `oltp_point_select` | 60.46ms | 56.89ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_range_select` | 19.80ms | 17.45ms | 0.9× | 2.8% | PASS |
| ac_reads | `oltp_sum_range` | 17.57ms | 16.97ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 3.75ms | 3.59ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_distinct_range` | 4.82ms | 4.70ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_index_scan` | 6.80ms | 8.41ms | 1.2× | 1.4% | PASS |
| ac_reads | `select_random_points` | 25.79ms | 24.24ms | 0.9× | 3.3% | PASS |
| ac_reads | `select_random_ranges` | 9.41ms | 8.64ms | 0.9× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 10.52ms | 13.19ms | 1.3× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 34.90ms | 34.65ms | 1.0× | 1.1% | PASS |
| ac_reads | `index_join` | 12.66ms | 11.65ms | 0.9× | 3.1% | PASS |
| ac_reads | `index_join_scan` | 4.25ms | 6.82ms | 1.6× | 2.1% | PASS |
| ac_reads | `types_table_scan` | 1.10s | 895.29ms | 0.8× | 2.4% | PASS |
| ac_reads | `table_scan` | 1.20s | 977.35ms | 0.8× | 1.4% | PASS |
| ac_reads | `oltp_read_only` | 176.48ms | 168.21ms | 1.0× | 1.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.40ms | 35.33ms | 1.5× | 7.5% | PASS |
| ac_writes | `oltp_insert_ac` | 27.31ms | 47.51ms | 1.7× | 6.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.99ms | 70.44ms | 2.6× | 4.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.13ms | 43.46ms | 2.0× | 6.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.47ms | 58.57ms | 2.2× | 7.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.43ms | 56.04ms | 2.1× | 6.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 24.36ms | 43.14ms | 1.8× | 6.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.41ms | 64.03ms | 2.0× | 3.9% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 32.51ms | 31.23ms | 1.0× | 1.8% | PASS |
| mem_reads | `oltp_range_select` | 15.66ms | 13.22ms | 0.8× | 1.7% | PASS |
| mem_reads | `oltp_sum_range` | 13.89ms | 12.54ms | 0.9× | 2.6% | PASS |
| mem_reads | `oltp_order_range` | 2.94ms | 2.83ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.75ms | 3.66ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.45ms | 5.45ms | 1.6× | 1.7% | PASS |
| mem_reads | `select_random_points` | 20.60ms | 17.75ms | 0.9× | 3.7% | PASS |
| mem_reads | `select_random_ranges` | 5.72ms | 5.14ms | 0.9× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 6.19ms | 8.63ms | 1.4× | 1.1% | PASS |
| mem_reads | `groupby_scan` | 29.59ms | 29.70ms | 1.0× | 0.9% | PASS |
| mem_reads | `index_join` | 10.00ms | 9.21ms | 0.9× | 3.0% | PASS |
| mem_reads | `index_join_scan` | 3.23ms | 5.96ms | 1.8× | 2.3% | PASS |
| mem_reads | `types_table_scan` | 975.72ms | 788.80ms | 0.8× | 2.5% | PASS |
| mem_reads | `table_scan` | 1.14s | 892.62ms | 0.8× | 1.7% | PASS |
| mem_reads | `oltp_read_only` | 118.78ms | 111.53ms | 0.9× | 2.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 188.86ms | 259.46ms | 1.4× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 15.12ms | 31.34ms | 2.1× | 1.5% | PASS |
| mem_writes | `oltp_update_index` | 60.26ms | 115.77ms | 1.9× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 45.37ms | 68.05ms | 1.5× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 47.61ms | 82.17ms | 1.7× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 25.25ms | 48.11ms | 1.9× | 1.5% | PASS |
| mem_writes | `types_delete_insert` | 33.15ms | 39.57ms | 1.2× | 1.2% | PASS |
| mem_writes | `oltp_read_write` | 88.56ms | 111.01ms | 1.3× | 2.9% | PASS |
| file_reads | `oltp_point_select` | 104.72ms | 47.95ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 23.33ms | 14.86ms | 0.6× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 21.70ms | 14.41ms | 0.7× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 3.75ms | 3.06ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_distinct_range` | 4.54ms | 3.86ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 10.68ms | 7.03ms | 0.7× | 1.0% | PASS |
| file_reads | `select_random_points` | 28.17ms | 19.18ms | 0.7× | 3.8% | PASS |
| file_reads | `select_random_ranges` | 12.99ms | 6.85ms | 0.5× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 13.75ms | 10.40ms | 0.8× | 0.9% | PASS |
| file_reads | `groupby_scan` | 30.46ms | 30.00ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 14.15ms | 10.04ms | 0.7× | 2.3% | PASS |
| file_reads | `index_join_scan` | 4.04ms | 5.76ms | 1.4× | 3.2% | PASS |
| file_reads | `types_table_scan` | 1.05s | 839.28ms | 0.8× | 1.4% | PASS |
| file_reads | `table_scan` | 1.15s | 906.15ms | 0.8× | 0.8% | PASS |
| file_reads | `oltp_read_only` | 218.80ms | 134.04ms | 0.6× | 1.2% | PASS |
| file_writes | `oltp_bulk_insert` | 256.27ms | 327.19ms | 1.3× | 6.0% | PASS |
| file_writes | `oltp_insert` | 28.87ms | 53.07ms | 1.8× | 4.8% | PASS |
| file_writes | `oltp_update_index` | 157.58ms | 187.43ms | 1.2× | 7.7% | PASS |
| file_writes | `oltp_update_non_index` | 133.91ms | 125.45ms | 0.9× | 11.3% | PASS |
| file_writes | `oltp_delete_insert` | 155.83ms | 142.57ms | 0.9× | 4.1% | PASS |
| file_writes | `oltp_write_only` | 113.53ms | 95.52ms | 0.8× | 6.7% | PASS |
| file_writes | `types_delete_insert` | 111.92ms | 74.25ms | 0.7× | 8.1% | PASS |
| file_writes | `oltp_read_write` | 170.20ms | 153.36ms | 0.9× | 4.9% | PASS |
| ac_reads | `oltp_point_select` | 52.55ms | 45.70ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_range_select` | 16.99ms | 14.05ms | 0.8× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 16.23ms | 13.86ms | 0.9× | 2.1% | PASS |
| ac_reads | `oltp_order_range` | 3.27ms | 3.02ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_distinct_range` | 4.08ms | 3.86ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 6.03ms | 7.04ms | 1.2× | 1.1% | PASS |
| ac_reads | `select_random_points` | 20.80ms | 17.93ms | 0.9× | 2.0% | PASS |
| ac_reads | `select_random_ranges` | 7.97ms | 6.67ms | 0.8× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 8.79ms | 10.04ms | 1.1× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 29.14ms | 29.30ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 10.89ms | 9.35ms | 0.9× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 3.65ms | 5.73ms | 1.6× | 1.8% | PASS |
| ac_reads | `types_table_scan` | 892.67ms | 748.96ms | 0.8× | 2.3% | PASS |
| ac_reads | `table_scan` | 973.52ms | 801.59ms | 0.8× | 1.8% | PASS |
| ac_reads | `oltp_read_only` | 142.66ms | 130.21ms | 0.9× | 1.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 29.26ms | 39.77ms | 1.4× | 25.3% | PASS |
| ac_writes | `oltp_insert_ac` | 28.68ms | 47.49ms | 1.7× | 19.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 29.01ms | 72.23ms | 2.5× | 18.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.40ms | 39.93ms | 1.7× | 22.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 28.47ms | 50.78ms | 1.8× | 18.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 28.96ms | 52.59ms | 1.8× | 27.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.60ms | 41.04ms | 1.9× | 32.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.68ms | 54.90ms | 1.7× | 12.2% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.93ms | 38.57ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_range_select` | 20.75ms | 21.69ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_sum_range` | 18.04ms | 20.66ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 3.53ms | 3.90ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 4.68ms | 5.07ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 4.54ms | 6.05ms | 1.3× | 1.7% | PASS |
| mem_reads | `select_random_points` | 28.05ms | 30.18ms | 1.1× | 1.5% | PASS |
| mem_reads | `select_random_ranges` | 7.78ms | 8.61ms | 1.1× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 7.70ms | 10.73ms | 1.4× | 1.1% | PASS |
| mem_reads | `groupby_scan` | 36.49ms | 38.92ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 7.91ms | 10.80ms | 1.4× | 1.5% | PASS |
| mem_reads | `index_join_scan` | 3.96ms | 6.17ms | 1.6× | 2.5% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 860.55ms | 0.8× | 0.8% | PASS |
| mem_reads | `table_scan` | 1.18s | 966.52ms | 0.8× | 1.0% | PASS |
| mem_reads | `oltp_read_only` | 153.09ms | 171.08ms | 1.1× | 1.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 249.15ms | 328.17ms | 1.3× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 18.96ms | 34.13ms | 1.8× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 66.50ms | 122.14ms | 1.8× | 1.3% | PASS |
| mem_writes | `oltp_update_non_index` | 52.09ms | 81.77ms | 1.6× | 1.3% | PASS |
| mem_writes | `oltp_delete_insert` | 49.98ms | 92.16ms | 1.8× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 27.29ms | 54.41ms | 2.0× | 1.0% | PASS |
| mem_writes | `types_delete_insert` | 33.62ms | 48.80ms | 1.5× | 1.6% | PASS |
| mem_writes | `oltp_read_write` | 103.13ms | 151.25ms | 1.5× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 104.49ms | 56.67ms | 0.5× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 28.33ms | 24.02ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 25.84ms | 23.00ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 4.51ms | 4.26ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 5.66ms | 5.43ms | 1.0× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 12.19ms | 8.34ms | 0.7× | 1.6% | PASS |
| file_reads | `select_random_points` | 37.85ms | 33.62ms | 0.9× | 1.4% | PASS |
| file_reads | `select_random_ranges` | 15.36ms | 10.76ms | 0.7× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 15.41ms | 13.03ms | 0.8× | 1.1% | PASS |
| file_reads | `groupby_scan` | 37.87ms | 39.71ms | 1.0× | 1.1% | PASS |
| file_reads | `index_join` | 12.81ms | 13.14ms | 1.0× | 2.2% | PASS |
| file_reads | `index_join_scan` | 5.47ms | 7.03ms | 1.3× | 3.3% | PASS |
| file_reads | `types_table_scan` | 1.08s | 877.51ms | 0.8× | 2.3% | PASS |
| file_reads | `table_scan` | 1.20s | 967.95ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_read_only` | 261.79ms | 201.21ms | 0.8× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 264.94ms | 341.09ms | 1.3× | 1.0% | PASS |
| file_writes | `oltp_insert` | 26.56ms | 38.72ms | 1.5× | 1.6% | PASS |
| file_writes | `oltp_update_index` | 97.99ms | 141.40ms | 1.4× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 81.79ms | 92.68ms | 1.1× | 2.0% | PASS |
| file_writes | `oltp_delete_insert` | 82.34ms | 109.00ms | 1.3× | 1.4% | PASS |
| file_writes | `oltp_write_only` | 53.20ms | 66.85ms | 1.3× | 1.9% | PASS |
| file_writes | `types_delete_insert` | 51.31ms | 59.25ms | 1.2× | 1.9% | PASS |
| file_writes | `oltp_read_write` | 135.08ms | 167.51ms | 1.2× | 1.4% | PASS |
| ac_reads | `oltp_point_select` | 59.50ms | 58.05ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 23.93ms | 24.42ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_sum_range` | 21.03ms | 23.08ms | 1.1× | 1.7% | PASS |
| ac_reads | `oltp_order_range` | 4.01ms | 4.29ms | 1.1× | 1.5% | PASS |
| ac_reads | `oltp_distinct_range` | 5.17ms | 5.48ms | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 7.33ms | 8.36ms | 1.1× | 2.0% | PASS |
| ac_reads | `select_random_points` | 31.78ms | 33.53ms | 1.1× | 1.5% | PASS |
| ac_reads | `select_random_ranges` | 10.46ms | 10.75ms | 1.0× | 1.3% | PASS |
| ac_reads | `covering_index_scan` | 10.49ms | 13.08ms | 1.2× | 1.5% | PASS |
| ac_reads | `groupby_scan` | 37.16ms | 39.76ms | 1.1× | 0.8% | PASS |
| ac_reads | `index_join` | 9.64ms | 12.66ms | 1.3× | 1.7% | PASS |
| ac_reads | `index_join_scan` | 4.51ms | 6.60ms | 1.5× | 2.7% | PASS |
| ac_reads | `types_table_scan` | 1.06s | 873.24ms | 0.8× | 1.8% | PASS |
| ac_reads | `table_scan` | 1.25s | 975.40ms | 0.8× | 2.6% | PASS |
| ac_reads | `oltp_read_only` | 191.45ms | 201.52ms | 1.1× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.40ms | 33.75ms | 1.6× | 5.9% | PASS |
| ac_writes | `oltp_insert_ac` | 24.43ms | 48.74ms | 2.0× | 5.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.21ms | 64.73ms | 2.5× | 5.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.47ms | 42.90ms | 1.9× | 6.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.57ms | 53.48ms | 2.2× | 7.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.40ms | 50.88ms | 2.2× | 5.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.73ms | 41.74ms | 1.9× | 6.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.10ms | 60.93ms | 2.0× | 4.2% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 22s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 31.37ms | 38.00ms | 82.5% | 1.0% | PASS |
| `status_dirty_many_tables` | 35.05ms | 42.00ms | 83.5% | 0.9% | PASS |
| `diff_regular_working_one_table` | 29.97ms | 33.00ms | 90.8% | 0.9% | PASS |
| `diff_regular_working_many_tables` | 39.48ms | 50.00ms | 79.0% | 0.8% | PASS |
| `diff_stat_working_many_tables` | 39.40ms | 48.00ms | 82.1% | 0.7% | PASS |
| `diff_schema_working_many_tables` | 39.73ms | 48.00ms | 82.8% | 0.6% | PASS |
| `branch_list_many_branches` | 22.66ms | 25.00ms | 90.6% | 1.1% | PASS |
| `branch_create_delete` | 25.09ms | 27.00ms | 92.9% | 0.8% | PASS |
| `at_literal_deep_history` | 24.68ms | 28.00ms | 88.1% | 1.1% | PASS |
| `diff_literal_deep_history` | 24.54ms | 28.00ms | 87.6% | 0.9% | PASS |
| `history_literal_deep_history` | 25.72ms | 30.00ms | 85.7% | 0.9% | PASS |
| `checkout_branch_clean` | 31.19ms | 43.00ms | 72.5% | 0.5% | PASS |
| `merge_data_no_conflicts` | 27.59ms | 33.00ms | 83.6% | 0.9% | PASS |
| `merge_data_secondary_index` | 851.36ms | 944.00ms | 90.2% | 0.5% | PASS |
| `merge_schema_no_conflicts` | 21.70ms | 24.00ms | 90.4% | 1.2% | PASS |
| `merge_data_conflicts` | 31.00ms | 33.00ms | 93.9% | 1.4% | PASS |
| `merge_data_conflicts_with_resolve` | 31.81ms | 34.00ms | 93.6% | 1.1% | PASS |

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
| copy_fsync | candidate | 57.560 | 55.452–62.655 | 38.632 | 1737.32 | 107968301 |
| push_initial | candidate | 504.794 | 501.851–508.851 | 489.497 | 198.10 | 107956807 |
| clone_initial | candidate | 531.681 | 527.295–539.009 | 504.929 | 188.08 | 108475105 |
| push_noop | candidate | 0.652 | 0.615–0.714 | 0.349 | — | 0 |
| fetch_noop | candidate | 0.164 | 0.152–0.201 | 0.166 | — | 0 |
| push_incremental | candidate | 64.227 | 63.964–65.055 | 61.564 | 15.57 | 7909775 |
| fetch_incremental | candidate | 76.043 | 75.827–76.908 | 73.623 | 13.15 | 7910084 |
| pull_fast_forward | candidate | 77.303 | 76.990–77.623 | 74.399 | 12.94 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.29 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.26 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.71 | 0.075 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 41.71 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.71 | 10.743 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.71 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.71 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 2656.947 | 2638.267–2667.677 | 381.345 | 376.37 | 1087718066 |
| push_initial | candidate | 7130.272 | 7105.197–7246.079 | 4922.493 | 140.25 | 1079566310 |
| clone_initial | candidate | 5489.647 | 5485.371–5549.617 | 5164.708 | 182.16 | 1102407396 |
| push_noop | candidate | 0.894 | 0.873–0.924 | 0.348 | — | 0 |
| fetch_noop | candidate | 0.176 | 0.160–0.178 | 0.178 | — | 0 |
| push_incremental | candidate | 261.341 | 258.827–264.773 | 255.321 | 3.83 | 15806003 |
| fetch_incremental | candidate | 261.544 | 261.340–269.965 | 255.231 | 3.82 | 15806513 |
| pull_fast_forward | candidate | 263.822 | 257.306–266.331 | 256.166 | 3.79 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.59 | 2091.421 | 1087.622 | 263386 | 20541 |
| clone_initial | candidate | 131.79 | 2178.219 | 1133.868 | 284052 | 32259 |
| push_noop | candidate | 44.44 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.44 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.28 | 46.383 | 15.928 | 10028 | 313 |
| fetch_incremental | candidate | 50.46 | 61.963 | 15.928 | 13827 | 313 |
| pull_fast_forward | candidate | 50.46 | 61.966 | 16.978 | 13843 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
