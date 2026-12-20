# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-20 17:17 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/50643453464)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.10× | 1.2% | **PASS** |
| Writes | 1.63× | 1.0% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.82× | 1.0% | **PASS** |
| Writes | 1.09× | 5.9% | **PASS** |
| Autocommit writes | 2.38× | 14.1% | **FAIL** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.10× | 1.4% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.04× | 1.0% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.05× | 1.2% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.19× | 0.9% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.55× | 1.2% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.63× | 0.8% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.61× | 1.7% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.72× | 0.9% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.76× | 1.0% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.76× | 0.8% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.77× | 1.0% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 1.00× | 1.2% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 0.92× | 11.2% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 0.96× | 11.3% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.04× | 3.8% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.42× | 1.3% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 0.99× | 1.0% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 0.95× | 1.0% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 0.96× | 1.1% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.14× | 1.0% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.37× | 26.8% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.46× | 34.6% | **FAIL** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.57× | 10.4% | **FAIL** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.12× | 4.5% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.99ms | 22.61ms | 1.1× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 9.17ms | 9.41ms | 1.0× | 1.8% | PASS |
| mem_reads | `oltp_sum_range` | 7.98ms | 8.68ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 2.23ms | 2.37ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 3.08ms | 3.23ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.19ms | 4.15ms | 1.3× | 2.0% | PASS |
| mem_reads | `select_random_points` | 10.49ms | 9.41ms | 0.9× | 1.9% | PASS |
| mem_reads | `select_random_ranges` | 3.58ms | 3.65ms | 1.0× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 5.89ms | 7.61ms | 1.3× | 1.0% | PASS |
| mem_reads | `groupby_scan` | 25.14ms | 26.64ms | 1.1× | 0.8% | PASS |
| mem_reads | `index_join` | 4.52ms | 6.24ms | 1.4× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 2.63ms | 4.35ms | 1.7× | 1.7% | PASS |
| mem_reads | `types_table_scan` | 844.34ms | 649.05ms | 0.8× | 0.6% | PASS |
| mem_reads | `table_scan` | 962.13ms | 732.71ms | 0.8× | 1.2% | PASS |
| mem_reads | `oltp_read_only` | 81.60ms | 89.68ms | 1.1× | 1.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 141.06ms | 206.41ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 12.24ms | 20.15ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 41.18ms | 71.73ms | 1.7× | 1.3% | PASS |
| mem_writes | `oltp_update_non_index` | 28.97ms | 43.07ms | 1.5× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 36.37ms | 56.47ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 18.25ms | 33.64ms | 1.8× | 1.4% | PASS |
| mem_writes | `types_delete_insert` | 19.78ms | 23.46ms | 1.2× | 1.5% | PASS |
| mem_writes | `oltp_read_write` | 50.96ms | 74.54ms | 1.5× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 88.48ms | 38.73ms | 0.4× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 16.08ms | 11.01ms | 0.7× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 15.07ms | 10.39ms | 0.7× | 0.7% | PASS |
| file_reads | `oltp_order_range` | 3.02ms | 2.60ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 3.87ms | 3.43ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 10.42ms | 5.99ms | 0.6× | 1.0% | PASS |
| file_reads | `select_random_points` | 18.05ms | 11.17ms | 0.6× | 1.1% | PASS |
| file_reads | `select_random_ranges` | 10.84ms | 5.55ms | 0.5× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 13.36ms | 9.71ms | 0.7× | 0.7% | PASS |
| file_reads | `groupby_scan` | 25.95ms | 26.95ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 8.57ms | 7.66ms | 0.9× | 1.4% | PASS |
| file_reads | `index_join_scan` | 3.50ms | 4.66ms | 1.3× | 2.0% | PASS |
| file_reads | `types_table_scan` | 841.30ms | 650.27ms | 0.8× | 0.4% | PASS |
| file_reads | `table_scan` | 959.40ms | 729.19ms | 0.8× | 0.8% | PASS |
| file_reads | `oltp_read_only` | 182.55ms | 112.91ms | 0.6× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 203.07ms | 260.74ms | 1.3× | 6.1% | PASS |
| file_writes | `oltp_insert` | 28.30ms | 31.76ms | 1.1× | 5.7% | PASS |
| file_writes | `oltp_update_index` | 139.20ms | 129.02ms | 0.9× | 8.4% | PASS |
| file_writes | `oltp_update_non_index` | 117.80ms | 84.73ms | 0.7× | 9.6% | PASS |
| file_writes | `oltp_delete_insert` | 122.94ms | 103.78ms | 0.8× | 12.8% | PASS |
| file_writes | `oltp_write_only` | 111.51ms | 86.42ms | 0.8× | 44.5% | PASS |
| file_writes | `types_delete_insert` | 76.48ms | 58.20ms | 0.8× | 19.1% | PASS |
| file_writes | `oltp_read_write` | 132.04ms | 159.47ms | 1.2× | 19.4% | PASS |
| ac_reads | `oltp_point_select` | 41.95ms | 38.75ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 11.77ms | 11.21ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_sum_range` | 10.86ms | 10.70ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 2.63ms | 2.62ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.43ms | 3.45ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.84ms | 5.97ms | 1.0× | 1.0% | PASS |
| ac_reads | `select_random_points` | 13.41ms | 11.16ms | 0.8× | 1.0% | PASS |
| ac_reads | `select_random_ranges` | 6.23ms | 5.53ms | 0.9× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 8.75ms | 9.74ms | 1.1× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 25.57ms | 27.03ms | 1.1× | 1.0% | PASS |
| ac_reads | `index_join` | 6.33ms | 7.85ms | 1.2× | 1.3% | PASS |
| ac_reads | `index_join_scan` | 3.15ms | 4.82ms | 1.5× | 2.5% | PASS |
| ac_reads | `types_table_scan` | 948.05ms | 677.69ms | 0.7× | 1.5% | PASS |
| ac_reads | `table_scan` | 1.10s | 760.34ms | 0.7× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 122.15ms | 116.29ms | 1.0× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 18.43ms | 30.41ms | 1.6× | 30.7% | PASS |
| ac_writes | `oltp_insert_ac` | 19.71ms | 44.38ms | 2.3× | 13.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.55ms | 79.64ms | 2.9× | 34.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.56ms | 52.73ms | 2.4× | 40.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.72ms | 54.45ms | 2.5× | 20.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.02ms | 54.80ms | 2.6× | 14.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.28ms | 41.47ms | 2.3× | 23.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.02ms | 60.86ms | 2.3× | 44.0% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.32ms | 28.71ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_range_select` | 13.69ms | 12.23ms | 0.9× | 1.2% | PASS |
| mem_reads | `oltp_sum_range` | 12.32ms | 11.68ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_order_range` | 2.79ms | 2.72ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.64ms | 3.56ms | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_index_scan` | 3.19ms | 4.79ms | 1.5× | 1.2% | PASS |
| mem_reads | `select_random_points` | 17.80ms | 16.20ms | 0.9× | 1.0% | PASS |
| mem_reads | `select_random_ranges` | 5.36ms | 4.88ms | 0.9× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 6.00ms | 7.97ms | 1.3× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 28.74ms | 29.07ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 8.90ms | 7.40ms | 0.8× | 1.6% | PASS |
| mem_reads | `index_join_scan` | 3.11ms | 5.22ms | 1.7× | 1.7% | PASS |
| mem_reads | `types_table_scan` | 873.73ms | 726.50ms | 0.8× | 0.5% | PASS |
| mem_reads | `table_scan` | 988.81ms | 799.38ms | 0.8× | 0.4% | PASS |
| mem_reads | `oltp_read_only` | 109.83ms | 107.06ms | 1.0× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 193.31ms | 255.82ms | 1.3× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 14.43ms | 29.41ms | 2.0× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 53.48ms | 103.52ms | 1.9× | 0.8% | PASS |
| mem_writes | `oltp_update_non_index` | 40.53ms | 64.94ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_delete_insert` | 45.37ms | 76.66ms | 1.7× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 23.57ms | 45.18ms | 1.9× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 31.71ms | 37.55ms | 1.2× | 1.2% | PASS |
| mem_writes | `oltp_read_write` | 75.93ms | 102.31ms | 1.3× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 98.78ms | 45.21ms | 0.5× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 21.44ms | 13.89ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_sum_range` | 20.05ms | 13.53ms | 0.7× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 3.67ms | 2.99ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_distinct_range` | 4.49ms | 3.81ms | 0.8× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 10.50ms | 6.83ms | 0.7× | 0.9% | PASS |
| file_reads | `select_random_points` | 25.75ms | 18.21ms | 0.7× | 1.0% | PASS |
| file_reads | `select_random_ranges` | 12.79ms | 6.74ms | 0.5× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 13.43ms | 10.05ms | 0.7× | 0.8% | PASS |
| file_reads | `groupby_scan` | 29.66ms | 29.42ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 13.17ms | 9.12ms | 0.7× | 1.1% | PASS |
| file_reads | `index_join_scan` | 4.06ms | 5.58ms | 1.4× | 1.7% | PASS |
| file_reads | `types_table_scan` | 877.90ms | 728.40ms | 0.8× | 0.6% | PASS |
| file_reads | `table_scan` | 1.00s | 800.72ms | 0.8× | 0.7% | PASS |
| file_reads | `oltp_read_only` | 212.21ms | 130.73ms | 0.6× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 300.45ms | 343.78ms | 1.1× | 8.8% | PASS |
| file_writes | `oltp_insert` | 33.81ms | 52.66ms | 1.6× | 7.0% | PASS |
| file_writes | `oltp_update_index` | 189.74ms | 208.80ms | 1.1× | 15.2% | PASS |
| file_writes | `oltp_update_non_index` | 155.29ms | 129.90ms | 0.8× | 5.3% | PASS |
| file_writes | `oltp_delete_insert` | 197.88ms | 150.48ms | 0.8× | 9.6% | PASS |
| file_writes | `oltp_write_only` | 136.91ms | 105.39ms | 0.8× | 14.2% | PASS |
| file_writes | `types_delete_insert` | 159.41ms | 88.75ms | 0.6× | 13.1% | PASS |
| file_writes | `oltp_read_write` | 201.14ms | 168.54ms | 0.8× | 14.5% | PASS |
| ac_reads | `oltp_point_select` | 52.22ms | 45.54ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 17.36ms | 14.14ms | 0.8× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 15.73ms | 13.69ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_order_range` | 3.32ms | 3.03ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 4.13ms | 3.85ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 6.02ms | 6.92ms | 1.2× | 0.9% | PASS |
| ac_reads | `select_random_points` | 21.42ms | 18.40ms | 0.9× | 1.4% | PASS |
| ac_reads | `select_random_ranges` | 8.32ms | 6.79ms | 0.8× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 8.81ms | 10.08ms | 1.1× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 29.45ms | 29.50ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 11.12ms | 9.12ms | 0.8× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.65ms | 5.57ms | 1.5× | 1.2% | PASS |
| ac_reads | `types_table_scan` | 879.99ms | 730.00ms | 0.8× | 0.4% | PASS |
| ac_reads | `table_scan` | 1.00s | 800.58ms | 0.8× | 0.7% | PASS |
| ac_reads | `oltp_read_only` | 144.77ms | 131.15ms | 0.9× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.55ms | 31.15ms | 1.5× | 26.8% | PASS |
| ac_writes | `oltp_insert_ac` | 23.60ms | 54.66ms | 2.3× | 40.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.96ms | 90.20ms | 3.6× | 29.3% | FAIL |
| ac_writes | `oltp_update_non_index_ac` | 18.63ms | 42.51ms | 2.3× | 19.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.22ms | 63.75ms | 2.5× | 47.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.54ms | 61.63ms | 2.4× | 38.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.16ms | 53.23ms | 2.6× | 60.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.73ms | 73.44ms | 2.5× | 31.1% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.40ms | 27.98ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 13.15ms | 11.82ms | 0.9× | 1.6% | PASS |
| mem_reads | `oltp_sum_range` | 11.93ms | 11.40ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 2.73ms | 2.77ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.60ms | 3.61ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.24ms | 4.89ms | 1.5× | 1.6% | PASS |
| mem_reads | `select_random_points` | 16.92ms | 15.62ms | 0.9× | 1.9% | PASS |
| mem_reads | `select_random_ranges` | 5.21ms | 4.77ms | 0.9× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 6.00ms | 7.93ms | 1.3× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 28.43ms | 28.79ms | 1.0× | 0.9% | PASS |
| mem_reads | `index_join` | 8.72ms | 7.91ms | 0.9× | 2.6% | PASS |
| mem_reads | `index_join_scan` | 3.11ms | 5.30ms | 1.7× | 1.8% | PASS |
| mem_reads | `types_table_scan` | 871.49ms | 733.35ms | 0.8× | 1.1% | PASS |
| mem_reads | `table_scan` | 975.56ms | 798.60ms | 0.8× | 1.1% | PASS |
| mem_reads | `oltp_read_only` | 115.22ms | 110.65ms | 1.0× | 1.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 189.36ms | 256.49ms | 1.4× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 14.81ms | 30.02ms | 2.0× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 54.84ms | 104.62ms | 1.9× | 3.0% | PASS |
| mem_writes | `oltp_update_non_index` | 42.27ms | 64.19ms | 1.5× | 2.0% | PASS |
| mem_writes | `oltp_delete_insert` | 45.66ms | 77.89ms | 1.7× | 2.0% | PASS |
| mem_writes | `oltp_write_only` | 24.18ms | 46.22ms | 1.9× | 1.3% | PASS |
| mem_writes | `types_delete_insert` | 31.99ms | 37.78ms | 1.2× | 1.6% | PASS |
| mem_writes | `oltp_read_write` | 82.43ms | 105.91ms | 1.3× | 1.8% | PASS |
| file_reads | `oltp_point_select` | 100.44ms | 45.66ms | 0.5× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 21.71ms | 13.96ms | 0.6× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 19.61ms | 13.30ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 3.59ms | 3.10ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 4.40ms | 3.93ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 10.49ms | 6.83ms | 0.7× | 0.8% | PASS |
| file_reads | `select_random_points` | 24.83ms | 17.61ms | 0.7× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 12.62ms | 6.62ms | 0.5× | 0.7% | PASS |
| file_reads | `covering_index_scan` | 13.42ms | 9.98ms | 0.7× | 0.6% | PASS |
| file_reads | `groupby_scan` | 29.43ms | 29.09ms | 1.0× | 0.8% | PASS |
| file_reads | `index_join` | 12.82ms | 9.13ms | 0.7× | 1.1% | PASS |
| file_reads | `index_join_scan` | 3.98ms | 5.50ms | 1.4× | 1.4% | PASS |
| file_reads | `types_table_scan` | 866.34ms | 730.00ms | 0.8× | 0.7% | PASS |
| file_reads | `table_scan` | 979.90ms | 796.39ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_read_only` | 209.22ms | 131.76ms | 0.6× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 261.86ms | 327.49ms | 1.3× | 4.7% | PASS |
| file_writes | `oltp_insert` | 29.20ms | 53.87ms | 1.8× | 5.1% | PASS |
| file_writes | `oltp_update_index` | 169.95ms | 188.89ms | 1.1× | 2.8% | PASS |
| file_writes | `oltp_update_non_index` | 143.48ms | 126.55ms | 0.9× | 2.1% | PASS |
| file_writes | `oltp_delete_insert` | 166.97ms | 146.35ms | 0.9× | 2.1% | PASS |
| file_writes | `oltp_write_only` | 120.87ms | 102.82ms | 0.9× | 1.3% | PASS |
| file_writes | `types_delete_insert` | 128.65ms | 80.28ms | 0.6× | 8.0% | PASS |
| file_writes | `oltp_read_write` | 199.33ms | 162.57ms | 0.8× | 11.3% | PASS |
| ac_reads | `oltp_point_select` | 51.24ms | 44.76ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 16.41ms | 13.88ms | 0.8× | 0.9% | PASS |
| ac_reads | `oltp_sum_range` | 15.49ms | 13.49ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_order_range` | 3.21ms | 3.11ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.01ms | 3.93ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_index_scan` | 5.95ms | 6.80ms | 1.1× | 0.9% | PASS |
| ac_reads | `select_random_points` | 20.47ms | 17.76ms | 0.9× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 8.04ms | 6.64ms | 0.8× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 8.78ms | 10.01ms | 1.1× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 29.06ms | 29.27ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 10.69ms | 9.27ms | 0.9× | 1.1% | PASS |
| ac_reads | `index_join_scan` | 3.61ms | 5.50ms | 1.5× | 1.6% | PASS |
| ac_reads | `types_table_scan` | 882.32ms | 733.37ms | 0.8× | 1.2% | PASS |
| ac_reads | `table_scan` | 1.08s | 829.50ms | 0.8× | 1.7% | PASS |
| ac_reads | `oltp_read_only` | 146.04ms | 134.32ms | 0.9× | 2.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 18.96ms | 28.98ms | 1.5× | 7.7% | PASS |
| ac_writes | `oltp_insert_ac` | 20.59ms | 55.29ms | 2.7× | 8.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.07ms | 76.56ms | 3.6× | 6.2% | FAIL |
| ac_writes | `oltp_update_non_index_ac` | 18.19ms | 42.92ms | 2.4× | 12.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.31ms | 59.49ms | 2.8× | 16.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.17ms | 62.60ms | 3.0× | 11.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.29ms | 42.45ms | 2.2× | 9.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.48ms | 67.97ms | 2.5× | 13.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 31.75ms | 36.61ms | 1.2× | 0.8% | PASS |
| mem_reads | `oltp_range_select` | 17.74ms | 19.85ms | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_sum_range` | 16.58ms | 18.26ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 3.24ms | 3.52ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 4.09ms | 4.44ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 4.15ms | 5.91ms | 1.4× | 1.2% | PASS |
| mem_reads | `select_random_points` | 26.47ms | 28.93ms | 1.1× | 1.0% | PASS |
| mem_reads | `select_random_ranges` | 6.75ms | 7.98ms | 1.2× | 0.9% | PASS |
| mem_reads | `covering_index_scan` | 6.61ms | 9.66ms | 1.5× | 1.4% | PASS |
| mem_reads | `groupby_scan` | 33.20ms | 34.40ms | 1.0× | 0.3% | PASS |
| mem_reads | `index_join` | 7.07ms | 11.03ms | 1.6× | 1.2% | PASS |
| mem_reads | `index_join_scan` | 3.41ms | 6.02ms | 1.8× | 1.8% | PASS |
| mem_reads | `types_table_scan` | 1.02s | 857.87ms | 0.8× | 0.3% | PASS |
| mem_reads | `table_scan` | 1.21s | 976.29ms | 0.8× | 0.3% | PASS |
| mem_reads | `oltp_read_only` | 140.16ms | 155.59ms | 1.1× | 0.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 217.92ms | 290.36ms | 1.3× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 17.05ms | 31.42ms | 1.8× | 0.5% | PASS |
| mem_writes | `oltp_update_index` | 61.94ms | 121.13ms | 2.0× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 46.17ms | 75.00ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 45.03ms | 87.07ms | 1.9× | 1.0% | PASS |
| mem_writes | `oltp_write_only` | 24.26ms | 50.18ms | 2.1× | 0.8% | PASS |
| mem_writes | `types_delete_insert` | 28.77ms | 44.64ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_read_write` | 94.59ms | 138.24ms | 1.5× | 0.8% | PASS |
| file_reads | `oltp_point_select` | 61.18ms | 44.40ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 21.12ms | 21.06ms | 1.0× | 1.0% | PASS |
| file_reads | `oltp_sum_range` | 20.16ms | 19.47ms | 1.0× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 3.69ms | 3.78ms | 1.0× | 1.9% | PASS |
| file_reads | `oltp_distinct_range` | 4.60ms | 4.75ms | 1.0× | 2.1% | PASS |
| file_reads | `oltp_index_scan` | 7.56ms | 6.85ms | 0.9× | 1.4% | PASS |
| file_reads | `select_random_points` | 30.46ms | 30.38ms | 1.0× | 0.9% | PASS |
| file_reads | `select_random_ranges` | 10.17ms | 9.20ms | 0.9× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 10.14ms | 10.71ms | 1.1× | 1.6% | PASS |
| file_reads | `groupby_scan` | 33.78ms | 34.66ms | 1.0× | 0.5% | PASS |
| file_reads | `index_join` | 9.19ms | 11.53ms | 1.3× | 1.3% | PASS |
| file_reads | `index_join_scan` | 3.89ms | 6.07ms | 1.6× | 1.3% | PASS |
| file_reads | `types_table_scan` | 999.23ms | 842.91ms | 0.8× | 0.9% | PASS |
| file_reads | `table_scan` | 1.22s | 974.49ms | 0.8× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 184.56ms | 168.34ms | 0.9× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 232.74ms | 301.33ms | 1.3× | 0.6% | PASS |
| file_writes | `oltp_insert` | 22.35ms | 34.87ms | 1.6× | 1.2% | PASS |
| file_writes | `oltp_update_index` | 81.53ms | 130.60ms | 1.6× | 1.4% | PASS |
| file_writes | `oltp_update_non_index` | 63.21ms | 80.74ms | 1.3× | 1.4% | PASS |
| file_writes | `oltp_delete_insert` | 62.99ms | 95.60ms | 1.5× | 1.3% | PASS |
| file_writes | `oltp_write_only` | 39.15ms | 59.43ms | 1.5× | 1.3% | PASS |
| file_writes | `types_delete_insert` | 40.17ms | 52.48ms | 1.3× | 1.3% | PASS |
| file_writes | `oltp_read_write` | 111.22ms | 148.55ms | 1.3× | 1.1% | PASS |
| ac_reads | `oltp_point_select` | 41.20ms | 44.49ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 18.91ms | 21.00ms | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_sum_range` | 17.81ms | 19.53ms | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_order_range` | 3.45ms | 3.75ms | 1.1× | 2.2% | PASS |
| ac_reads | `oltp_distinct_range` | 4.32ms | 4.72ms | 1.1× | 2.2% | PASS |
| ac_reads | `oltp_index_scan` | 5.52ms | 6.85ms | 1.2× | 1.7% | PASS |
| ac_reads | `select_random_points` | 27.95ms | 30.61ms | 1.1× | 1.0% | PASS |
| ac_reads | `select_random_ranges` | 8.01ms | 9.22ms | 1.2× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 7.95ms | 10.78ms | 1.4× | 1.5% | PASS |
| ac_reads | `groupby_scan` | 33.56ms | 34.79ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 8.10ms | 11.66ms | 1.4× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 3.67ms | 6.11ms | 1.7× | 1.7% | PASS |
| ac_reads | `types_table_scan` | 1.00s | 844.87ms | 0.8× | 0.5% | PASS |
| ac_reads | `table_scan` | 1.22s | 977.60ms | 0.8× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 155.69ms | 169.11ms | 1.1× | 0.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 15.87ms | 23.26ms | 1.5× | 4.6% | PASS |
| ac_writes | `oltp_insert_ac` | 16.85ms | 38.52ms | 2.3× | 5.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 19.65ms | 50.31ms | 2.6× | 3.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 16.99ms | 31.41ms | 1.8× | 3.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 17.55ms | 41.66ms | 2.4× | 3.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 17.67ms | 40.36ms | 2.3× | 4.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 16.66ms | 32.53ms | 2.0× | 5.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 22.32ms | 48.69ms | 2.2× | 5.1% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 47s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 22.60ms | 38.00ms | 59.5% | 1.0% | PASS |
| `status_dirty_many_tables` | 24.98ms | 42.00ms | 59.5% | 0.9% | PASS |
| `diff_regular_working_one_table` | 21.28ms | 33.00ms | 64.5% | 1.1% | PASS |
| `diff_regular_working_many_tables` | 27.58ms | 50.00ms | 55.2% | 1.0% | PASS |
| `diff_stat_working_many_tables` | 27.56ms | 48.00ms | 57.4% | 0.8% | PASS |
| `diff_schema_working_many_tables` | 28.43ms | 48.00ms | 59.2% | 0.9% | PASS |
| `branch_list_many_branches` | 15.86ms | 25.00ms | 63.4% | 0.9% | PASS |
| `branch_create_delete` | 16.80ms | 27.00ms | 62.2% | 1.5% | PASS |
| `at_literal_deep_history` | 16.59ms | 28.00ms | 59.2% | 1.2% | PASS |
| `diff_literal_deep_history` | 16.55ms | 28.00ms | 59.1% | 1.4% | PASS |
| `history_literal_deep_history` | 17.16ms | 30.00ms | 57.2% | 1.0% | PASS |
| `checkout_branch_clean` | 21.83ms | 43.00ms | 50.8% | 1.0% | PASS |
| `merge_data_no_conflicts` | 18.04ms | 33.00ms | 54.7% | 0.9% | PASS |
| `merge_data_secondary_index` | 602.87ms | 944.00ms | 63.9% | 1.3% | PASS |
| `merge_schema_no_conflicts` | 14.45ms | 24.00ms | 60.2% | 0.9% | PASS |
| `merge_data_conflicts` | 20.15ms | 33.00ms | 61.0% | 0.8% | PASS |
| `merge_data_conflicts_with_resolve` | 20.98ms | 34.00ms | 61.7% | 1.0% | PASS |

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
| copy_fsync | candidate | 52.429 | 46.156–65.415 | 47.345 | 1907.34 | 107968301 |
| push_initial | candidate | 300.403 | 295.751–303.815 | 299.140 | 332.89 | 107956807 |
| clone_initial | candidate | 334.393 | 327.582–339.647 | 323.528 | 299.05 | 108475105 |
| push_noop | candidate | 0.356 | 0.301–0.367 | 0.189 | — | 0 |
| fetch_noop | candidate | 0.084 | 0.080–0.106 | 0.086 | — | 0 |
| push_incremental | candidate | 42.316 | 41.414–44.923 | 41.213 | 23.63 | 7909775 |
| fetch_incremental | candidate | 49.278 | 48.850–49.882 | 48.174 | 20.29 | 7910084 |
| pull_fast_forward | candidate | 50.159 | 49.095–50.731 | 48.458 | 19.94 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.55 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.59 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.68 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.68 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.68 | 10.741 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.68 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.68 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 4143.374 | 3227.525–4148.306 | 548.011 | 241.35 | 1087718066 |
| push_initial | candidate | 5883.559 | 5872.682–6755.211 | 3293.938 | 169.97 | 1079566310 |
| clone_initial | candidate | 4678.685 | 4348.412–4890.167 | 3382.992 | 213.74 | 1102407396 |
| push_noop | candidate | 0.443 | 0.427–0.457 | 0.214 | — | 0 |
| fetch_noop | candidate | 0.075 | 0.074–0.102 | 0.077 | — | 0 |
| push_incremental | candidate | 186.049 | 184.727–186.545 | 184.071 | 5.37 | 15806003 |
| fetch_incremental | candidate | 190.754 | 189.045–194.787 | 187.942 | 5.24 | 15806513 |
| pull_fast_forward | candidate | 186.936 | 186.623–190.397 | 183.771 | 5.35 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.71 | 2092.011 | 1087.622 | 263530 | 20541 |
| clone_initial | candidate | 131.75 | 2178.809 | 1133.868 | 284196 | 32259 |
| push_noop | candidate | 44.17 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.17 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.47 | 46.608 | 15.928 | 10083 | 313 |
| fetch_incremental | candidate | 50.66 | 62.188 | 15.928 | 13882 | 313 |
| pull_fast_forward | candidate | 50.52 | 62.191 | 16.978 | 13898 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
