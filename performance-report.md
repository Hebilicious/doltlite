# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-01 00:38 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261122.23.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/46531022929)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.08× | 1.4% | **PASS** |
| Writes | 1.62× | 1.3% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.81× | 1.1% | **PASS** |
| Writes | 0.99× | 6.1% | **PASS** |
| Autocommit writes | 1.99× | 12.9% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.11× | 1.3% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.02× | 1.9% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.02× | 2.4% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.16× | 0.8% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.54× | 1.3% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.63× | 1.8% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.63× | 2.8% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.66× | 1.0% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.77× | 1.1% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.76× | 1.1% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.76× | 1.5% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.97× | 0.7% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 0.91× | 14.1% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 0.95× | 10.2% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.03× | 4.4% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.05× | 3.3% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.01× | 1.0% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 0.94× | 1.3% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 0.95× | 2.0% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.10× | 0.8% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.31× | 52.0% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.35× | 30.6% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 1.61× | 2.4% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 1.68× | 2.5% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.95ms | 22.19ms | 1.2× | 1.9% | PASS |
| mem_reads | `oltp_range_select` | 8.36ms | 9.12ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_sum_range` | 7.48ms | 8.46ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 2.16ms | 2.30ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 3.02ms | 3.15ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.07ms | 3.87ms | 1.3× | 1.9% | PASS |
| mem_reads | `select_random_points` | 10.10ms | 9.01ms | 0.9× | 1.4% | PASS |
| mem_reads | `select_random_ranges` | 3.59ms | 3.63ms | 1.0× | 1.6% | PASS |
| mem_reads | `covering_index_scan` | 5.89ms | 7.61ms | 1.3× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 24.98ms | 26.61ms | 1.1× | 0.8% | PASS |
| mem_reads | `index_join` | 4.48ms | 6.06ms | 1.4× | 0.9% | PASS |
| mem_reads | `index_join_scan` | 2.62ms | 4.32ms | 1.6× | 1.3% | PASS |
| mem_reads | `types_table_scan` | 842.35ms | 647.61ms | 0.8× | 0.4% | PASS |
| mem_reads | `table_scan` | 951.95ms | 729.31ms | 0.8× | 0.5% | PASS |
| mem_reads | `oltp_read_only` | 80.85ms | 89.33ms | 1.1× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 141.10ms | 205.91ms | 1.5× | 1.3% | PASS |
| mem_writes | `oltp_insert` | 12.20ms | 19.81ms | 1.6× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 40.35ms | 69.79ms | 1.7× | 1.3% | PASS |
| mem_writes | `oltp_update_non_index` | 28.38ms | 42.19ms | 1.5× | 1.4% | PASS |
| mem_writes | `oltp_delete_insert` | 35.80ms | 55.32ms | 1.5× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 17.86ms | 32.84ms | 1.8× | 1.3% | PASS |
| mem_writes | `types_delete_insert` | 19.48ms | 23.24ms | 1.2× | 1.3% | PASS |
| mem_writes | `oltp_read_write` | 50.75ms | 74.46ms | 1.5× | 1.3% | PASS |
| file_reads | `oltp_point_select` | 88.78ms | 38.76ms | 0.4× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 15.94ms | 11.10ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_sum_range` | 15.07ms | 10.48ms | 0.7× | 1.5% | PASS |
| file_reads | `oltp_order_range` | 2.99ms | 2.62ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 3.85ms | 3.45ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 10.40ms | 6.01ms | 0.6× | 1.2% | PASS |
| file_reads | `select_random_points` | 17.90ms | 11.12ms | 0.6× | 1.7% | PASS |
| file_reads | `select_random_ranges` | 10.83ms | 5.50ms | 0.5× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 13.32ms | 9.68ms | 0.7× | 1.1% | PASS |
| file_reads | `groupby_scan` | 25.85ms | 27.13ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 8.51ms | 7.64ms | 0.9× | 0.9% | PASS |
| file_reads | `index_join_scan` | 3.49ms | 4.66ms | 1.3× | 1.1% | PASS |
| file_reads | `types_table_scan` | 842.41ms | 650.76ms | 0.8× | 0.5% | PASS |
| file_reads | `table_scan` | 953.27ms | 727.39ms | 0.8× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 181.51ms | 112.73ms | 0.6× | 0.5% | PASS |
| file_writes | `oltp_bulk_insert` | 200.12ms | 259.28ms | 1.3× | 6.2% | PASS |
| file_writes | `oltp_insert` | 29.65ms | 31.69ms | 1.1× | 15.0% | PASS |
| file_writes | `oltp_update_index` | 137.34ms | 126.32ms | 0.9× | 4.3% | PASS |
| file_writes | `oltp_update_non_index` | 125.96ms | 84.83ms | 0.7× | 13.1% | PASS |
| file_writes | `oltp_delete_insert` | 127.02ms | 104.95ms | 0.8× | 11.7% | PASS |
| file_writes | `oltp_write_only` | 92.67ms | 84.84ms | 0.9× | 17.7% | PASS |
| file_writes | `types_delete_insert` | 80.52ms | 57.98ms | 0.7× | 23.7% | PASS |
| file_writes | `oltp_read_write` | 141.95ms | 122.13ms | 0.9× | 20.1% | PASS |
| ac_reads | `oltp_point_select` | 42.62ms | 38.95ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 11.66ms | 11.20ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 10.45ms | 10.48ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_order_range` | 2.61ms | 2.63ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_distinct_range` | 3.41ms | 3.47ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_index_scan` | 5.85ms | 6.04ms | 1.0× | 0.9% | PASS |
| ac_reads | `select_random_points` | 13.31ms | 11.19ms | 0.8× | 1.2% | PASS |
| ac_reads | `select_random_ranges` | 6.25ms | 5.49ms | 0.9× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 8.68ms | 9.73ms | 1.1× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 25.38ms | 27.08ms | 1.1× | 0.7% | PASS |
| ac_reads | `index_join` | 6.16ms | 7.67ms | 1.2× | 0.9% | PASS |
| ac_reads | `index_join_scan` | 3.08ms | 4.68ms | 1.5× | 1.4% | PASS |
| ac_reads | `types_table_scan` | 846.03ms | 652.97ms | 0.8× | 0.6% | PASS |
| ac_reads | `table_scan` | 980.31ms | 733.25ms | 0.7× | 1.1% | PASS |
| ac_reads | `oltp_read_only` | 118.55ms | 114.17ms | 1.0× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.97ms | 30.96ms | 1.4× | 35.6% | PASS |
| ac_writes | `oltp_insert_ac` | 29.08ms | 72.01ms | 2.5× | 55.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 36.03ms | 113.64ms | 3.2× | 68.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.05ms | 41.75ms | 1.9× | 26.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 27.38ms | 76.88ms | 2.8× | 54.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 28.15ms | 70.84ms | 2.5× | 49.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.60ms | 56.13ms | 2.4× | 61.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 39.89ms | 90.30ms | 2.3× | 41.6% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.60ms | 29.09ms | 1.0× | 3.1% | PASS |
| mem_reads | `oltp_range_select` | 15.22ms | 12.32ms | 0.8× | 3.0% | PASS |
| mem_reads | `oltp_sum_range` | 13.16ms | 12.00ms | 0.9× | 3.0% | PASS |
| mem_reads | `oltp_order_range` | 2.81ms | 2.74ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.69ms | 3.58ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.23ms | 4.87ms | 1.5× | 1.5% | PASS |
| mem_reads | `select_random_points` | 19.05ms | 16.37ms | 0.9× | 5.4% | PASS |
| mem_reads | `select_random_ranges` | 5.43ms | 4.95ms | 0.9× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 6.00ms | 8.12ms | 1.4× | 1.0% | PASS |
| mem_reads | `groupby_scan` | 29.07ms | 29.21ms | 1.0× | 1.0% | PASS |
| mem_reads | `index_join` | 9.26ms | 7.55ms | 0.8× | 2.9% | PASS |
| mem_reads | `index_join_scan` | 3.23ms | 5.35ms | 1.7× | 1.9% | PASS |
| mem_reads | `types_table_scan` | 943.47ms | 751.59ms | 0.8× | 2.0% | PASS |
| mem_reads | `table_scan` | 1.14s | 838.73ms | 0.7× | 2.1% | PASS |
| mem_reads | `oltp_read_only` | 111.69ms | 107.86ms | 1.0× | 1.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 191.38ms | 257.59ms | 1.3× | 1.1% | PASS |
| mem_writes | `oltp_insert` | 14.42ms | 29.79ms | 2.1× | 1.4% | PASS |
| mem_writes | `oltp_update_index` | 54.77ms | 105.71ms | 1.9× | 1.7% | PASS |
| mem_writes | `oltp_update_non_index` | 42.33ms | 66.29ms | 1.6× | 1.8% | PASS |
| mem_writes | `oltp_delete_insert` | 46.63ms | 78.54ms | 1.7× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 24.32ms | 45.99ms | 1.9× | 2.2% | PASS |
| mem_writes | `types_delete_insert` | 32.85ms | 38.02ms | 1.2× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 77.29ms | 103.33ms | 1.3× | 1.9% | PASS |
| file_reads | `oltp_point_select` | 100.11ms | 45.52ms | 0.5× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 21.70ms | 14.04ms | 0.6× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 20.49ms | 13.66ms | 0.7× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 3.69ms | 3.03ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 4.54ms | 3.84ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 10.59ms | 6.91ms | 0.7× | 1.0% | PASS |
| file_reads | `select_random_points` | 27.32ms | 18.39ms | 0.7× | 2.8% | PASS |
| file_reads | `select_random_ranges` | 12.98ms | 6.80ms | 0.5× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 13.39ms | 10.06ms | 0.8× | 0.9% | PASS |
| file_reads | `groupby_scan` | 30.67ms | 29.69ms | 1.0× | 0.8% | PASS |
| file_reads | `index_join` | 13.44ms | 9.22ms | 0.7× | 2.2% | PASS |
| file_reads | `index_join_scan` | 4.06ms | 5.68ms | 1.4× | 1.4% | PASS |
| file_reads | `types_table_scan` | 880.86ms | 729.02ms | 0.8× | 0.8% | PASS |
| file_reads | `table_scan` | 1.01s | 803.43ms | 0.8× | 0.8% | PASS |
| file_reads | `oltp_read_only` | 212.37ms | 130.91ms | 0.6× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 293.52ms | 338.21ms | 1.2× | 7.9% | PASS |
| file_writes | `oltp_insert` | 35.74ms | 54.57ms | 1.5× | 20.5% | PASS |
| file_writes | `oltp_update_index` | 183.59ms | 200.33ms | 1.1× | 10.3% | PASS |
| file_writes | `oltp_update_non_index` | 167.16ms | 139.20ms | 0.8× | 13.6% | PASS |
| file_writes | `oltp_delete_insert` | 192.99ms | 153.44ms | 0.8× | 6.7% | PASS |
| file_writes | `oltp_write_only` | 140.36ms | 105.56ms | 0.8× | 10.1% | PASS |
| file_writes | `types_delete_insert` | 162.96ms | 89.35ms | 0.5× | 14.7% | PASS |
| file_writes | `oltp_read_write` | 191.19ms | 165.74ms | 0.9× | 6.0% | PASS |
| ac_reads | `oltp_point_select` | 54.50ms | 46.04ms | 0.8× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 17.70ms | 14.33ms | 0.8× | 2.2% | PASS |
| ac_reads | `oltp_sum_range` | 16.30ms | 13.98ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_order_range` | 3.32ms | 3.03ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.14ms | 3.85ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 6.05ms | 6.96ms | 1.2× | 0.9% | PASS |
| ac_reads | `select_random_points` | 21.53ms | 18.52ms | 0.9× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 8.42ms | 6.79ms | 0.8× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 8.82ms | 10.06ms | 1.1× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 29.83ms | 29.56ms | 1.0× | 1.3% | PASS |
| ac_reads | `index_join` | 11.29ms | 9.12ms | 0.8× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 3.66ms | 5.64ms | 1.5× | 1.5% | PASS |
| ac_reads | `types_table_scan` | 884.80ms | 735.79ms | 0.8× | 1.2% | PASS |
| ac_reads | `table_scan` | 1.10s | 832.88ms | 0.8× | 5.1% | PASS |
| ac_reads | `oltp_read_only` | 147.75ms | 131.76ms | 0.9× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.86ms | 33.92ms | 1.6× | 35.9% | PASS |
| ac_writes | `oltp_insert_ac` | 23.12ms | 48.10ms | 2.1× | 30.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.38ms | 82.23ms | 3.1× | 20.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.42ms | 48.75ms | 2.4× | 30.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 29.46ms | 78.23ms | 2.7× | 30.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 27.64ms | 74.35ms | 2.7× | 29.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 33.02ms | 66.58ms | 2.0× | 75.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 33.97ms | 77.26ms | 2.3× | 38.6% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.79ms | 22.41ms | 0.9× | 2.4% | PASS |
| mem_reads | `oltp_range_select` | 10.63ms | 9.23ms | 0.9× | 2.4% | PASS |
| mem_reads | `oltp_sum_range` | 9.38ms | 8.57ms | 0.9× | 2.1% | PASS |
| mem_reads | `oltp_order_range` | 2.03ms | 2.03ms | 1.0× | 2.4% | PASS |
| mem_reads | `oltp_distinct_range` | 2.53ms | 2.48ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_index_scan` | 2.42ms | 3.76ms | 1.6× | 4.2% | PASS |
| mem_reads | `select_random_points` | 14.42ms | 12.50ms | 0.9× | 5.2% | PASS |
| mem_reads | `select_random_ranges` | 4.13ms | 3.70ms | 0.9× | 2.6% | PASS |
| mem_reads | `covering_index_scan` | 3.90ms | 5.67ms | 1.5× | 4.1% | PASS |
| mem_reads | `groupby_scan` | 20.40ms | 18.89ms | 0.9× | 1.3% | PASS |
| mem_reads | `index_join` | 7.27ms | 5.83ms | 0.8× | 3.9% | PASS |
| mem_reads | `index_join_scan` | 2.60ms | 4.46ms | 1.7× | 3.1% | PASS |
| mem_reads | `types_table_scan` | 644.52ms | 460.48ms | 0.7× | 0.6% | PASS |
| mem_reads | `table_scan` | 734.67ms | 524.52ms | 0.7× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 80.53ms | 73.58ms | 0.9× | 5.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 138.50ms | 189.92ms | 1.4× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 10.74ms | 22.55ms | 2.1× | 1.3% | PASS |
| mem_writes | `oltp_update_index` | 44.31ms | 86.61ms | 2.0× | 3.8% | PASS |
| mem_writes | `oltp_update_non_index` | 33.51ms | 48.92ms | 1.5× | 3.0% | PASS |
| mem_writes | `oltp_delete_insert` | 33.29ms | 58.79ms | 1.8× | 2.0% | PASS |
| mem_writes | `oltp_write_only` | 18.01ms | 34.71ms | 1.9× | 2.7% | PASS |
| mem_writes | `types_delete_insert` | 24.45ms | 27.62ms | 1.1× | 3.6% | PASS |
| mem_writes | `oltp_read_write` | 55.65ms | 74.76ms | 1.3× | 4.3% | PASS |
| file_reads | `oltp_point_select` | 75.50ms | 35.30ms | 0.5× | 1.5% | PASS |
| file_reads | `oltp_range_select` | 15.84ms | 10.61ms | 0.7× | 2.8% | PASS |
| file_reads | `oltp_sum_range` | 15.02ms | 10.32ms | 0.7× | 2.2% | PASS |
| file_reads | `oltp_order_range` | 2.77ms | 2.31ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_distinct_range` | 3.20ms | 2.75ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_index_scan` | 8.00ms | 5.54ms | 0.7× | 1.5% | PASS |
| file_reads | `select_random_points` | 19.90ms | 13.80ms | 0.7× | 2.2% | PASS |
| file_reads | `select_random_ranges` | 9.56ms | 5.16ms | 0.5× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 9.58ms | 7.52ms | 0.8× | 1.5% | PASS |
| file_reads | `groupby_scan` | 21.15ms | 19.16ms | 0.9× | 1.4% | PASS |
| file_reads | `index_join` | 10.48ms | 7.47ms | 0.7× | 2.9% | PASS |
| file_reads | `index_join_scan` | 3.17ms | 4.59ms | 1.4× | 1.5% | PASS |
| file_reads | `types_table_scan` | 646.23ms | 462.90ms | 0.7× | 0.9% | PASS |
| file_reads | `table_scan` | 734.89ms | 531.15ms | 0.7× | 0.8% | PASS |
| file_reads | `oltp_read_only` | 147.49ms | 91.06ms | 0.6× | 1.3% | PASS |
| file_writes | `oltp_bulk_insert` | 201.84ms | 250.91ms | 1.2× | 5.1% | PASS |
| file_writes | `oltp_insert` | 19.10ms | 37.03ms | 1.9× | 0.7% | PASS |
| file_writes | `oltp_update_index` | 141.30ms | 160.37ms | 1.1× | 4.1% | PASS |
| file_writes | `oltp_update_non_index` | 124.15ms | 105.81ms | 0.9× | 4.7% | PASS |
| file_writes | `oltp_delete_insert` | 147.83ms | 126.68ms | 0.9× | 3.5% | PASS |
| file_writes | `oltp_write_only` | 110.49ms | 82.93ms | 0.8× | 4.0% | PASS |
| file_writes | `types_delete_insert` | 109.25ms | 66.04ms | 0.6× | 6.9% | PASS |
| file_writes | `oltp_read_write` | 150.66ms | 127.51ms | 0.8× | 5.0% | PASS |
| ac_reads | `oltp_point_select` | 40.92ms | 35.59ms | 0.9× | 2.0% | PASS |
| ac_reads | `oltp_range_select` | 12.23ms | 10.55ms | 0.9× | 2.5% | PASS |
| ac_reads | `oltp_sum_range` | 11.62ms | 10.17ms | 0.9× | 2.2% | PASS |
| ac_reads | `oltp_order_range` | 2.40ms | 2.27ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 2.86ms | 2.71ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 4.68ms | 5.55ms | 1.2× | 1.2% | PASS |
| ac_reads | `select_random_points` | 16.47ms | 13.95ms | 0.8× | 4.3% | PASS |
| ac_reads | `select_random_ranges` | 6.29ms | 5.18ms | 0.8× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 6.22ms | 7.56ms | 1.2× | 1.4% | PASS |
| ac_reads | `groupby_scan` | 21.04ms | 19.28ms | 0.9× | 1.0% | PASS |
| ac_reads | `index_join` | 8.98ms | 7.57ms | 0.8× | 3.4% | PASS |
| ac_reads | `index_join_scan` | 2.93ms | 4.63ms | 1.6× | 1.5% | PASS |
| ac_reads | `types_table_scan` | 682.15ms | 496.25ms | 0.7× | 2.1% | PASS |
| ac_reads | `table_scan` | 767.02ms | 546.84ms | 0.7× | 2.7% | PASS |
| ac_reads | `oltp_read_only` | 104.94ms | 93.36ms | 0.9× | 2.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 25.60ms | 29.75ms | 1.2× | 2.3% | PASS |
| ac_writes | `oltp_insert_ac` | 27.81ms | 40.80ms | 1.5× | 2.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.13ms | 59.80ms | 2.1× | 3.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.94ms | 34.42ms | 1.4× | 2.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 27.52ms | 45.76ms | 1.7× | 1.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.88ms | 45.11ms | 1.7× | 2.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.20ms | 35.30ms | 1.7× | 2.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.08ms | 48.11ms | 1.6× | 3.0% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.21ms | 31.33ms | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_range_select` | 17.12ms | 20.35ms | 1.2× | 0.7% | PASS |
| mem_reads | `oltp_sum_range` | 15.80ms | 18.16ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 3.32ms | 3.66ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_distinct_range` | 4.24ms | 4.66ms | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_index_scan` | 3.98ms | 5.26ms | 1.3× | 1.4% | PASS |
| mem_reads | `select_random_points` | 25.57ms | 26.26ms | 1.0× | 0.8% | PASS |
| mem_reads | `select_random_ranges` | 6.26ms | 7.24ms | 1.2× | 1.0% | PASS |
| mem_reads | `covering_index_scan` | 6.33ms | 9.18ms | 1.5× | 0.6% | PASS |
| mem_reads | `groupby_scan` | 34.71ms | 36.44ms | 1.0× | 0.5% | PASS |
| mem_reads | `index_join` | 6.94ms | 9.97ms | 1.4× | 0.7% | PASS |
| mem_reads | `index_join_scan` | 3.39ms | 5.61ms | 1.7× | 1.0% | PASS |
| mem_reads | `types_table_scan` | 988.29ms | 757.40ms | 0.8× | 0.8% | PASS |
| mem_reads | `table_scan` | 1.15s | 841.47ms | 0.7× | 1.7% | PASS |
| mem_reads | `oltp_read_only` | 133.22ms | 149.86ms | 1.1× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 201.56ms | 257.97ms | 1.3× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 16.10ms | 28.12ms | 1.7× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 56.47ms | 103.62ms | 1.8× | 1.3% | PASS |
| mem_writes | `oltp_update_non_index` | 41.51ms | 66.77ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 41.70ms | 77.03ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 22.30ms | 44.68ms | 2.0× | 1.3% | PASS |
| mem_writes | `types_delete_insert` | 26.49ms | 39.42ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 83.77ms | 122.85ms | 1.5× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 57.22ms | 37.81ms | 0.7× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 20.60ms | 21.16ms | 1.0× | 0.7% | PASS |
| file_reads | `oltp_sum_range` | 19.50ms | 19.18ms | 1.0× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 3.76ms | 3.84ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 4.69ms | 4.82ms | 1.0× | 0.7% | PASS |
| file_reads | `oltp_index_scan` | 7.26ms | 6.24ms | 0.9× | 1.0% | PASS |
| file_reads | `select_random_points` | 29.40ms | 27.57ms | 0.9× | 0.8% | PASS |
| file_reads | `select_random_ranges` | 9.58ms | 8.19ms | 0.9× | 0.7% | PASS |
| file_reads | `covering_index_scan` | 9.60ms | 10.19ms | 1.1× | 0.7% | PASS |
| file_reads | `groupby_scan` | 35.45ms | 36.83ms | 1.0× | 0.3% | PASS |
| file_reads | `index_join` | 8.98ms | 10.79ms | 1.2× | 0.8% | PASS |
| file_reads | `index_join_scan` | 3.85ms | 5.92ms | 1.5× | 1.5% | PASS |
| file_reads | `types_table_scan` | 1.01s | 763.19ms | 0.8× | 1.1% | PASS |
| file_reads | `table_scan` | 1.33s | 879.87ms | 0.7× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 179.77ms | 160.90ms | 0.9× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 253.67ms | 319.18ms | 1.3× | 2.7% | PASS |
| file_writes | `oltp_insert` | 30.16ms | 42.01ms | 1.4× | 9.1% | PASS |
| file_writes | `oltp_update_index` | 161.25ms | 173.13ms | 1.1× | 2.3% | PASS |
| file_writes | `oltp_update_non_index` | 138.60ms | 120.47ms | 0.9× | 4.3% | PASS |
| file_writes | `oltp_delete_insert` | 130.94ms | 129.57ms | 1.0× | 0.5% | PASS |
| file_writes | `oltp_write_only` | 91.21ms | 89.27ms | 1.0× | 0.6% | PASS |
| file_writes | `types_delete_insert` | 90.29ms | 72.81ms | 0.8× | 3.8% | PASS |
| file_writes | `oltp_read_write` | 161.37ms | 171.01ms | 1.1× | 5.5% | PASS |
| ac_reads | `oltp_point_select` | 37.81ms | 38.16ms | 1.0× | 0.5% | PASS |
| ac_reads | `oltp_range_select` | 18.73ms | 21.25ms | 1.1× | 0.7% | PASS |
| ac_reads | `oltp_sum_range` | 17.53ms | 19.25ms | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_order_range` | 3.54ms | 3.83ms | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_distinct_range` | 4.46ms | 4.87ms | 1.1× | 0.7% | PASS |
| ac_reads | `oltp_index_scan` | 5.35ms | 6.28ms | 1.2× | 0.7% | PASS |
| ac_reads | `select_random_points` | 27.32ms | 27.45ms | 1.0× | 0.9% | PASS |
| ac_reads | `select_random_ranges` | 7.52ms | 8.16ms | 1.1× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 7.58ms | 10.21ms | 1.3× | 0.5% | PASS |
| ac_reads | `groupby_scan` | 35.05ms | 36.76ms | 1.0× | 0.4% | PASS |
| ac_reads | `index_join` | 7.95ms | 10.67ms | 1.3× | 0.9% | PASS |
| ac_reads | `index_join_scan` | 3.67ms | 5.90ms | 1.6× | 0.9% | PASS |
| ac_reads | `types_table_scan` | 987.49ms | 759.38ms | 0.8× | 1.5% | PASS |
| ac_reads | `table_scan` | 1.26s | 856.48ms | 0.7× | 2.2% | PASS |
| ac_reads | `oltp_read_only` | 145.30ms | 157.86ms | 1.1× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 28.64ms | 38.82ms | 1.4× | 2.6% | PASS |
| ac_writes | `oltp_insert_ac` | 30.63ms | 52.28ms | 1.7× | 1.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 32.09ms | 64.72ms | 2.0× | 2.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 28.76ms | 45.03ms | 1.6× | 3.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 30.13ms | 55.04ms | 1.8× | 2.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 30.57ms | 53.97ms | 1.8× | 1.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 29.33ms | 43.00ms | 1.5× | 5.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 35.48ms | 62.04ms | 1.7× | 2.3% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 48s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 22.73ms | 38.00ms | 59.8% | 1.1% | PASS |
| `status_dirty_many_tables` | 25.40ms | 42.00ms | 60.5% | 1.1% | PASS |
| `diff_regular_working_one_table` | 21.70ms | 33.00ms | 65.7% | 0.9% | PASS |
| `diff_regular_working_many_tables` | 28.67ms | 50.00ms | 57.3% | 1.0% | PASS |
| `diff_stat_working_many_tables` | 28.19ms | 48.00ms | 58.7% | 1.1% | PASS |
| `diff_schema_working_many_tables` | 28.48ms | 48.00ms | 59.3% | 1.0% | PASS |
| `branch_list_many_branches` | 15.64ms | 25.00ms | 62.5% | 1.6% | PASS |
| `branch_create_delete` | 16.93ms | 27.00ms | 62.7% | 1.2% | PASS |
| `at_literal_deep_history` | 16.77ms | 28.00ms | 59.9% | 1.5% | PASS |
| `diff_literal_deep_history` | 16.77ms | 28.00ms | 59.9% | 1.3% | PASS |
| `history_literal_deep_history` | 17.40ms | 30.00ms | 58.0% | 1.2% | PASS |
| `checkout_branch_clean` | 21.75ms | 43.00ms | 50.6% | 1.2% | PASS |
| `merge_data_no_conflicts` | 18.03ms | 33.00ms | 54.6% | 0.8% | PASS |
| `merge_data_secondary_index` | 612.74ms | 944.00ms | 64.9% | 1.1% | PASS |
| `merge_schema_no_conflicts` | 14.60ms | 24.00ms | 60.8% | 1.5% | PASS |
| `merge_data_conflicts` | 20.20ms | 33.00ms | 61.2% | 0.9% | PASS |
| `merge_data_conflicts_with_resolve` | 21.06ms | 34.00ms | 61.9% | 1.0% | PASS |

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
| copy_fsync | candidate | 48.511 | 47.093–65.660 | 44.966 | 2061.39 | 107968301 |
| push_initial | candidate | 305.278 | 303.550–327.207 | 303.899 | 327.57 | 107956807 |
| clone_initial | candidate | 343.117 | 340.813–348.262 | 333.179 | 291.45 | 108475105 |
| push_noop | candidate | 0.406 | 0.382–0.457 | 0.210 | — | 0 |
| fetch_noop | candidate | 0.081 | 0.080–0.104 | 0.082 | — | 0 |
| push_incremental | candidate | 44.429 | 41.850–45.443 | 42.911 | 22.51 | 7909775 |
| fetch_incremental | candidate | 48.833 | 48.581–49.713 | 47.497 | 20.48 | 7910084 |
| pull_fast_forward | candidate | 50.252 | 49.789–51.361 | 48.979 | 19.90 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.45 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.41 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.43 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.43 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.43 | 10.738 | 7.910 | 1374 | 125 |
| fetch_incremental | candidate | 41.43 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.43 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 4107.157 | 3417.583–4146.777 | 521.785 | 243.48 | 1087718066 |
| push_initial | candidate | 5701.537 | 5611.834–5825.969 | 3006.858 | 175.39 | 1079566310 |
| clone_initial | candidate | 4695.397 | 4677.472–4882.499 | 3402.550 | 212.97 | 1102407396 |
| push_noop | candidate | 0.448 | 0.401–0.459 | 0.205 | — | 0 |
| fetch_noop | candidate | 0.083 | 0.075–0.084 | 0.084 | — | 0 |
| push_incremental | candidate | 180.830 | 172.883–182.801 | 177.712 | 5.53 | 15806003 |
| fetch_incremental | candidate | 184.011 | 179.824–185.325 | 181.110 | 5.43 | 15806513 |
| pull_fast_forward | candidate | 185.797 | 184.029–187.311 | 181.994 | 5.38 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.81 | 2091.162 | 1087.622 | 263323 | 20541 |
| clone_initial | candidate | 132.01 | 2177.961 | 1133.868 | 283989 | 32259 |
| push_noop | candidate | 44.23 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.23 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.42 | 46.320 | 15.928 | 10013 | 313 |
| fetch_incremental | candidate | 50.55 | 61.892 | 15.928 | 13810 | 313 |
| pull_fast_forward | candidate | 50.67 | 61.895 | 16.978 | 13826 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
