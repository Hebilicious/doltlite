# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-26 17:33 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/51970641044)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.13× | 1.5% | **PASS** |
| Writes | 1.64× | 1.3% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.86× | 1.2% | **PASS** |
| Writes | 1.13× | 3.7% | **PASS** |
| Autocommit writes | 1.84× | 3.3% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.22× | 14.6% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.10× | 1.6% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.09× | 1.0% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.13× | 0.8% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.56× | 7.5% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.67× | 1.3% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.73× | 1.3% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.61× | 0.8% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.79× | 11.5% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.76× | 1.0% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.92× | 1.2% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.97× | 1.0% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 0.98× | 6.0% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.02× | 5.6% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.12× | 3.0% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.38× | 1.3% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.02× | 16.2% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 0.99× | 1.2% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.04× | 1.1% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.09× | 1.1% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 1.83× | 10.9% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 1.80× | 4.1% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 1.65× | 2.6% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.08× | 1.7% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.98ms | 22.07ms | 1.2× | 9.7% | PASS |
| mem_reads | `oltp_range_select` | 7.52ms | 9.24ms | 1.2× | 14.9% | PASS |
| mem_reads | `oltp_sum_range` | 6.08ms | 9.07ms | 1.5× | 21.7% | PASS |
| mem_reads | `oltp_order_range` | 1.78ms | 2.34ms | 1.3× | 22.5% | PASS |
| mem_reads | `oltp_distinct_range` | 2.30ms | 3.32ms | 1.4× | 21.3% | PASS |
| mem_reads | `oltp_index_scan` | 3.51ms | 4.45ms | 1.3× | 20.8% | PASS |
| mem_reads | `select_random_points` | 12.05ms | 12.10ms | 1.0× | 14.6% | PASS |
| mem_reads | `select_random_ranges` | 3.94ms | 4.08ms | 1.0× | 10.0% | PASS |
| mem_reads | `covering_index_scan` | 4.80ms | 7.31ms | 1.5× | 17.8% | PASS |
| mem_reads | `groupby_scan` | 21.77ms | 22.95ms | 1.1× | 7.8% | PASS |
| mem_reads | `index_join` | 4.51ms | 7.51ms | 1.7× | 13.2% | PASS |
| mem_reads | `index_join_scan` | 3.23ms | 5.87ms | 1.8× | 20.5% | PASS |
| mem_reads | `types_table_scan` | 866.55ms | 546.38ms | 0.6× | 2.9% | PASS |
| mem_reads | `table_scan` | 1.03s | 640.98ms | 0.6× | 3.2% | PASS |
| mem_reads | `oltp_read_only` | 83.71ms | 90.78ms | 1.1× | 9.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 148.06ms | 224.72ms | 1.5× | 3.8% | PASS |
| mem_writes | `oltp_insert` | 12.81ms | 23.61ms | 1.8× | 12.5% | PASS |
| mem_writes | `oltp_update_index` | 48.37ms | 86.94ms | 1.8× | 7.6% | PASS |
| mem_writes | `oltp_update_non_index` | 33.68ms | 49.22ms | 1.5× | 11.7% | PASS |
| mem_writes | `oltp_delete_insert` | 38.49ms | 58.55ms | 1.5× | 5.7% | PASS |
| mem_writes | `oltp_write_only` | 19.12ms | 35.82ms | 1.9× | 11.0% | PASS |
| mem_writes | `types_delete_insert` | 22.05ms | 22.84ms | 1.0× | 7.3% | PASS |
| mem_writes | `oltp_read_write` | 52.46ms | 78.64ms | 1.5× | 6.2% | PASS |
| file_reads | `oltp_point_select` | 77.31ms | 36.24ms | 0.5× | 4.3% | PASS |
| file_reads | `oltp_range_select` | 13.57ms | 10.43ms | 0.8× | 11.1% | PASS |
| file_reads | `oltp_sum_range` | 15.14ms | 10.96ms | 0.7× | 18.0% | PASS |
| file_reads | `oltp_order_range` | 3.44ms | 2.84ms | 0.8× | 35.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.76ms | 3.60ms | 1.0× | 27.1% | PASS |
| file_reads | `oltp_index_scan` | 9.92ms | 6.14ms | 0.6× | 13.6% | PASS |
| file_reads | `select_random_points` | 18.23ms | 12.57ms | 0.7× | 11.5% | PASS |
| file_reads | `select_random_ranges` | 9.91ms | 5.21ms | 0.5× | 10.9% | PASS |
| file_reads | `covering_index_scan` | 12.26ms | 9.58ms | 0.8× | 11.9% | PASS |
| file_reads | `groupby_scan` | 23.47ms | 23.76ms | 1.0× | 5.4% | PASS |
| file_reads | `index_join` | 9.32ms | 8.68ms | 0.9× | 13.6% | PASS |
| file_reads | `index_join_scan` | 4.42ms | 6.18ms | 1.4× | 27.8% | PASS |
| file_reads | `types_table_scan` | 940.80ms | 582.67ms | 0.6× | 2.5% | PASS |
| file_reads | `table_scan` | 1.22s | 743.65ms | 0.6× | 2.5% | PASS |
| file_reads | `oltp_read_only` | 195.95ms | 123.36ms | 0.6× | 3.9% | PASS |
| file_writes | `oltp_bulk_insert` | 211.85ms | 289.31ms | 1.4× | 3.1% | PASS |
| file_writes | `oltp_insert` | 30.45ms | 40.99ms | 1.3× | 11.5% | PASS |
| file_writes | `oltp_update_index` | 166.91ms | 159.55ms | 1.0× | 4.9% | PASS |
| file_writes | `oltp_update_non_index` | 133.43ms | 104.42ms | 0.8× | 7.3% | PASS |
| file_writes | `oltp_delete_insert` | 138.63ms | 120.62ms | 0.9× | 6.8% | PASS |
| file_writes | `oltp_write_only` | 103.83ms | 89.86ms | 0.9× | 5.1% | PASS |
| file_writes | `types_delete_insert` | 90.16ms | 64.41ms | 0.7× | 9.1% | PASS |
| file_writes | `oltp_read_write` | 148.77ms | 143.18ms | 1.0× | 4.0% | PASS |
| ac_reads | `oltp_point_select` | 47.27ms | 43.96ms | 0.9× | 6.2% | PASS |
| ac_reads | `oltp_range_select` | 12.40ms | 12.00ms | 1.0× | 11.7% | PASS |
| ac_reads | `oltp_sum_range` | 11.10ms | 12.49ms | 1.1× | 18.9% | PASS |
| ac_reads | `oltp_order_range` | 3.11ms | 3.12ms | 1.0× | 23.1% | PASS |
| ac_reads | `oltp_distinct_range` | 3.66ms | 3.63ms | 1.0× | 24.8% | PASS |
| ac_reads | `oltp_index_scan` | 6.25ms | 7.23ms | 1.2× | 28.2% | PASS |
| ac_reads | `select_random_points` | 16.79ms | 14.13ms | 0.8× | 12.1% | PASS |
| ac_reads | `select_random_ranges` | 6.70ms | 5.71ms | 0.9× | 19.6% | PASS |
| ac_reads | `covering_index_scan` | 8.46ms | 9.96ms | 1.2× | 16.2% | PASS |
| ac_reads | `groupby_scan` | 23.29ms | 24.11ms | 1.0× | 8.6% | PASS |
| ac_reads | `index_join` | 7.50ms | 9.74ms | 1.3× | 22.7% | PASS |
| ac_reads | `index_join_scan` | 4.01ms | 5.84ms | 1.5× | 22.0% | PASS |
| ac_reads | `types_table_scan` | 809.92ms | 525.81ms | 0.6× | 1.8% | PASS |
| ac_reads | `table_scan` | 936.75ms | 610.29ms | 0.7× | 1.7% | PASS |
| ac_reads | `oltp_read_only` | 117.52ms | 114.06ms | 1.0× | 3.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 34.05ms | 46.36ms | 1.4× | 10.7% | PASS |
| ac_writes | `oltp_insert_ac` | 37.26ms | 63.47ms | 1.7× | 9.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 39.17ms | 90.09ms | 2.3× | 11.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 34.95ms | 61.16ms | 1.7× | 12.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 37.35ms | 72.21ms | 1.9× | 11.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 36.64ms | 72.37ms | 2.0× | 8.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 35.78ms | 63.88ms | 1.8× | 11.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 42.61ms | 80.57ms | 1.9× | 7.2% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.06ms | 21.44ms | 1.0× | 3.0% | PASS |
| mem_reads | `oltp_range_select` | 9.28ms | 9.19ms | 1.0× | 3.2% | PASS |
| mem_reads | `oltp_sum_range` | 8.95ms | 9.08ms | 1.0× | 4.1% | PASS |
| mem_reads | `oltp_order_range` | 1.93ms | 2.07ms | 1.1× | 2.4% | PASS |
| mem_reads | `oltp_distinct_range` | 2.50ms | 2.52ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_index_scan` | 2.37ms | 3.67ms | 1.5× | 1.3% | PASS |
| mem_reads | `select_random_points` | 13.26ms | 13.00ms | 1.0× | 2.5% | PASS |
| mem_reads | `select_random_ranges` | 3.94ms | 3.69ms | 0.9× | 2.6% | PASS |
| mem_reads | `covering_index_scan` | 3.83ms | 5.46ms | 1.4× | 1.1% | PASS |
| mem_reads | `groupby_scan` | 19.32ms | 19.11ms | 1.0× | 1.1% | PASS |
| mem_reads | `index_join` | 7.06ms | 5.65ms | 0.8× | 1.6% | PASS |
| mem_reads | `index_join_scan` | 2.04ms | 4.59ms | 2.2× | 1.4% | PASS |
| mem_reads | `types_table_scan` | 647.92ms | 461.86ms | 0.7× | 0.6% | PASS |
| mem_reads | `table_scan` | 739.45ms | 532.89ms | 0.7× | 0.9% | PASS |
| mem_reads | `oltp_read_only` | 72.48ms | 72.95ms | 1.0× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 135.70ms | 188.00ms | 1.4× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 10.17ms | 21.37ms | 2.1× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 39.40ms | 77.62ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 30.03ms | 48.55ms | 1.6× | 2.2% | PASS |
| mem_writes | `oltp_delete_insert` | 32.75ms | 57.05ms | 1.7× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 17.37ms | 33.89ms | 2.0× | 1.2% | PASS |
| mem_writes | `types_delete_insert` | 23.65ms | 27.26ms | 1.2× | 2.7% | PASS |
| mem_writes | `oltp_read_write` | 52.28ms | 73.85ms | 1.4× | 0.7% | PASS |
| file_reads | `oltp_point_select` | 72.28ms | 35.03ms | 0.5× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 15.17ms | 10.49ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_sum_range` | 14.89ms | 10.34ms | 0.7× | 0.8% | PASS |
| file_reads | `oltp_order_range` | 2.80ms | 2.28ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 3.24ms | 2.73ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 7.94ms | 5.28ms | 0.7× | 1.0% | PASS |
| file_reads | `select_random_points` | 19.82ms | 14.34ms | 0.7× | 0.8% | PASS |
| file_reads | `select_random_ranges` | 9.66ms | 5.13ms | 0.5× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 9.56ms | 7.25ms | 0.8× | 1.1% | PASS |
| file_reads | `groupby_scan` | 20.44ms | 19.43ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 10.64ms | 7.29ms | 0.7× | 1.3% | PASS |
| file_reads | `index_join_scan` | 3.20ms | 4.76ms | 1.5× | 0.9% | PASS |
| file_reads | `types_table_scan` | 651.83ms | 466.06ms | 0.7× | 1.1% | PASS |
| file_reads | `table_scan` | 750.25ms | 537.40ms | 0.7× | 1.6% | PASS |
| file_reads | `oltp_read_only` | 145.14ms | 91.88ms | 0.6× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 212.25ms | 259.46ms | 1.2× | 6.7% | PASS |
| file_writes | `oltp_insert` | 20.05ms | 44.26ms | 2.2× | 10.4% | PASS |
| file_writes | `oltp_update_index` | 153.14ms | 160.36ms | 1.0× | 3.3% | PASS |
| file_writes | `oltp_update_non_index` | 131.47ms | 106.65ms | 0.8× | 6.2% | PASS |
| file_writes | `oltp_delete_insert` | 161.59ms | 126.11ms | 0.8× | 4.9% | PASS |
| file_writes | `oltp_write_only` | 110.75ms | 87.28ms | 0.8× | 4.0% | PASS |
| file_writes | `types_delete_insert` | 126.98ms | 63.81ms | 0.5× | 7.0% | PASS |
| file_writes | `oltp_read_write` | 142.49ms | 127.24ms | 0.9× | 3.1% | PASS |
| ac_reads | `oltp_point_select` | 38.07ms | 35.05ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 11.44ms | 10.39ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 11.18ms | 10.27ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_order_range` | 2.33ms | 2.24ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 2.79ms | 2.71ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 4.22ms | 5.28ms | 1.3× | 1.3% | PASS |
| ac_reads | `select_random_points` | 15.74ms | 14.23ms | 0.9× | 1.2% | PASS |
| ac_reads | `select_random_ranges` | 6.01ms | 5.12ms | 0.9× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 5.72ms | 7.21ms | 1.3× | 1.9% | PASS |
| ac_reads | `groupby_scan` | 19.79ms | 19.32ms | 1.0× | 1.0% | PASS |
| ac_reads | `index_join` | 8.54ms | 7.32ms | 0.9× | 2.0% | PASS |
| ac_reads | `index_join_scan` | 2.82ms | 4.74ms | 1.7× | 1.0% | PASS |
| ac_reads | `types_table_scan` | 651.13ms | 465.50ms | 0.7× | 0.8% | PASS |
| ac_reads | `table_scan` | 746.77ms | 536.22ms | 0.7× | 1.1% | PASS |
| ac_reads | `oltp_read_only` | 97.14ms | 91.94ms | 0.9× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.88ms | 24.90ms | 1.3× | 3.8% | PASS |
| ac_writes | `oltp_insert_ac` | 21.81ms | 32.42ms | 1.5× | 4.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.75ms | 58.40ms | 2.7× | 4.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 18.61ms | 28.95ms | 1.6× | 2.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 20.75ms | 42.32ms | 2.0× | 4.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 20.24ms | 39.78ms | 2.0× | 4.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.66ms | 29.34ms | 1.5× | 3.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.19ms | 44.41ms | 1.8× | 4.0% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 30.69ms | 30.31ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 13.33ms | 14.22ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_sum_range` | 12.73ms | 12.71ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 2.90ms | 3.05ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.79ms | 4.05ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.55ms | 5.34ms | 1.5× | 1.5% | PASS |
| mem_reads | `select_random_points` | 19.95ms | 18.62ms | 0.9× | 0.6% | PASS |
| mem_reads | `select_random_ranges` | 5.49ms | 5.35ms | 1.0× | 1.0% | PASS |
| mem_reads | `covering_index_scan` | 6.38ms | 9.22ms | 1.4× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 32.19ms | 32.08ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 10.50ms | 9.64ms | 0.9× | 1.7% | PASS |
| mem_reads | `index_join_scan` | 3.16ms | 5.92ms | 1.9× | 1.7% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 803.84ms | 0.8× | 0.9% | PASS |
| mem_reads | `table_scan` | 1.22s | 888.15ms | 0.7× | 0.9% | PASS |
| mem_reads | `oltp_read_only` | 124.75ms | 127.73ms | 1.0× | 1.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 192.44ms | 265.36ms | 1.4× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 15.41ms | 32.18ms | 2.1× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 57.44ms | 118.32ms | 2.1× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 42.14ms | 69.95ms | 1.7× | 1.9% | PASS |
| mem_writes | `oltp_delete_insert` | 47.41ms | 88.71ms | 1.9× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 24.70ms | 52.01ms | 2.1× | 1.4% | PASS |
| mem_writes | `types_delete_insert` | 33.47ms | 42.71ms | 1.3× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 83.27ms | 118.61ms | 1.4× | 1.6% | PASS |
| file_reads | `oltp_point_select` | 62.46ms | 38.10ms | 0.6× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 17.07ms | 15.57ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_sum_range` | 16.60ms | 14.15ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 3.41ms | 3.34ms | 1.0× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 4.34ms | 4.37ms | 1.0× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 7.00ms | 6.53ms | 0.9× | 1.5% | PASS |
| file_reads | `select_random_points` | 26.24ms | 21.14ms | 0.8× | 1.5% | PASS |
| file_reads | `select_random_ranges` | 9.16ms | 6.38ms | 0.7× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 9.85ms | 10.43ms | 1.1× | 0.6% | PASS |
| file_reads | `groupby_scan` | 33.52ms | 33.12ms | 1.0× | 0.8% | PASS |
| file_reads | `index_join` | 12.65ms | 10.37ms | 0.8× | 1.3% | PASS |
| file_reads | `index_join_scan` | 3.66ms | 6.26ms | 1.7× | 1.8% | PASS |
| file_reads | `types_table_scan` | 985.73ms | 786.35ms | 0.8× | 0.4% | PASS |
| file_reads | `table_scan` | 1.15s | 873.65ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_read_only` | 165.37ms | 135.84ms | 0.8× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 268.82ms | 340.70ms | 1.3× | 2.0% | PASS |
| file_writes | `oltp_insert` | 29.89ms | 56.45ms | 1.9× | 6.1% | PASS |
| file_writes | `oltp_update_index` | 161.46ms | 205.28ms | 1.3× | 2.8% | PASS |
| file_writes | `oltp_update_non_index` | 146.75ms | 130.44ms | 0.9× | 4.5% | PASS |
| file_writes | `oltp_delete_insert` | 165.43ms | 160.67ms | 1.0× | 2.7% | PASS |
| file_writes | `oltp_write_only` | 121.03ms | 111.97ms | 0.9× | 1.0% | PASS |
| file_writes | `types_delete_insert` | 121.22ms | 91.34ms | 0.8× | 7.0% | PASS |
| file_writes | `oltp_read_write` | 182.78ms | 180.41ms | 1.0× | 3.3% | PASS |
| ac_reads | `oltp_point_select` | 43.20ms | 38.72ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 15.28ms | 15.77ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_sum_range` | 14.77ms | 14.30ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_order_range` | 3.21ms | 3.36ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_distinct_range` | 4.14ms | 4.39ms | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 5.09ms | 6.53ms | 1.3× | 1.0% | PASS |
| ac_reads | `select_random_points` | 22.43ms | 20.18ms | 0.9× | 1.1% | PASS |
| ac_reads | `select_random_ranges` | 6.97ms | 6.26ms | 0.9× | 1.3% | PASS |
| ac_reads | `covering_index_scan` | 7.78ms | 10.45ms | 1.3× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 33.13ms | 33.05ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 11.63ms | 10.30ms | 0.9× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.52ms | 6.26ms | 1.8× | 1.3% | PASS |
| ac_reads | `types_table_scan` | 1.09s | 890.99ms | 0.8× | 1.8% | PASS |
| ac_reads | `table_scan` | 1.27s | 915.35ms | 0.7× | 1.4% | PASS |
| ac_reads | `oltp_read_only` | 134.29ms | 134.67ms | 1.0× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 30.11ms | 38.77ms | 1.3× | 2.1% | PASS |
| ac_writes | `oltp_insert_ac` | 32.20ms | 54.16ms | 1.7× | 3.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 32.37ms | 67.32ms | 2.1× | 2.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 29.62ms | 46.07ms | 1.6× | 2.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 32.31ms | 57.49ms | 1.8× | 2.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 32.13ms | 56.91ms | 1.8× | 3.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 31.00ms | 42.88ms | 1.4× | 2.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 36.97ms | 62.63ms | 1.7× | 2.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.55ms | 24.28ms | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_range_select` | 14.13ms | 15.23ms | 1.1× | 0.6% | PASS |
| mem_reads | `oltp_sum_range` | 13.61ms | 13.98ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 2.69ms | 2.81ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.37ms | 3.52ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.24ms | 4.33ms | 1.3× | 1.9% | PASS |
| mem_reads | `select_random_points` | 20.80ms | 21.34ms | 1.0× | 0.5% | PASS |
| mem_reads | `select_random_ranges` | 5.08ms | 5.88ms | 1.2× | 0.6% | PASS |
| mem_reads | `covering_index_scan` | 4.79ms | 6.81ms | 1.4× | 0.5% | PASS |
| mem_reads | `groupby_scan` | 24.99ms | 27.05ms | 1.1× | 0.4% | PASS |
| mem_reads | `index_join` | 5.70ms | 7.95ms | 1.4× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 2.87ms | 4.67ms | 1.6× | 3.0% | PASS |
| mem_reads | `types_table_scan` | 776.29ms | 558.87ms | 0.7× | 0.5% | PASS |
| mem_reads | `table_scan` | 899.54ms | 636.90ms | 0.7× | 2.5% | PASS |
| mem_reads | `oltp_read_only` | 101.86ms | 112.49ms | 1.1× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 152.02ms | 192.81ms | 1.3× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 12.45ms | 21.27ms | 1.7× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 46.54ms | 85.02ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 33.76ms | 53.04ms | 1.6× | 0.7% | PASS |
| mem_writes | `oltp_delete_insert` | 34.51ms | 61.70ms | 1.8× | 0.5% | PASS |
| mem_writes | `oltp_write_only` | 18.65ms | 34.72ms | 1.9× | 0.8% | PASS |
| mem_writes | `types_delete_insert` | 21.13ms | 30.79ms | 1.5× | 1.0% | PASS |
| mem_writes | `oltp_read_write` | 65.97ms | 95.06ms | 1.4× | 1.0% | PASS |
| file_reads | `oltp_point_select` | 43.62ms | 29.62ms | 0.7× | 0.5% | PASS |
| file_reads | `oltp_range_select` | 16.35ms | 15.88ms | 1.0× | 0.7% | PASS |
| file_reads | `oltp_sum_range` | 15.72ms | 14.53ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_order_range` | 2.92ms | 2.90ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.61ms | 3.63ms | 1.0× | 2.7% | PASS |
| file_reads | `oltp_index_scan` | 5.50ms | 4.99ms | 0.9× | 1.1% | PASS |
| file_reads | `select_random_points` | 23.16ms | 22.13ms | 1.0× | 0.6% | PASS |
| file_reads | `select_random_ranges` | 7.31ms | 6.37ms | 0.9× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 7.05ms | 7.36ms | 1.0× | 0.9% | PASS |
| file_reads | `groupby_scan` | 25.36ms | 27.18ms | 1.1× | 0.3% | PASS |
| file_reads | `index_join` | 7.08ms | 8.67ms | 1.2× | 1.2% | PASS |
| file_reads | `index_join_scan` | 3.17ms | 5.01ms | 1.6× | 1.9% | PASS |
| file_reads | `types_table_scan` | 775.21ms | 557.01ms | 0.7× | 0.4% | PASS |
| file_reads | `table_scan` | 890.54ms | 632.19ms | 0.7× | 1.1% | PASS |
| file_reads | `oltp_read_only` | 136.19ms | 120.65ms | 0.9× | 1.3% | PASS |
| file_writes | `oltp_bulk_insert` | 161.73ms | 200.78ms | 1.2× | 0.7% | PASS |
| file_writes | `oltp_insert` | 15.81ms | 24.88ms | 1.6× | 1.2% | PASS |
| file_writes | `oltp_update_index` | 60.81ms | 92.99ms | 1.5× | 2.2% | PASS |
| file_writes | `oltp_update_non_index` | 45.92ms | 57.84ms | 1.3× | 1.2% | PASS |
| file_writes | `oltp_delete_insert` | 47.51ms | 68.57ms | 1.4× | 1.4% | PASS |
| file_writes | `oltp_write_only` | 30.25ms | 43.30ms | 1.4× | 2.4% | PASS |
| file_writes | `types_delete_insert` | 29.51ms | 37.34ms | 1.3× | 1.8% | PASS |
| file_writes | `oltp_read_write` | 76.80ms | 101.36ms | 1.3× | 0.9% | PASS |
| ac_reads | `oltp_point_select` | 28.67ms | 29.47ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_range_select` | 15.11ms | 15.90ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_sum_range` | 14.75ms | 14.67ms | 1.0× | 0.5% | PASS |
| ac_reads | `oltp_order_range` | 2.86ms | 2.92ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 3.51ms | 3.62ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 4.17ms | 5.08ms | 1.2× | 1.7% | PASS |
| ac_reads | `select_random_points` | 21.86ms | 22.40ms | 1.0× | 0.8% | PASS |
| ac_reads | `select_random_ranges` | 5.93ms | 6.51ms | 1.1× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 5.68ms | 7.64ms | 1.3× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 25.38ms | 27.40ms | 1.1× | 0.4% | PASS |
| ac_reads | `index_join` | 6.37ms | 8.71ms | 1.4× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.17ms | 5.19ms | 1.6× | 2.5% | PASS |
| ac_reads | `types_table_scan` | 780.34ms | 559.47ms | 0.7× | 0.6% | PASS |
| ac_reads | `table_scan` | 894.27ms | 633.09ms | 0.7× | 1.4% | PASS |
| ac_reads | `oltp_read_only` | 109.83ms | 118.48ms | 1.1× | 1.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.68ms | 12.67ms | 1.5× | 1.7% | PASS |
| ac_writes | `oltp_insert_ac` | 9.66ms | 20.44ms | 2.1× | 1.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.20ms | 27.76ms | 2.7× | 1.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.72ms | 15.77ms | 1.8× | 1.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.46ms | 21.90ms | 2.3× | 1.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.09ms | 22.24ms | 2.2× | 4.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.51ms | 16.47ms | 1.9× | 2.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.44ms | 27.96ms | 2.1× | 2.8% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 23s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 31.54ms | 38.00ms | 83.0% | 1.2% | PASS |
| `status_dirty_many_tables` | 35.10ms | 42.00ms | 83.6% | 1.2% | PASS |
| `diff_regular_working_one_table` | 30.38ms | 33.00ms | 92.1% | 1.3% | PASS |
| `diff_regular_working_many_tables` | 39.71ms | 50.00ms | 79.4% | 0.9% | PASS |
| `diff_stat_working_many_tables` | 39.89ms | 48.00ms | 83.1% | 1.2% | PASS |
| `diff_schema_working_many_tables` | 40.05ms | 48.00ms | 83.4% | 1.0% | PASS |
| `branch_list_many_branches` | 23.07ms | 25.00ms | 92.3% | 1.6% | PASS |
| `branch_create_delete` | 25.36ms | 27.00ms | 93.9% | 1.6% | PASS |
| `at_literal_deep_history` | 24.71ms | 28.00ms | 88.3% | 1.2% | PASS |
| `diff_literal_deep_history` | 24.66ms | 28.00ms | 88.1% | 1.2% | PASS |
| `history_literal_deep_history` | 25.73ms | 30.00ms | 85.8% | 1.3% | PASS |
| `checkout_branch_clean` | 32.13ms | 43.00ms | 74.7% | 1.2% | PASS |
| `merge_data_no_conflicts` | 27.96ms | 33.00ms | 84.7% | 1.4% | PASS |
| `merge_data_secondary_index` | 851.12ms | 944.00ms | 90.2% | 0.3% | PASS |
| `merge_schema_no_conflicts` | 21.93ms | 24.00ms | 91.4% | 1.5% | PASS |
| `merge_data_conflicts` | 30.48ms | 33.00ms | 92.4% | 1.1% | PASS |
| `merge_data_conflicts_with_resolve` | 31.37ms | 34.00ms | 92.3% | 1.1% | PASS |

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
| copy_fsync | candidate | 56.779 | 55.375–60.024 | 38.132 | 1761.21 | 107968301 |
| push_initial | candidate | 502.357 | 499.177–506.020 | 482.451 | 199.06 | 107956807 |
| clone_initial | candidate | 525.450 | 523.359–529.447 | 502.658 | 190.31 | 108475105 |
| push_noop | candidate | 0.678 | 0.643–0.736 | 0.346 | — | 0 |
| fetch_noop | candidate | 0.162 | 0.152–0.187 | 0.164 | — | 0 |
| push_incremental | candidate | 64.693 | 63.806–66.230 | 61.487 | 15.46 | 7909775 |
| fetch_incremental | candidate | 77.143 | 76.067–78.484 | 74.276 | 12.96 | 7910084 |
| pull_fast_forward | candidate | 78.772 | 77.567–79.536 | 74.832 | 12.69 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.30 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.29 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.91 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.91 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.91 | 10.741 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.91 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.91 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 3998.281 | 3193.615–4145.542 | 523.909 | 250.11 | 1087718066 |
| push_initial | candidate | 5903.597 | 5687.811–6201.333 | 3021.880 | 169.39 | 1079566310 |
| clone_initial | candidate | 4340.801 | 4340.769–4703.302 | 3335.859 | 230.37 | 1102407396 |
| push_noop | candidate | 0.449 | 0.444–0.472 | 0.194 | — | 0 |
| fetch_noop | candidate | 0.084 | 0.083–0.100 | 0.086 | — | 0 |
| push_incremental | candidate | 178.858 | 177.455–181.728 | 177.277 | 5.59 | 15806003 |
| fetch_incremental | candidate | 185.559 | 184.666–185.633 | 181.816 | 5.39 | 15806513 |
| pull_fast_forward | candidate | 184.783 | 183.487–184.981 | 180.420 | 5.41 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 136.60 | 2091.294 | 1087.622 | 263355 | 20541 |
| clone_initial | candidate | 131.59 | 2178.092 | 1133.868 | 284021 | 32259 |
| push_noop | candidate | 44.17 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.17 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.30 | 46.276 | 15.928 | 10002 | 313 |
| fetch_incremental | candidate | 50.71 | 61.856 | 15.928 | 13801 | 313 |
| pull_fast_forward | candidate | 50.56 | 61.859 | 16.978 | 13817 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
