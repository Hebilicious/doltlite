# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-16 21:25 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/49886061393)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.10× | 1.4% | **PASS** |
| Writes | 1.66× | 1.1% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.88× | 1.5% | **PASS** |
| Writes | 1.29× | 2.0% | **PASS** |
| Autocommit writes | 2.06× | 3.4% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.12× | 1.2% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.06× | 1.7% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.07× | 1.4% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.14× | 1.4% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.58× | 0.9% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.75× | 2.0% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.64× | 1.1% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.66× | 1.1% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.92× | 1.1% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.80× | 1.7% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.92× | 1.6% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.87× | 1.5% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.32× | 1.7% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.14× | 2.9% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.40× | 2.4% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.28× | 2.0% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.07× | 1.3% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.00× | 1.9% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.03× | 1.1% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.09× | 1.3% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.14× | 1.6% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.00× | 7.8% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.09× | 1.5% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 1.99× | 5.7% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.89ms | 17.99ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 7.76ms | 8.40ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_sum_range` | 7.12ms | 7.96ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 1.98ms | 2.09ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 2.64ms | 2.83ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 2.74ms | 3.48ms | 1.3× | 2.2% | PASS |
| mem_reads | `select_random_points` | 10.35ms | 9.24ms | 0.9× | 1.4% | PASS |
| mem_reads | `select_random_ranges` | 3.18ms | 3.27ms | 1.0× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 4.79ms | 6.75ms | 1.4× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 21.28ms | 22.49ms | 1.1× | 0.8% | PASS |
| mem_reads | `index_join` | 4.22ms | 6.13ms | 1.5× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 2.36ms | 4.28ms | 1.8× | 2.9% | PASS |
| mem_reads | `types_table_scan` | 755.13ms | 501.85ms | 0.7× | 0.2% | PASS |
| mem_reads | `table_scan` | 859.55ms | 581.39ms | 0.7× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 73.68ms | 80.93ms | 1.1× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 108.74ms | 160.13ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 9.75ms | 16.14ms | 1.7× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 35.04ms | 63.23ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 23.13ms | 36.19ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_delete_insert` | 31.77ms | 48.95ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 15.38ms | 28.68ms | 1.9× | 1.2% | PASS |
| mem_writes | `types_delete_insert` | 16.61ms | 20.90ms | 1.3× | 1.0% | PASS |
| mem_writes | `oltp_read_write` | 45.18ms | 68.32ms | 1.5× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 37.56ms | 22.89ms | 0.6× | 0.6% | PASS |
| file_reads | `oltp_range_select` | 10.31ms | 9.29ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_sum_range` | 9.60ms | 8.93ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 2.24ms | 2.23ms | 1.0× | 1.9% | PASS |
| file_reads | `oltp_distinct_range` | 2.95ms | 2.96ms | 1.0× | 2.6% | PASS |
| file_reads | `oltp_index_scan` | 5.03ms | 4.21ms | 0.8× | 1.4% | PASS |
| file_reads | `select_random_points` | 12.82ms | 10.08ms | 0.8× | 1.1% | PASS |
| file_reads | `select_random_ranges` | 5.37ms | 3.80ms | 0.7× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 7.05ms | 7.24ms | 1.0× | 0.4% | PASS |
| file_reads | `groupby_scan` | 22.11ms | 22.56ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 5.49ms | 6.59ms | 1.2× | 1.8% | PASS |
| file_reads | `index_join_scan` | 2.67ms | 4.37ms | 1.6× | 3.6% | PASS |
| file_reads | `types_table_scan` | 758.65ms | 503.63ms | 0.7× | 0.3% | PASS |
| file_reads | `table_scan` | 855.21ms | 579.36ms | 0.7× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 100.91ms | 85.61ms | 0.8× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 117.74ms | 169.34ms | 1.4× | 0.9% | PASS |
| file_writes | `oltp_insert` | 13.06ms | 18.50ms | 1.4× | 1.6% | PASS |
| file_writes | `oltp_update_index` | 47.30ms | 70.41ms | 1.5× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 34.01ms | 40.25ms | 1.2× | 1.7% | PASS |
| file_writes | `oltp_delete_insert` | 41.51ms | 55.04ms | 1.3× | 2.2% | PASS |
| file_writes | `oltp_write_only` | 25.88ms | 35.77ms | 1.4× | 1.9% | PASS |
| file_writes | `types_delete_insert` | 23.89ms | 24.90ms | 1.0× | 2.3% | PASS |
| file_writes | `oltp_read_write` | 55.86ms | 73.42ms | 1.3× | 1.2% | PASS |
| ac_reads | `oltp_point_select` | 22.41ms | 22.39ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 8.75ms | 9.15ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 8.06ms | 8.80ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 2.15ms | 2.21ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_distinct_range` | 2.84ms | 2.96ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 3.65ms | 4.27ms | 1.2× | 1.4% | PASS |
| ac_reads | `select_random_points` | 11.74ms | 10.23ms | 0.9× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 3.96ms | 3.81ms | 1.0× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 5.63ms | 7.32ms | 1.3× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 21.75ms | 22.70ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 4.86ms | 6.69ms | 1.4× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 2.62ms | 4.42ms | 1.7× | 2.4% | PASS |
| ac_reads | `types_table_scan` | 756.54ms | 502.94ms | 0.7× | 0.2% | PASS |
| ac_reads | `table_scan` | 860.26ms | 578.99ms | 0.7× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 80.49ms | 85.98ms | 1.1× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.53ms | 13.11ms | 1.5× | 1.5% | PASS |
| ac_writes | `oltp_insert_ac` | 9.63ms | 19.93ms | 2.1× | 1.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.73ms | 29.64ms | 2.8× | 2.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.72ms | 16.84ms | 1.9× | 2.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.47ms | 22.48ms | 2.4× | 1.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.52ms | 21.98ms | 2.3× | 1.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.50ms | 16.77ms | 2.0× | 1.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.76ms | 25.64ms | 2.2× | 1.7% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 38.44ms | 39.19ms | 1.0× | 3.4% | PASS |
| mem_reads | `oltp_range_select` | 17.18ms | 15.44ms | 0.9× | 2.5% | PASS |
| mem_reads | `oltp_sum_range` | 15.33ms | 14.95ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_order_range` | 3.31ms | 3.32ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 4.44ms | 4.42ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 4.14ms | 6.50ms | 1.6× | 1.7% | PASS |
| mem_reads | `select_random_points` | 24.36ms | 22.37ms | 0.9× | 4.6% | PASS |
| mem_reads | `select_random_ranges` | 6.87ms | 6.70ms | 1.0× | 1.8% | PASS |
| mem_reads | `covering_index_scan` | 7.74ms | 11.16ms | 1.4× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 35.17ms | 34.62ms | 1.0× | 0.8% | PASS |
| mem_reads | `index_join` | 10.79ms | 10.25ms | 0.9× | 2.7% | PASS |
| mem_reads | `index_join_scan` | 3.92ms | 6.39ms | 1.6× | 3.0% | PASS |
| mem_reads | `types_table_scan` | 1.12s | 898.46ms | 0.8× | 2.9% | PASS |
| mem_reads | `table_scan` | 1.37s | 1.03s | 0.7× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 151.90ms | 148.64ms | 1.0× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 244.78ms | 345.43ms | 1.4× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 18.23ms | 39.47ms | 2.2× | 1.3% | PASS |
| mem_writes | `oltp_update_index` | 68.42ms | 144.26ms | 2.1× | 2.0% | PASS |
| mem_writes | `oltp_update_non_index` | 52.31ms | 88.00ms | 1.7× | 2.8% | PASS |
| mem_writes | `oltp_delete_insert` | 57.30ms | 106.56ms | 1.9× | 2.1% | PASS |
| mem_writes | `oltp_write_only` | 29.34ms | 61.94ms | 2.1× | 1.9% | PASS |
| mem_writes | `types_delete_insert` | 40.89ms | 53.91ms | 1.3× | 1.7% | PASS |
| mem_writes | `oltp_read_write` | 106.12ms | 145.53ms | 1.4× | 2.5% | PASS |
| file_reads | `oltp_point_select` | 109.66ms | 57.14ms | 0.5× | 1.5% | PASS |
| file_reads | `oltp_range_select` | 26.12ms | 17.87ms | 0.7× | 1.7% | PASS |
| file_reads | `oltp_sum_range` | 23.80ms | 17.34ms | 0.7× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 4.32ms | 3.62ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 5.42ms | 4.73ms | 0.9× | 2.1% | PASS |
| file_reads | `oltp_index_scan` | 11.61ms | 8.54ms | 0.7× | 1.7% | PASS |
| file_reads | `select_random_points` | 32.51ms | 25.03ms | 0.8× | 3.4% | PASS |
| file_reads | `select_random_ranges` | 14.55ms | 8.70ms | 0.6× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 15.56ms | 13.29ms | 0.9× | 1.7% | PASS |
| file_reads | `groupby_scan` | 35.88ms | 34.73ms | 1.0× | 1.3% | PASS |
| file_reads | `index_join` | 15.37ms | 11.76ms | 0.8× | 2.5% | PASS |
| file_reads | `index_join_scan` | 4.86ms | 6.82ms | 1.4× | 1.8% | PASS |
| file_reads | `types_table_scan` | 1.18s | 922.73ms | 0.8× | 1.6% | PASS |
| file_reads | `table_scan` | 1.36s | 1.01s | 0.7× | 3.2% | PASS |
| file_reads | `oltp_read_only` | 250.93ms | 171.00ms | 0.7× | 1.2% | PASS |
| file_writes | `oltp_bulk_insert` | 269.47ms | 360.88ms | 1.3× | 1.2% | PASS |
| file_writes | `oltp_insert` | 26.39ms | 44.92ms | 1.7× | 1.7% | PASS |
| file_writes | `oltp_update_index` | 134.60ms | 164.68ms | 1.2× | 6.3% | PASS |
| file_writes | `oltp_update_non_index` | 107.94ms | 103.63ms | 1.0× | 15.0% | PASS |
| file_writes | `oltp_delete_insert` | 99.78ms | 121.96ms | 1.2× | 1.9% | PASS |
| file_writes | `oltp_write_only` | 86.37ms | 75.89ms | 0.9× | 12.0% | PASS |
| file_writes | `types_delete_insert` | 75.84ms | 66.01ms | 0.9× | 2.2% | PASS |
| file_writes | `oltp_read_write` | 175.51ms | 164.06ms | 0.9× | 3.6% | PASS |
| ac_reads | `oltp_point_select` | 62.58ms | 57.49ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 20.23ms | 17.43ms | 0.9× | 2.3% | PASS |
| ac_reads | `oltp_sum_range` | 18.34ms | 17.05ms | 0.9× | 2.7% | PASS |
| ac_reads | `oltp_order_range` | 3.71ms | 3.57ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 4.79ms | 4.70ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 6.79ms | 8.42ms | 1.2× | 1.2% | PASS |
| ac_reads | `select_random_points` | 26.82ms | 24.51ms | 0.9× | 2.8% | PASS |
| ac_reads | `select_random_ranges` | 9.68ms | 8.72ms | 0.9× | 1.8% | PASS |
| ac_reads | `covering_index_scan` | 10.71ms | 13.34ms | 1.2× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 35.35ms | 34.86ms | 1.0× | 1.1% | PASS |
| ac_reads | `index_join` | 13.07ms | 11.60ms | 0.9× | 3.0% | PASS |
| ac_reads | `index_join_scan` | 4.29ms | 6.81ms | 1.6× | 3.1% | PASS |
| ac_reads | `types_table_scan` | 1.09s | 890.68ms | 0.8× | 1.9% | PASS |
| ac_reads | `table_scan` | 1.32s | 1.01s | 0.8× | 2.9% | PASS |
| ac_reads | `oltp_read_only` | 182.47ms | 172.40ms | 0.9× | 1.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.68ms | 34.04ms | 1.5× | 9.8% | PASS |
| ac_writes | `oltp_insert_ac` | 26.65ms | 48.06ms | 1.8× | 4.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.45ms | 71.33ms | 2.5× | 4.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.01ms | 44.71ms | 1.9× | 8.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.43ms | 60.27ms | 2.3× | 8.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.19ms | 57.46ms | 2.2× | 6.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.52ms | 44.88ms | 1.9× | 9.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 34.00ms | 66.75ms | 2.0× | 7.3% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.02ms | 22.47ms | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 10.88ms | 10.78ms | 1.0× | 2.0% | PASS |
| mem_reads | `oltp_sum_range` | 10.63ms | 10.12ms | 1.0× | 2.5% | PASS |
| mem_reads | `oltp_order_range` | 2.33ms | 2.35ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 2.99ms | 3.08ms | 1.0× | 0.6% | PASS |
| mem_reads | `oltp_index_scan` | 2.83ms | 4.24ms | 1.5× | 2.1% | PASS |
| mem_reads | `select_random_points` | 16.97ms | 15.71ms | 0.9× | 1.7% | PASS |
| mem_reads | `select_random_ranges` | 4.52ms | 4.21ms | 0.9× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 4.80ms | 6.73ms | 1.4× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 23.07ms | 23.80ms | 1.0× | 0.5% | PASS |
| mem_reads | `index_join` | 9.06ms | 7.51ms | 0.8× | 1.6% | PASS |
| mem_reads | `index_join_scan` | 2.59ms | 5.05ms | 2.0× | 1.7% | PASS |
| mem_reads | `types_table_scan` | 763.45ms | 578.10ms | 0.8× | 0.3% | PASS |
| mem_reads | `table_scan` | 856.07ms | 641.58ms | 0.7× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 91.53ms | 93.27ms | 1.0× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 144.64ms | 192.80ms | 1.3× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 11.70ms | 22.85ms | 2.0× | 0.5% | PASS |
| mem_writes | `oltp_update_index` | 44.22ms | 85.34ms | 1.9× | 1.3% | PASS |
| mem_writes | `oltp_update_non_index` | 32.00ms | 51.58ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 35.62ms | 61.99ms | 1.7× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 19.29ms | 36.74ms | 1.9× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 25.64ms | 31.22ms | 1.2× | 0.9% | PASS |
| mem_writes | `oltp_read_write` | 59.60ms | 83.00ms | 1.4× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 44.48ms | 27.13ms | 0.6× | 1.6% | PASS |
| file_reads | `oltp_range_select` | 12.09ms | 11.07ms | 0.9× | 3.8% | PASS |
| file_reads | `oltp_sum_range` | 11.98ms | 10.41ms | 0.9× | 3.3% | PASS |
| file_reads | `oltp_order_range` | 2.54ms | 2.36ms | 0.9× | 2.2% | PASS |
| file_reads | `oltp_distinct_range` | 3.20ms | 3.13ms | 1.0× | 1.8% | PASS |
| file_reads | `oltp_index_scan` | 5.02ms | 4.88ms | 1.0× | 2.3% | PASS |
| file_reads | `select_random_points` | 20.37ms | 16.84ms | 0.8× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 6.88ms | 4.86ms | 0.7× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 7.06ms | 7.37ms | 1.0× | 0.5% | PASS |
| file_reads | `groupby_scan` | 23.35ms | 24.05ms | 1.0× | 0.4% | PASS |
| file_reads | `index_join` | 10.25ms | 7.86ms | 0.8× | 2.5% | PASS |
| file_reads | `index_join_scan` | 2.71ms | 4.94ms | 1.8× | 4.5% | PASS |
| file_reads | `types_table_scan` | 764.79ms | 579.78ms | 0.8× | 0.5% | PASS |
| file_reads | `table_scan` | 867.22ms | 642.36ms | 0.7× | 0.5% | PASS |
| file_reads | `oltp_read_only` | 120.05ms | 99.07ms | 0.8× | 0.5% | PASS |
| file_writes | `oltp_bulk_insert` | 157.03ms | 205.99ms | 1.3× | 0.9% | PASS |
| file_writes | `oltp_insert` | 15.21ms | 27.95ms | 1.8× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 59.53ms | 97.01ms | 1.6× | 3.4% | PASS |
| file_writes | `oltp_update_non_index` | 45.66ms | 61.79ms | 1.4× | 2.9% | PASS |
| file_writes | `oltp_delete_insert` | 51.88ms | 73.90ms | 1.4× | 2.0% | PASS |
| file_writes | `oltp_write_only` | 30.75ms | 44.19ms | 1.4× | 3.1% | PASS |
| file_writes | `types_delete_insert` | 37.92ms | 36.91ms | 1.0× | 2.8% | PASS |
| file_writes | `oltp_read_write` | 75.95ms | 94.34ms | 1.2× | 1.5% | PASS |
| ac_reads | `oltp_point_select` | 30.84ms | 28.31ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_range_select` | 11.56ms | 11.44ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 11.38ms | 10.88ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_order_range` | 2.46ms | 2.46ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_distinct_range` | 3.12ms | 3.17ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 3.61ms | 4.91ms | 1.4× | 1.9% | PASS |
| ac_reads | `select_random_points` | 17.91ms | 16.16ms | 0.9× | 2.2% | PASS |
| ac_reads | `select_random_ranges` | 5.41ms | 4.72ms | 0.9× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 5.56ms | 7.35ms | 1.3× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 23.05ms | 23.91ms | 1.0× | 0.6% | PASS |
| ac_reads | `index_join` | 9.67ms | 7.88ms | 0.8× | 2.7% | PASS |
| ac_reads | `index_join_scan` | 2.83ms | 5.23ms | 1.8× | 2.3% | PASS |
| ac_reads | `types_table_scan` | 762.74ms | 579.33ms | 0.8× | 0.3% | PASS |
| ac_reads | `table_scan` | 867.65ms | 641.03ms | 0.7× | 0.4% | PASS |
| ac_reads | `oltp_read_only` | 100.11ms | 99.62ms | 1.0× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.12ms | 12.64ms | 1.4× | 0.9% | PASS |
| ac_writes | `oltp_insert_ac` | 10.25ms | 22.11ms | 2.2× | 1.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.57ms | 30.85ms | 2.9× | 1.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.80ms | 16.10ms | 1.8× | 1.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.96ms | 22.91ms | 2.3× | 1.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.82ms | 22.45ms | 2.3× | 1.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.23ms | 16.68ms | 1.8× | 1.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.21ms | 27.10ms | 2.1× | 1.8% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 35.59ms | 39.94ms | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_range_select` | 21.98ms | 22.44ms | 1.0× | 2.7% | PASS |
| mem_reads | `oltp_sum_range` | 18.49ms | 20.96ms | 1.1× | 1.8% | PASS |
| mem_reads | `oltp_order_range` | 3.61ms | 3.94ms | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_distinct_range` | 4.82ms | 5.10ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 4.60ms | 6.22ms | 1.4× | 2.5% | PASS |
| mem_reads | `select_random_points` | 28.14ms | 29.78ms | 1.1× | 2.3% | PASS |
| mem_reads | `select_random_ranges` | 7.76ms | 8.68ms | 1.1× | 1.0% | PASS |
| mem_reads | `covering_index_scan` | 7.70ms | 10.76ms | 1.4× | 1.1% | PASS |
| mem_reads | `groupby_scan` | 36.40ms | 38.86ms | 1.1× | 0.9% | PASS |
| mem_reads | `index_join` | 7.90ms | 10.66ms | 1.3× | 1.7% | PASS |
| mem_reads | `index_join_scan` | 3.95ms | 6.08ms | 1.5× | 1.4% | PASS |
| mem_reads | `types_table_scan` | 1.04s | 864.10ms | 0.8× | 0.9% | PASS |
| mem_reads | `table_scan` | 1.18s | 959.21ms | 0.8× | 1.5% | PASS |
| mem_reads | `oltp_read_only` | 152.68ms | 171.49ms | 1.1× | 1.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 248.85ms | 328.17ms | 1.3× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 18.99ms | 34.16ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 66.25ms | 120.16ms | 1.8× | 1.5% | PASS |
| mem_writes | `oltp_update_non_index` | 51.45ms | 81.01ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_delete_insert` | 49.71ms | 91.28ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_write_only` | 26.98ms | 53.81ms | 2.0× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 33.42ms | 48.91ms | 1.5× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 103.91ms | 151.78ms | 1.5× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 106.07ms | 58.15ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 28.64ms | 24.38ms | 0.9× | 1.9% | PASS |
| file_reads | `oltp_sum_range` | 26.20ms | 23.35ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 4.56ms | 4.26ms | 0.9× | 1.7% | PASS |
| file_reads | `oltp_distinct_range` | 5.79ms | 5.43ms | 0.9× | 1.7% | PASS |
| file_reads | `oltp_index_scan` | 12.17ms | 8.40ms | 0.7× | 1.4% | PASS |
| file_reads | `select_random_points` | 37.99ms | 33.32ms | 0.9× | 1.7% | PASS |
| file_reads | `select_random_ranges` | 15.52ms | 10.95ms | 0.7× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 15.48ms | 13.23ms | 0.9× | 1.7% | PASS |
| file_reads | `groupby_scan` | 37.71ms | 39.63ms | 1.1× | 1.0% | PASS |
| file_reads | `index_join` | 12.34ms | 12.78ms | 1.0× | 2.2% | PASS |
| file_reads | `index_join_scan` | 5.00ms | 6.59ms | 1.3× | 2.4% | PASS |
| file_reads | `types_table_scan` | 1.06s | 870.08ms | 0.8× | 1.0% | PASS |
| file_reads | `table_scan` | 1.28s | 967.60ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_read_only` | 264.64ms | 204.16ms | 0.8× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 263.87ms | 341.87ms | 1.3× | 1.1% | PASS |
| file_writes | `oltp_insert` | 26.69ms | 38.66ms | 1.4× | 2.0% | PASS |
| file_writes | `oltp_update_index` | 100.02ms | 141.97ms | 1.4× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 80.96ms | 90.50ms | 1.1× | 1.9% | PASS |
| file_writes | `oltp_delete_insert` | 80.90ms | 105.43ms | 1.3× | 2.1% | PASS |
| file_writes | `oltp_write_only` | 53.71ms | 67.11ms | 1.2× | 2.3% | PASS |
| file_writes | `types_delete_insert` | 51.85ms | 59.38ms | 1.1× | 2.2% | PASS |
| file_writes | `oltp_read_write` | 130.57ms | 163.34ms | 1.3× | 1.6% | PASS |
| ac_reads | `oltp_point_select` | 57.73ms | 57.55ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 23.10ms | 24.25ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_sum_range` | 20.80ms | 23.20ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 3.99ms | 4.26ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 5.19ms | 5.41ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 7.18ms | 8.41ms | 1.2× | 2.5% | PASS |
| ac_reads | `select_random_points` | 31.51ms | 33.07ms | 1.0× | 2.3% | PASS |
| ac_reads | `select_random_ranges` | 10.36ms | 10.93ms | 1.1× | 1.3% | PASS |
| ac_reads | `covering_index_scan` | 10.37ms | 13.17ms | 1.3× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 36.86ms | 39.48ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 9.63ms | 12.71ms | 1.3× | 1.7% | PASS |
| ac_reads | `index_join_scan` | 4.38ms | 6.52ms | 1.5× | 1.8% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 868.45ms | 0.8× | 1.0% | PASS |
| ac_reads | `table_scan` | 1.17s | 957.69ms | 0.8× | 1.2% | PASS |
| ac_reads | `oltp_read_only` | 188.05ms | 200.94ms | 1.1× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.85ms | 33.79ms | 1.6× | 7.8% | PASS |
| ac_writes | `oltp_insert_ac` | 23.65ms | 48.00ms | 2.0× | 6.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.03ms | 63.50ms | 2.3× | 6.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.39ms | 42.04ms | 1.9× | 5.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.58ms | 52.91ms | 2.2× | 5.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.11ms | 51.50ms | 2.1× | 4.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.42ms | 41.03ms | 1.9× | 5.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.37ms | 60.34ms | 2.0× | 4.3% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 47s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 22.71ms | 38.00ms | 59.8% | 1.4% | PASS |
| `status_dirty_many_tables` | 25.21ms | 42.00ms | 60.0% | 0.9% | PASS |
| `diff_regular_working_one_table` | 21.54ms | 33.00ms | 65.3% | 0.7% | PASS |
| `diff_regular_working_many_tables` | 27.88ms | 50.00ms | 55.8% | 0.8% | PASS |
| `diff_stat_working_many_tables` | 28.01ms | 48.00ms | 58.4% | 0.9% | PASS |
| `diff_schema_working_many_tables` | 28.27ms | 48.00ms | 58.9% | 0.9% | PASS |
| `branch_list_many_branches` | 15.41ms | 25.00ms | 61.6% | 1.5% | PASS |
| `branch_create_delete` | 16.53ms | 27.00ms | 61.2% | 0.9% | PASS |
| `at_literal_deep_history` | 16.55ms | 28.00ms | 59.1% | 1.0% | PASS |
| `diff_literal_deep_history` | 16.75ms | 28.00ms | 59.8% | 1.2% | PASS |
| `history_literal_deep_history` | 17.49ms | 30.00ms | 58.3% | 1.0% | PASS |
| `checkout_branch_clean` | 22.32ms | 43.00ms | 51.9% | 0.8% | PASS |
| `merge_data_no_conflicts` | 18.34ms | 33.00ms | 55.6% | 1.1% | PASS |
| `merge_data_secondary_index` | 603.79ms | 944.00ms | 64.0% | 1.4% | PASS |
| `merge_schema_no_conflicts` | 14.74ms | 24.00ms | 61.4% | 1.2% | PASS |
| `merge_data_conflicts` | 20.31ms | 33.00ms | 61.5% | 0.8% | PASS |
| `merge_data_conflicts_with_resolve` | 21.14ms | 34.00ms | 62.2% | 1.1% | PASS |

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
| copy_fsync | candidate | 48.659 | 47.388–64.405 | 45.991 | 2055.12 | 107968301 |
| push_initial | candidate | 301.079 | 296.463–302.892 | 299.877 | 332.14 | 107956807 |
| clone_initial | candidate | 334.517 | 330.051–337.867 | 325.463 | 298.94 | 108475105 |
| push_noop | candidate | 0.359 | 0.298–0.372 | 0.194 | — | 0 |
| fetch_noop | candidate | 0.081 | 0.076–0.099 | 0.082 | — | 0 |
| push_incremental | candidate | 42.907 | 40.668–43.679 | 41.520 | 23.31 | 7909775 |
| fetch_incremental | candidate | 49.163 | 48.823–49.514 | 47.942 | 20.34 | 7910084 |
| pull_fast_forward | candidate | 50.248 | 49.145–52.011 | 48.741 | 19.90 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.57 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.51 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.77 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.77 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.77 | 10.741 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.77 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.77 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 4151.644 | 4106.867–4158.729 | 574.761 | 240.87 | 1087718066 |
| push_initial | candidate | 5767.930 | 5767.865–5768.131 | 3105.803 | 173.37 | 1079566310 |
| clone_initial | candidate | 4678.538 | 4351.529–4837.859 | 3367.330 | 213.74 | 1102407396 |
| push_noop | candidate | 0.465 | 0.428–0.471 | 0.205 | — | 0 |
| fetch_noop | candidate | 0.077 | 0.073–0.085 | 0.078 | — | 0 |
| push_incremental | candidate | 185.673 | 180.614–185.890 | 182.723 | 5.39 | 15806003 |
| fetch_incremental | candidate | 190.021 | 189.302–191.351 | 186.744 | 5.26 | 15806513 |
| pull_fast_forward | candidate | 190.210 | 188.780–191.904 | 186.201 | 5.26 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.73 | 2092.505 | 1087.622 | 263651 | 20541 |
| clone_initial | candidate | 131.78 | 2179.303 | 1133.868 | 284317 | 32259 |
| push_noop | candidate | 44.24 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.24 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.31 | 48.347 | 15.928 | 10508 | 313 |
| fetch_incremental | candidate | 50.57 | 63.890 | 15.928 | 14298 | 313 |
| pull_fast_forward | candidate | 50.52 | 63.893 | 16.978 | 14314 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
