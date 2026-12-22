# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-22 18:53 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/51117886156)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.10× | 0.9% | **PASS** |
| Writes | 1.64× | 0.9% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.89× | 0.9% | **PASS** |
| Writes | 1.19× | 2.2% | **PASS** |
| Autocommit writes | 2.05× | 2.7% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.12× | 1.2% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.04× | 0.9% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.08× | 0.9% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.13× | 1.0% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.59× | 1.0% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.67× | 0.6% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.67× | 1.0% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.61× | 1.0% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.91× | 1.4% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.76× | 0.8% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.92× | 0.9% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.97× | 1.3% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.01× | 2.9% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 0.96× | 2.7% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.41× | 2.0% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.37× | 2.1% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.08× | 1.5% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 0.96× | 0.8% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.04× | 1.5% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.09× | 0.9% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 1.51× | 3.6% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.51× | 5.6% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.10× | 1.6% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.08× | 1.8% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 17.98ms | 20.06ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_range_select` | 8.16ms | 9.57ms | 1.2× | 2.1% | PASS |
| mem_reads | `oltp_sum_range` | 7.17ms | 8.51ms | 1.2× | 2.6% | PASS |
| mem_reads | `oltp_order_range` | 2.06ms | 2.29ms | 1.1× | 1.7% | PASS |
| mem_reads | `oltp_distinct_range` | 2.79ms | 3.15ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.86ms | 3.45ms | 1.2× | 1.0% | PASS |
| mem_reads | `select_random_points` | 9.65ms | 8.51ms | 0.9× | 2.8% | PASS |
| mem_reads | `select_random_ranges` | 3.16ms | 3.33ms | 1.1× | 2.9% | PASS |
| mem_reads | `covering_index_scan` | 5.43ms | 7.61ms | 1.4× | 0.8% | PASS |
| mem_reads | `groupby_scan` | 24.56ms | 25.77ms | 1.0× | 0.8% | PASS |
| mem_reads | `index_join` | 4.16ms | 5.85ms | 1.4× | 1.5% | PASS |
| mem_reads | `index_join_scan` | 2.13ms | 3.43ms | 1.6× | 1.2% | PASS |
| mem_reads | `types_table_scan` | 823.61ms | 580.47ms | 0.7× | 0.3% | PASS |
| mem_reads | `table_scan` | 925.63ms | 660.52ms | 0.7× | 0.4% | PASS |
| mem_reads | `oltp_read_only` | 78.78ms | 89.77ms | 1.1× | 0.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 121.68ms | 181.59ms | 1.5× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 10.81ms | 17.70ms | 1.6× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 35.38ms | 63.53ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_update_non_index` | 23.95ms | 37.99ms | 1.6× | 1.7% | PASS |
| mem_writes | `oltp_delete_insert` | 31.71ms | 49.70ms | 1.6× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 15.41ms | 29.34ms | 1.9× | 2.2% | PASS |
| mem_writes | `types_delete_insert` | 17.56ms | 21.61ms | 1.2× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 47.34ms | 69.99ms | 1.5× | 1.4% | PASS |
| file_reads | `oltp_point_select` | 42.10ms | 25.09ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 10.50ms | 10.28ms | 1.0× | 2.1% | PASS |
| file_reads | `oltp_sum_range` | 9.34ms | 9.12ms | 1.0× | 2.8% | PASS |
| file_reads | `oltp_order_range` | 2.44ms | 2.44ms | 1.0× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 3.20ms | 3.29ms | 1.0× | 1.6% | PASS |
| file_reads | `oltp_index_scan` | 5.39ms | 4.12ms | 0.8× | 1.8% | PASS |
| file_reads | `select_random_points` | 12.66ms | 9.47ms | 0.7× | 3.1% | PASS |
| file_reads | `select_random_ranges` | 5.80ms | 4.01ms | 0.7× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 8.10ms | 8.30ms | 1.0× | 0.9% | PASS |
| file_reads | `groupby_scan` | 25.05ms | 25.95ms | 1.0× | 0.8% | PASS |
| file_reads | `index_join` | 5.67ms | 6.30ms | 1.1× | 1.1% | PASS |
| file_reads | `index_join_scan` | 2.52ms | 3.67ms | 1.5× | 2.4% | PASS |
| file_reads | `types_table_scan` | 824.81ms | 582.98ms | 0.7× | 0.3% | PASS |
| file_reads | `table_scan` | 926.44ms | 661.30ms | 0.7× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 114.22ms | 97.90ms | 0.9× | 0.4% | PASS |
| file_writes | `oltp_bulk_insert` | 160.20ms | 229.67ms | 1.4× | 1.8% | PASS |
| file_writes | `oltp_insert` | 19.86ms | 28.16ms | 1.4× | 1.2% | PASS |
| file_writes | `oltp_update_index` | 123.75ms | 118.19ms | 1.0× | 3.4% | PASS |
| file_writes | `oltp_update_non_index` | 97.17ms | 79.28ms | 0.8× | 3.2% | PASS |
| file_writes | `oltp_delete_insert` | 103.62ms | 89.94ms | 0.9× | 8.7% | PASS |
| file_writes | `oltp_write_only` | 75.63ms | 65.11ms | 0.9× | 2.7% | PASS |
| file_writes | `types_delete_insert` | 60.34ms | 45.06ms | 0.7× | 9.5% | PASS |
| file_writes | `oltp_read_write` | 110.75ms | 106.52ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_point_select` | 25.41ms | 25.10ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 8.47ms | 10.21ms | 1.2× | 2.7% | PASS |
| ac_reads | `oltp_sum_range` | 7.62ms | 9.00ms | 1.2× | 3.0% | PASS |
| ac_reads | `oltp_order_range` | 2.26ms | 2.44ms | 1.1× | 2.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.02ms | 3.29ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 3.82ms | 4.21ms | 1.1× | 2.0% | PASS |
| ac_reads | `select_random_points` | 11.34ms | 9.98ms | 0.9× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 4.16ms | 4.03ms | 1.0× | 2.1% | PASS |
| ac_reads | `covering_index_scan` | 6.35ms | 8.31ms | 1.3× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 24.97ms | 26.07ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 5.07ms | 6.65ms | 1.3× | 1.5% | PASS |
| ac_reads | `index_join_scan` | 2.64ms | 4.26ms | 1.6× | 1.9% | PASS |
| ac_reads | `types_table_scan` | 825.28ms | 582.94ms | 0.7× | 0.3% | PASS |
| ac_reads | `table_scan` | 927.24ms | 660.30ms | 0.7× | 0.3% | PASS |
| ac_reads | `oltp_read_only` | 91.25ms | 98.49ms | 1.1× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.13ms | 28.46ms | 1.2× | 4.4% | PASS |
| ac_writes | `oltp_insert_ac` | 24.83ms | 36.00ms | 1.4× | 3.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.27ms | 48.66ms | 1.9× | 2.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.50ms | 31.89ms | 1.4× | 3.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.56ms | 38.48ms | 1.6× | 2.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.53ms | 38.14ms | 1.6× | 3.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.33ms | 32.37ms | 1.4× | 3.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.77ms | 42.02ms | 1.6× | 3.7% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.14ms | 28.57ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 13.38ms | 12.16ms | 0.9× | 0.8% | PASS |
| mem_reads | `oltp_sum_range` | 12.05ms | 11.60ms | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_order_range` | 2.75ms | 2.70ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.61ms | 3.53ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.18ms | 4.71ms | 1.5× | 0.9% | PASS |
| mem_reads | `select_random_points` | 17.53ms | 16.30ms | 0.9× | 0.9% | PASS |
| mem_reads | `select_random_ranges` | 5.35ms | 4.87ms | 0.9× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 5.98ms | 7.91ms | 1.3× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 28.60ms | 29.02ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 8.67ms | 7.33ms | 0.8× | 0.8% | PASS |
| mem_reads | `index_join_scan` | 3.08ms | 5.26ms | 1.7× | 1.0% | PASS |
| mem_reads | `types_table_scan` | 875.47ms | 726.25ms | 0.8× | 0.4% | PASS |
| mem_reads | `table_scan` | 987.41ms | 796.27ms | 0.8× | 0.3% | PASS |
| mem_reads | `oltp_read_only` | 108.30ms | 107.19ms | 1.0× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 190.87ms | 256.34ms | 1.3× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 14.30ms | 29.23ms | 2.0× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 51.98ms | 103.55ms | 2.0× | 0.6% | PASS |
| mem_writes | `oltp_update_non_index` | 39.14ms | 65.29ms | 1.7× | 0.5% | PASS |
| mem_writes | `oltp_delete_insert` | 43.73ms | 76.25ms | 1.7× | 0.7% | PASS |
| mem_writes | `oltp_write_only` | 22.80ms | 44.92ms | 2.0× | 0.5% | PASS |
| mem_writes | `types_delete_insert` | 30.71ms | 37.16ms | 1.2× | 0.6% | PASS |
| mem_writes | `oltp_read_write` | 73.57ms | 102.24ms | 1.4× | 0.6% | PASS |
| file_reads | `oltp_point_select` | 98.55ms | 45.48ms | 0.5× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 21.03ms | 13.98ms | 0.7× | 0.7% | PASS |
| file_reads | `oltp_sum_range` | 19.62ms | 13.38ms | 0.7× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 3.60ms | 2.99ms | 0.8× | 0.7% | PASS |
| file_reads | `oltp_distinct_range` | 4.44ms | 3.79ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 10.45ms | 6.85ms | 0.7× | 0.8% | PASS |
| file_reads | `select_random_points` | 25.45ms | 18.13ms | 0.7× | 1.0% | PASS |
| file_reads | `select_random_ranges` | 12.68ms | 6.73ms | 0.5× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 13.35ms | 10.06ms | 0.8× | 0.6% | PASS |
| file_reads | `groupby_scan` | 29.55ms | 29.32ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 13.05ms | 8.95ms | 0.7× | 0.9% | PASS |
| file_reads | `index_join_scan` | 3.98ms | 5.47ms | 1.4× | 1.0% | PASS |
| file_reads | `types_table_scan` | 882.91ms | 727.33ms | 0.8× | 0.4% | PASS |
| file_reads | `table_scan` | 993.84ms | 796.51ms | 0.8× | 0.5% | PASS |
| file_reads | `oltp_read_only` | 210.47ms | 131.16ms | 0.6× | 0.5% | PASS |
| file_writes | `oltp_bulk_insert` | 276.07ms | 331.69ms | 1.2× | 2.6% | PASS |
| file_writes | `oltp_insert` | 33.70ms | 50.63ms | 1.5× | 3.2% | PASS |
| file_writes | `oltp_update_index` | 177.59ms | 188.66ms | 1.1× | 2.4% | PASS |
| file_writes | `oltp_update_non_index` | 151.26ms | 127.67ms | 0.8× | 2.8% | PASS |
| file_writes | `oltp_delete_insert` | 188.20ms | 148.27ms | 0.8× | 2.3% | PASS |
| file_writes | `oltp_write_only` | 125.20ms | 102.05ms | 0.8× | 3.7% | PASS |
| file_writes | `types_delete_insert` | 149.73ms | 85.35ms | 0.6× | 3.4% | PASS |
| file_writes | `oltp_read_write` | 177.20ms | 159.22ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_point_select` | 51.62ms | 45.33ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 16.46ms | 14.01ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_sum_range` | 15.05ms | 13.36ms | 0.9× | 0.6% | PASS |
| ac_reads | `oltp_order_range` | 3.19ms | 2.99ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 3.99ms | 3.81ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.92ms | 6.87ms | 1.2× | 0.8% | PASS |
| ac_reads | `select_random_points` | 20.77ms | 18.20ms | 0.9× | 0.9% | PASS |
| ac_reads | `select_random_ranges` | 8.10ms | 6.78ms | 0.8× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 8.73ms | 10.04ms | 1.1× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 29.24ms | 29.28ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 10.85ms | 9.02ms | 0.8× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.59ms | 5.48ms | 1.5× | 1.0% | PASS |
| ac_reads | `types_table_scan` | 881.65ms | 727.65ms | 0.8× | 0.5% | PASS |
| ac_reads | `table_scan` | 993.87ms | 798.05ms | 0.8× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 142.48ms | 131.58ms | 0.9× | 0.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.28ms | 27.11ms | 1.6× | 3.4% | PASS |
| ac_writes | `oltp_insert_ac` | 19.59ms | 40.95ms | 2.1× | 5.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.36ms | 71.45ms | 3.5× | 5.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 16.38ms | 39.15ms | 2.4× | 5.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 19.28ms | 56.70ms | 2.9× | 7.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 18.86ms | 53.42ms | 2.8× | 4.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 17.37ms | 38.46ms | 2.2× | 7.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.83ms | 64.17ms | 2.6× | 8.1% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.35ms | 23.96ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_range_select` | 11.38ms | 11.12ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 11.50ms | 10.73ms | 0.9× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 2.40ms | 2.44ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.06ms | 3.16ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 2.90ms | 4.62ms | 1.6× | 0.8% | PASS |
| mem_reads | `select_random_points` | 17.45ms | 16.35ms | 0.9× | 1.1% | PASS |
| mem_reads | `select_random_ranges` | 4.69ms | 4.46ms | 1.0× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 4.82ms | 7.08ms | 1.5× | 0.5% | PASS |
| mem_reads | `groupby_scan` | 23.39ms | 24.24ms | 1.0× | 0.3% | PASS |
| mem_reads | `index_join` | 9.41ms | 8.06ms | 0.9× | 0.9% | PASS |
| mem_reads | `index_join_scan` | 2.73ms | 5.32ms | 1.9× | 1.8% | PASS |
| mem_reads | `types_table_scan` | 768.94ms | 582.26ms | 0.8× | 0.3% | PASS |
| mem_reads | `table_scan` | 875.49ms | 644.19ms | 0.7× | 0.9% | PASS |
| mem_reads | `oltp_read_only` | 92.29ms | 94.32ms | 1.0× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 145.96ms | 196.62ms | 1.3× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 11.81ms | 23.76ms | 2.0× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 45.24ms | 89.10ms | 2.0× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 33.38ms | 54.67ms | 1.6× | 1.3% | PASS |
| mem_writes | `oltp_delete_insert` | 37.81ms | 68.29ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_write_only` | 19.93ms | 39.13ms | 2.0× | 1.2% | PASS |
| mem_writes | `types_delete_insert` | 26.62ms | 33.06ms | 1.2× | 0.9% | PASS |
| mem_writes | `oltp_read_write` | 65.22ms | 90.86ms | 1.4× | 1.0% | PASS |
| file_reads | `oltp_point_select` | 46.57ms | 29.04ms | 0.6× | 0.5% | PASS |
| file_reads | `oltp_range_select` | 13.54ms | 11.71ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_sum_range` | 13.35ms | 11.22ms | 0.8× | 0.8% | PASS |
| file_reads | `oltp_order_range` | 2.65ms | 2.50ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 3.29ms | 3.22ms | 1.0× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 5.09ms | 5.01ms | 1.0× | 1.3% | PASS |
| file_reads | `select_random_points` | 19.92ms | 16.57ms | 0.8× | 1.0% | PASS |
| file_reads | `select_random_ranges` | 6.93ms | 4.91ms | 0.7× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 7.08ms | 7.61ms | 1.1× | 0.8% | PASS |
| file_reads | `groupby_scan` | 23.40ms | 24.15ms | 1.0× | 0.5% | PASS |
| file_reads | `index_join` | 10.41ms | 8.13ms | 0.8× | 1.6% | PASS |
| file_reads | `index_join_scan` | 3.04ms | 5.52ms | 1.8× | 2.6% | PASS |
| file_reads | `types_table_scan` | 769.81ms | 584.16ms | 0.8× | 0.3% | PASS |
| file_reads | `table_scan` | 874.04ms | 645.76ms | 0.7× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 120.34ms | 99.56ms | 0.8× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 156.47ms | 203.84ms | 1.3× | 1.2% | PASS |
| file_writes | `oltp_insert` | 15.07ms | 27.55ms | 1.8× | 2.2% | PASS |
| file_writes | `oltp_update_index` | 59.70ms | 100.87ms | 1.7× | 2.0% | PASS |
| file_writes | `oltp_update_non_index` | 45.09ms | 62.04ms | 1.4× | 1.9% | PASS |
| file_writes | `oltp_delete_insert` | 52.42ms | 74.34ms | 1.4× | 2.5% | PASS |
| file_writes | `oltp_write_only` | 32.04ms | 45.09ms | 1.4× | 2.0% | PASS |
| file_writes | `types_delete_insert` | 37.83ms | 37.17ms | 1.0× | 1.8% | PASS |
| file_writes | `oltp_read_write` | 79.58ms | 99.33ms | 1.2× | 1.3% | PASS |
| ac_reads | `oltp_point_select` | 31.78ms | 29.00ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 12.00ms | 11.57ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 11.53ms | 10.94ms | 0.9× | 2.5% | PASS |
| ac_reads | `oltp_order_range` | 2.51ms | 2.49ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_distinct_range` | 3.22ms | 3.25ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 3.84ms | 5.30ms | 1.4× | 1.9% | PASS |
| ac_reads | `select_random_points` | 19.01ms | 16.90ms | 0.9× | 2.0% | PASS |
| ac_reads | `select_random_ranges` | 5.67ms | 5.01ms | 0.9× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 5.63ms | 7.67ms | 1.4× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 23.39ms | 24.30ms | 1.0× | 0.4% | PASS |
| ac_reads | `index_join` | 10.28ms | 8.55ms | 0.8× | 2.0% | PASS |
| ac_reads | `index_join_scan` | 2.99ms | 5.49ms | 1.8× | 3.9% | PASS |
| ac_reads | `types_table_scan` | 770.12ms | 583.94ms | 0.8× | 0.6% | PASS |
| ac_reads | `table_scan` | 878.38ms | 645.96ms | 0.7× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 107.27ms | 104.71ms | 1.0× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.10ms | 12.69ms | 1.4× | 0.9% | PASS |
| ac_writes | `oltp_insert_ac` | 10.18ms | 22.25ms | 2.2× | 1.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.69ms | 31.64ms | 3.0× | 1.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.84ms | 16.41ms | 1.9× | 1.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.22ms | 24.13ms | 2.4× | 1.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.99ms | 23.19ms | 2.3× | 1.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.30ms | 17.16ms | 1.8× | 2.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.56ms | 27.44ms | 2.0× | 1.6% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.96ms | 24.81ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_range_select` | 14.41ms | 15.47ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_sum_range` | 13.59ms | 14.03ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 2.68ms | 2.81ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 3.37ms | 3.54ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.25ms | 4.44ms | 1.4× | 1.4% | PASS |
| mem_reads | `select_random_points` | 20.79ms | 21.44ms | 1.0× | 0.6% | PASS |
| mem_reads | `select_random_ranges` | 5.09ms | 5.88ms | 1.2× | 0.8% | PASS |
| mem_reads | `covering_index_scan` | 4.78ms | 6.78ms | 1.4× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 25.03ms | 27.05ms | 1.1× | 0.5% | PASS |
| mem_reads | `index_join` | 5.66ms | 7.72ms | 1.4× | 2.0% | PASS |
| mem_reads | `index_join_scan` | 2.80ms | 4.68ms | 1.7× | 3.0% | PASS |
| mem_reads | `types_table_scan` | 773.48ms | 556.38ms | 0.7× | 0.4% | PASS |
| mem_reads | `table_scan` | 891.50ms | 632.98ms | 0.7× | 1.1% | PASS |
| mem_reads | `oltp_read_only` | 99.69ms | 111.61ms | 1.1× | 0.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 151.26ms | 190.09ms | 1.3× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 12.38ms | 20.91ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 46.20ms | 83.72ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 33.36ms | 52.32ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 34.27ms | 61.75ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_write_only` | 18.57ms | 34.72ms | 1.9× | 1.3% | PASS |
| mem_writes | `types_delete_insert` | 21.00ms | 30.53ms | 1.5× | 1.0% | PASS |
| mem_writes | `oltp_read_write` | 63.61ms | 90.76ms | 1.4× | 1.0% | PASS |
| file_reads | `oltp_point_select` | 42.39ms | 28.46ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 15.44ms | 15.46ms | 1.0× | 2.8% | PASS |
| file_reads | `oltp_sum_range` | 15.00ms | 14.24ms | 0.9× | 2.5% | PASS |
| file_reads | `oltp_order_range` | 2.90ms | 2.86ms | 1.0× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 3.57ms | 3.58ms | 1.0× | 2.0% | PASS |
| file_reads | `oltp_index_scan` | 5.44ms | 4.81ms | 0.9× | 2.1% | PASS |
| file_reads | `select_random_points` | 23.05ms | 22.01ms | 1.0× | 0.6% | PASS |
| file_reads | `select_random_ranges` | 7.35ms | 6.45ms | 0.9× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 7.11ms | 7.57ms | 1.1× | 0.7% | PASS |
| file_reads | `groupby_scan` | 25.51ms | 27.31ms | 1.1× | 0.4% | PASS |
| file_reads | `index_join` | 7.09ms | 8.77ms | 1.2× | 1.3% | PASS |
| file_reads | `index_join_scan` | 3.20ms | 5.11ms | 1.6× | 1.9% | PASS |
| file_reads | `types_table_scan` | 780.10ms | 559.10ms | 0.7× | 0.6% | PASS |
| file_reads | `table_scan` | 875.69ms | 634.56ms | 0.7× | 1.4% | PASS |
| file_reads | `oltp_read_only` | 136.29ms | 119.98ms | 0.9× | 2.2% | PASS |
| file_writes | `oltp_bulk_insert` | 162.29ms | 201.35ms | 1.2× | 0.7% | PASS |
| file_writes | `oltp_insert` | 15.84ms | 25.05ms | 1.6× | 1.9% | PASS |
| file_writes | `oltp_update_index` | 61.48ms | 93.15ms | 1.5× | 2.4% | PASS |
| file_writes | `oltp_update_non_index` | 45.74ms | 57.51ms | 1.3× | 2.2% | PASS |
| file_writes | `oltp_delete_insert` | 44.45ms | 62.51ms | 1.4× | 2.2% | PASS |
| file_writes | `oltp_write_only` | 29.24ms | 41.69ms | 1.4× | 3.0% | PASS |
| file_writes | `types_delete_insert` | 29.00ms | 35.07ms | 1.2× | 1.5% | PASS |
| file_writes | `oltp_read_write` | 76.95ms | 100.95ms | 1.3× | 1.3% | PASS |
| ac_reads | `oltp_point_select` | 28.68ms | 29.46ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_range_select` | 14.90ms | 15.82ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 14.11ms | 14.42ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_order_range` | 2.79ms | 2.86ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_distinct_range` | 3.48ms | 3.61ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 4.02ms | 4.84ms | 1.2× | 2.2% | PASS |
| ac_reads | `select_random_points` | 21.46ms | 22.06ms | 1.0× | 0.8% | PASS |
| ac_reads | `select_random_ranges` | 5.90ms | 6.47ms | 1.1× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 5.58ms | 7.43ms | 1.3× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 25.30ms | 27.21ms | 1.1× | 0.3% | PASS |
| ac_reads | `index_join` | 6.35ms | 8.52ms | 1.3× | 1.5% | PASS |
| ac_reads | `index_join_scan` | 3.11ms | 5.02ms | 1.6× | 1.5% | PASS |
| ac_reads | `types_table_scan` | 771.99ms | 555.15ms | 0.7× | 0.3% | PASS |
| ac_reads | `table_scan` | 882.57ms | 628.93ms | 0.7× | 0.9% | PASS |
| ac_reads | `oltp_read_only` | 109.51ms | 118.39ms | 1.1× | 0.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.73ms | 12.77ms | 1.5× | 1.9% | PASS |
| ac_writes | `oltp_insert_ac` | 9.73ms | 20.55ms | 2.1× | 1.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.74ms | 29.38ms | 2.7× | 2.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.94ms | 16.62ms | 1.9× | 1.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.78ms | 23.05ms | 2.4× | 3.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.93ms | 22.04ms | 2.2× | 1.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.56ms | 16.85ms | 2.0× | 1.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.28ms | 27.48ms | 2.1× | 1.6% | PASS |

</details>

</details>

## Version-control latency

Wall time: 6m 42s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 30.89ms | 38.00ms | 81.3% | 1.2% | PASS |
| `status_dirty_many_tables` | 33.52ms | 42.00ms | 79.8% | 1.6% | PASS |
| `diff_regular_working_one_table` | 28.30ms | 33.00ms | 85.8% | 1.3% | PASS |
| `diff_regular_working_many_tables` | 37.28ms | 50.00ms | 74.6% | 1.2% | PASS |
| `diff_stat_working_many_tables` | 36.63ms | 48.00ms | 76.3% | 1.5% | PASS |
| `diff_schema_working_many_tables` | 37.29ms | 48.00ms | 77.7% | 0.9% | PASS |
| `branch_list_many_branches` | 21.28ms | 25.00ms | 85.1% | 1.5% | PASS |
| `branch_create_delete` | 26.50ms | 27.00ms | 98.1% | 1.8% | PASS |
| `at_literal_deep_history` | 23.09ms | 28.00ms | 82.5% | 1.4% | PASS |
| `diff_literal_deep_history` | 22.83ms | 28.00ms | 81.5% | 1.0% | PASS |
| `history_literal_deep_history` | 23.86ms | 30.00ms | 79.5% | 0.8% | PASS |
| `checkout_branch_clean` | 31.29ms | 43.00ms | 72.8% | 1.1% | PASS |
| `merge_data_no_conflicts` | 25.64ms | 33.00ms | 77.7% | 1.0% | PASS |
| `merge_data_secondary_index` | 862.24ms | 944.00ms | 91.3% | 0.7% | PASS |
| `merge_schema_no_conflicts` | 20.93ms | 24.00ms | 87.2% | 1.6% | PASS |
| `merge_data_conflicts` | 28.23ms | 33.00ms | 85.6% | 1.2% | PASS |
| `merge_data_conflicts_with_resolve` | 29.22ms | 34.00ms | 85.9% | 0.8% | PASS |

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
| copy_fsync | candidate | 420.792 | 420.271–582.537 | 38.420 | 237.65 | 107968301 |
| push_initial | candidate | 867.276 | 831.573–897.177 | 369.701 | 115.30 | 107956807 |
| clone_initial | candidate | 898.356 | 781.894–926.602 | 387.175 | 111.31 | 108475105 |
| push_noop | candidate | 0.669 | 0.610–0.773 | 0.260 | — | 0 |
| fetch_noop | candidate | 0.113 | 0.101–0.129 | 0.116 | — | 0 |
| push_incremental | candidate | 81.171 | 79.830–94.564 | 51.882 | 12.32 | 7909775 |
| fetch_incremental | candidate | 89.806 | 89.247–90.197 | 61.135 | 11.14 | 7910084 |
| pull_fast_forward | candidate | 93.705 | 93.161–97.156 | 62.262 | 10.67 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.57 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.52 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.85 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.85 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.85 | 10.741 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.85 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.85 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 5801.052 | 5560.377–5898.422 | 379.961 | 172.38 | 1087718066 |
| push_initial | candidate | 8059.597 | 7820.780–9232.877 | 3953.805 | 124.08 | 1079566310 |
| clone_initial | candidate | 8240.343 | 8150.933–8664.808 | 4188.943 | 121.35 | 1102407396 |
| push_noop | candidate | 0.781 | 0.730–0.964 | 0.250 | — | 0 |
| fetch_noop | candidate | 0.121 | 0.115–0.129 | 0.123 | — | 0 |
| push_incremental | candidate | 309.383 | 303.018–352.370 | 227.361 | 3.23 | 15806003 |
| fetch_incremental | candidate | 368.490 | 308.766–415.136 | 231.359 | 2.71 | 15806513 |
| pull_fast_forward | candidate | 394.194 | 384.361–401.678 | 228.839 | 2.54 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.38 | 2091.518 | 1087.622 | 263410 | 20541 |
| clone_initial | candidate | 131.54 | 2178.316 | 1133.868 | 284076 | 32259 |
| push_noop | candidate | 44.35 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.35 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.40 | 46.463 | 15.928 | 10048 | 313 |
| fetch_incremental | candidate | 50.59 | 62.072 | 15.928 | 13854 | 313 |
| pull_fast_forward | candidate | 50.65 | 62.075 | 16.978 | 13870 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
