# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-23 18:33 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/51386154887)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.10× | 1.4% | **PASS** |
| Writes | 1.67× | 1.2% | **FAIL** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.83× | 1.2% | **PASS** |
| Writes | 1.13× | 2.0% | **PASS** |
| Autocommit writes | 1.85× | 4.3% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.14× | 2.1% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.12× | 1.1% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.05× | 0.8% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.11× | 2.2% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.63× | 1.6% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.81× | 1.2% | **FAIL** |
| In-memory | Writes | blobpk | 8 | 55 | 1.64× | 0.6% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.58× | 1.8% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.80× | 1.2% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.94× | 1.6% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.77× | 1.1% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.82× | 1.2% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.22× | 1.5% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.28× | 3.0% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.04× | 4.3% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.00× | 3.6% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.04× | 1.5% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.08× | 1.6% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 0.97× | 0.8% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.04× | 1.4% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 1.99× | 4.3% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.07× | 4.2% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 1.81× | 5.8% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 1.52× | 3.4% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.23ms | 28.99ms | 1.1× | 2.2% | PASS |
| mem_reads | `oltp_range_select` | 10.72ms | 11.88ms | 1.1× | 2.3% | PASS |
| mem_reads | `oltp_sum_range` | 9.83ms | 11.14ms | 1.1× | 2.2% | PASS |
| mem_reads | `oltp_order_range` | 2.61ms | 2.90ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_distinct_range` | 3.71ms | 4.03ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.98ms | 5.34ms | 1.3× | 1.7% | PASS |
| mem_reads | `select_random_points` | 13.41ms | 11.60ms | 0.9× | 3.1% | PASS |
| mem_reads | `select_random_ranges` | 4.65ms | 4.98ms | 1.1× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 7.71ms | 10.78ms | 1.4× | 1.6% | PASS |
| mem_reads | `groupby_scan` | 30.27ms | 32.06ms | 1.1× | 1.0% | PASS |
| mem_reads | `index_join` | 5.82ms | 8.72ms | 1.5× | 2.2% | PASS |
| mem_reads | `index_join_scan` | 3.30ms | 5.61ms | 1.7× | 4.1% | PASS |
| mem_reads | `types_table_scan` | 1.08s | 770.15ms | 0.7× | 1.6% | PASS |
| mem_reads | `table_scan` | 1.19s | 877.08ms | 0.7× | 2.4% | PASS |
| mem_reads | `oltp_read_only` | 106.42ms | 118.68ms | 1.1× | 2.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 183.12ms | 275.37ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 15.78ms | 27.51ms | 1.7× | 1.4% | PASS |
| mem_writes | `oltp_update_index` | 52.55ms | 96.25ms | 1.8× | 1.9% | PASS |
| mem_writes | `oltp_update_non_index` | 35.45ms | 56.12ms | 1.6× | 1.7% | PASS |
| mem_writes | `oltp_delete_insert` | 45.65ms | 74.73ms | 1.6× | 1.5% | PASS |
| mem_writes | `oltp_write_only` | 23.08ms | 45.94ms | 2.0× | 2.2% | PASS |
| mem_writes | `types_delete_insert` | 25.61ms | 33.35ms | 1.3× | 1.8% | PASS |
| mem_writes | `oltp_read_write` | 73.29ms | 107.47ms | 1.5× | 1.0% | PASS |
| file_reads | `oltp_point_select` | 95.27ms | 47.30ms | 0.5× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 17.57ms | 13.58ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 16.80ms | 12.99ms | 0.8× | 2.3% | PASS |
| file_reads | `oltp_order_range` | 3.47ms | 3.16ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 4.62ms | 4.30ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 11.70ms | 7.57ms | 0.6× | 1.3% | PASS |
| file_reads | `select_random_points` | 22.84ms | 14.06ms | 0.6× | 1.9% | PASS |
| file_reads | `select_random_ranges` | 12.04ms | 7.04ms | 0.6× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 15.65ms | 13.05ms | 0.8× | 0.9% | PASS |
| file_reads | `groupby_scan` | 31.30ms | 32.59ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 10.35ms | 10.12ms | 1.0× | 1.7% | PASS |
| file_reads | `index_join_scan` | 4.48ms | 6.06ms | 1.4× | 3.5% | PASS |
| file_reads | `types_table_scan` | 1.10s | 790.09ms | 0.7× | 0.5% | PASS |
| file_reads | `table_scan` | 1.25s | 887.80ms | 0.7× | 1.0% | PASS |
| file_reads | `oltp_read_only` | 213.64ms | 148.44ms | 0.7× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 198.19ms | 288.19ms | 1.5× | 1.0% | PASS |
| file_writes | `oltp_insert` | 22.99ms | 30.86ms | 1.3× | 1.6% | PASS |
| file_writes | `oltp_update_index` | 82.68ms | 110.61ms | 1.3× | 1.3% | PASS |
| file_writes | `oltp_update_non_index` | 61.64ms | 64.46ms | 1.0× | 1.1% | PASS |
| file_writes | `oltp_delete_insert` | 71.26ms | 86.12ms | 1.2× | 1.6% | PASS |
| file_writes | `oltp_write_only` | 46.80ms | 55.80ms | 1.2× | 1.9% | PASS |
| file_writes | `types_delete_insert` | 41.94ms | 40.29ms | 1.0× | 1.5% | PASS |
| file_writes | `oltp_read_write` | 98.92ms | 117.97ms | 1.2× | 1.5% | PASS |
| ac_reads | `oltp_point_select` | 48.53ms | 47.33ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 13.29ms | 13.68ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 12.23ms | 13.07ms | 1.1× | 1.8% | PASS |
| ac_reads | `oltp_order_range` | 3.02ms | 3.17ms | 1.1× | 1.8% | PASS |
| ac_reads | `oltp_distinct_range` | 4.07ms | 4.29ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 6.79ms | 7.42ms | 1.1× | 1.8% | PASS |
| ac_reads | `select_random_points` | 16.98ms | 13.81ms | 0.8× | 2.3% | PASS |
| ac_reads | `select_random_ranges` | 7.22ms | 6.97ms | 1.0× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 10.69ms | 12.95ms | 1.2× | 1.4% | PASS |
| ac_reads | `groupby_scan` | 30.58ms | 32.57ms | 1.1× | 1.2% | PASS |
| ac_reads | `index_join` | 7.58ms | 9.91ms | 1.3× | 1.5% | PASS |
| ac_reads | `index_join_scan` | 3.75ms | 5.69ms | 1.5× | 2.4% | PASS |
| ac_reads | `types_table_scan` | 1.03s | 761.95ms | 0.7× | 1.0% | PASS |
| ac_reads | `table_scan` | 1.23s | 879.46ms | 0.7× | 0.9% | PASS |
| ac_reads | `oltp_read_only` | 145.12ms | 149.87ms | 1.0× | 1.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.68ms | 33.49ms | 1.6× | 4.5% | PASS |
| ac_writes | `oltp_insert_ac` | 22.88ms | 45.29ms | 2.0× | 3.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.32ms | 62.13ms | 2.5× | 4.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.43ms | 41.06ms | 1.8× | 5.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.83ms | 50.44ms | 2.1× | 3.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.79ms | 49.67ms | 2.0× | 4.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.82ms | 41.26ms | 1.9× | 4.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.03ms | 58.43ms | 2.0× | 5.3% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.45ms | 35.88ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_range_select` | 15.19ms | 14.78ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 14.20ms | 14.08ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_order_range` | 2.99ms | 3.06ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 3.83ms | 3.96ms | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_index_scan` | 3.71ms | 5.97ms | 1.6× | 1.3% | PASS |
| mem_reads | `select_random_points` | 21.71ms | 21.59ms | 1.0× | 1.8% | PASS |
| mem_reads | `select_random_ranges` | 5.79ms | 6.18ms | 1.1× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 6.62ms | 9.60ms | 1.5× | 1.1% | PASS |
| mem_reads | `groupby_scan` | 31.72ms | 31.12ms | 1.0× | 0.6% | PASS |
| mem_reads | `index_join` | 10.22ms | 9.94ms | 1.0× | 2.6% | PASS |
| mem_reads | `index_join_scan` | 3.23ms | 6.26ms | 1.9× | 1.8% | PASS |
| mem_reads | `types_table_scan` | 1.02s | 898.66ms | 0.9× | 0.4% | PASS |
| mem_reads | `table_scan` | 1.19s | 1.00s | 0.8× | 0.3% | PASS |
| mem_reads | `oltp_read_only` | 134.47ms | 136.75ms | 1.0× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 207.75ms | 302.83ms | 1.5× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 16.00ms | 35.89ms | 2.2× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 61.17ms | 133.38ms | 2.2× | 1.3% | PASS |
| mem_writes | `oltp_update_non_index` | 44.78ms | 77.97ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 49.82ms | 96.35ms | 1.9× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 25.45ms | 55.62ms | 2.2× | 1.2% | PASS |
| mem_writes | `types_delete_insert` | 35.98ms | 48.63ms | 1.4× | 1.2% | PASS |
| mem_writes | `oltp_read_write` | 95.78ms | 135.90ms | 1.4× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 64.19ms | 43.53ms | 0.7× | 1.7% | PASS |
| file_reads | `oltp_range_select` | 18.70ms | 16.02ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_sum_range` | 17.76ms | 15.21ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_order_range` | 3.44ms | 3.24ms | 0.9× | 4.3% | PASS |
| file_reads | `oltp_distinct_range` | 4.33ms | 4.14ms | 1.0× | 2.1% | PASS |
| file_reads | `oltp_index_scan` | 7.01ms | 6.84ms | 1.0× | 1.2% | PASS |
| file_reads | `select_random_points` | 26.53ms | 22.89ms | 0.9× | 2.2% | PASS |
| file_reads | `select_random_ranges` | 9.29ms | 7.26ms | 0.8× | 1.6% | PASS |
| file_reads | `covering_index_scan` | 10.12ms | 10.81ms | 1.1× | 2.0% | PASS |
| file_reads | `groupby_scan` | 32.50ms | 31.51ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 12.68ms | 10.65ms | 0.8× | 1.9% | PASS |
| file_reads | `index_join_scan` | 3.70ms | 6.54ms | 1.8× | 2.1% | PASS |
| file_reads | `types_table_scan` | 1.03s | 908.79ms | 0.9× | 0.5% | PASS |
| file_reads | `table_scan` | 1.20s | 1.01s | 0.8× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 178.06ms | 147.63ms | 0.8× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 228.68ms | 317.92ms | 1.4× | 1.1% | PASS |
| file_writes | `oltp_insert` | 21.90ms | 40.99ms | 1.9× | 1.6% | PASS |
| file_writes | `oltp_update_index` | 108.78ms | 151.62ms | 1.4× | 11.9% | PASS |
| file_writes | `oltp_update_non_index` | 95.65ms | 91.67ms | 1.0× | 9.3% | PASS |
| file_writes | `oltp_delete_insert` | 77.35ms | 111.26ms | 1.4× | 1.4% | PASS |
| file_writes | `oltp_write_only` | 60.34ms | 67.46ms | 1.1× | 13.7% | PASS |
| file_writes | `types_delete_insert` | 56.67ms | 58.17ms | 1.0× | 1.7% | PASS |
| file_writes | `oltp_read_write` | 148.50ms | 145.41ms | 1.0× | 4.4% | PASS |
| ac_reads | `oltp_point_select` | 44.11ms | 43.67ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 16.34ms | 15.96ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_sum_range` | 15.43ms | 15.15ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_order_range` | 3.21ms | 3.23ms | 1.0× | 2.5% | PASS |
| ac_reads | `oltp_distinct_range` | 4.06ms | 4.15ms | 1.0× | 3.3% | PASS |
| ac_reads | `oltp_index_scan` | 5.06ms | 6.90ms | 1.4× | 1.4% | PASS |
| ac_reads | `select_random_points` | 24.85ms | 23.40ms | 0.9× | 1.8% | PASS |
| ac_reads | `select_random_ranges` | 7.20ms | 7.29ms | 1.0× | 2.3% | PASS |
| ac_reads | `covering_index_scan` | 7.94ms | 10.71ms | 1.3× | 1.6% | PASS |
| ac_reads | `groupby_scan` | 32.04ms | 31.52ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 11.54ms | 10.65ms | 0.9× | 2.2% | PASS |
| ac_reads | `index_join_scan` | 3.51ms | 6.64ms | 1.9× | 2.8% | PASS |
| ac_reads | `types_table_scan` | 1.02s | 902.54ms | 0.9× | 0.5% | PASS |
| ac_reads | `table_scan` | 1.20s | 1.01s | 0.8× | 0.4% | PASS |
| ac_reads | `oltp_read_only` | 150.20ms | 150.38ms | 1.0× | 0.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 16.25ms | 22.95ms | 1.4× | 3.8% | PASS |
| ac_writes | `oltp_insert_ac` | 19.72ms | 37.30ms | 1.9× | 2.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.47ms | 56.03ms | 2.7× | 4.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 18.13ms | 32.98ms | 1.8× | 3.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 18.24ms | 44.40ms | 2.4× | 6.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 18.70ms | 42.07ms | 2.2× | 5.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 17.35ms | 32.74ms | 1.9× | 4.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 23.39ms | 49.04ms | 2.1× | 4.2% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.92ms | 27.73ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 12.86ms | 11.72ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 11.64ms | 11.06ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 2.70ms | 2.65ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.54ms | 3.48ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.15ms | 4.58ms | 1.5× | 1.3% | PASS |
| mem_reads | `select_random_points` | 16.32ms | 15.16ms | 0.9× | 0.9% | PASS |
| mem_reads | `select_random_ranges` | 5.08ms | 4.74ms | 0.9× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 6.00ms | 7.85ms | 1.3× | 0.8% | PASS |
| mem_reads | `groupby_scan` | 28.27ms | 28.60ms | 1.0× | 0.6% | PASS |
| mem_reads | `index_join` | 8.25ms | 7.37ms | 0.9× | 0.8% | PASS |
| mem_reads | `index_join_scan` | 2.96ms | 4.95ms | 1.7× | 1.0% | PASS |
| mem_reads | `types_table_scan` | 856.65ms | 722.66ms | 0.8× | 0.6% | PASS |
| mem_reads | `table_scan` | 956.96ms | 793.54ms | 0.8× | 0.3% | PASS |
| mem_reads | `oltp_read_only` | 105.73ms | 105.28ms | 1.0× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 188.45ms | 254.19ms | 1.3× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 14.61ms | 28.96ms | 2.0× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 50.21ms | 97.70ms | 1.9× | 0.7% | PASS |
| mem_writes | `oltp_update_non_index` | 37.99ms | 60.73ms | 1.6× | 0.6% | PASS |
| mem_writes | `oltp_delete_insert` | 41.48ms | 72.69ms | 1.8× | 0.4% | PASS |
| mem_writes | `oltp_write_only` | 22.28ms | 43.09ms | 1.9× | 0.6% | PASS |
| mem_writes | `types_delete_insert` | 29.66ms | 35.41ms | 1.2× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 71.62ms | 98.38ms | 1.4× | 0.5% | PASS |
| file_reads | `oltp_point_select` | 97.22ms | 44.60ms | 0.5× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 20.40ms | 13.68ms | 0.7× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 19.18ms | 13.03ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 3.56ms | 2.97ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 4.36ms | 3.78ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 10.33ms | 6.76ms | 0.7× | 0.7% | PASS |
| file_reads | `select_random_points` | 24.20ms | 17.31ms | 0.7× | 1.1% | PASS |
| file_reads | `select_random_ranges` | 12.30ms | 6.64ms | 0.5× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 13.41ms | 10.05ms | 0.7× | 0.6% | PASS |
| file_reads | `groupby_scan` | 29.32ms | 29.11ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 12.71ms | 9.18ms | 0.7× | 1.3% | PASS |
| file_reads | `index_join_scan` | 3.96ms | 5.49ms | 1.4× | 1.2% | PASS |
| file_reads | `types_table_scan` | 895.05ms | 738.55ms | 0.8× | 1.6% | PASS |
| file_reads | `table_scan` | 1.04s | 820.47ms | 0.8× | 3.2% | PASS |
| file_reads | `oltp_read_only` | 209.47ms | 130.54ms | 0.6× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 250.15ms | 321.84ms | 1.3× | 6.4% | PASS |
| file_writes | `oltp_insert` | 28.15ms | 46.70ms | 1.7× | 0.7% | PASS |
| file_writes | `oltp_update_index` | 151.14ms | 180.86ms | 1.2× | 3.9% | PASS |
| file_writes | `oltp_update_non_index` | 130.56ms | 119.78ms | 0.9× | 0.6% | PASS |
| file_writes | `oltp_delete_insert` | 160.14ms | 137.06ms | 0.9× | 4.8% | PASS |
| file_writes | `oltp_write_only` | 110.50ms | 90.19ms | 0.8× | 1.2% | PASS |
| file_writes | `types_delete_insert` | 118.89ms | 69.20ms | 0.6× | 8.5% | PASS |
| file_writes | `oltp_read_write` | 161.37ms | 150.04ms | 0.9× | 5.1% | PASS |
| ac_reads | `oltp_point_select` | 50.85ms | 44.82ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 16.09ms | 13.76ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 14.83ms | 13.08ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_order_range` | 3.16ms | 2.96ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 3.94ms | 3.77ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_index_scan` | 5.87ms | 6.79ms | 1.2× | 0.6% | PASS |
| ac_reads | `select_random_points` | 19.73ms | 17.40ms | 0.9× | 0.8% | PASS |
| ac_reads | `select_random_ranges` | 7.83ms | 6.67ms | 0.9× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 8.73ms | 10.01ms | 1.1× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 28.94ms | 29.10ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 10.52ms | 9.21ms | 0.9× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.54ms | 5.38ms | 1.5× | 0.9% | PASS |
| ac_reads | `types_table_scan` | 871.13ms | 734.82ms | 0.8× | 0.8% | PASS |
| ac_reads | `table_scan` | 979.54ms | 803.00ms | 0.8× | 1.1% | PASS |
| ac_reads | `oltp_read_only` | 140.81ms | 129.93ms | 0.9× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.41ms | 29.49ms | 1.3× | 5.5% | PASS |
| ac_writes | `oltp_insert_ac` | 25.93ms | 44.01ms | 1.7× | 6.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.13ms | 60.28ms | 2.3× | 5.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.85ms | 35.73ms | 1.6× | 7.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.62ms | 48.01ms | 1.9× | 5.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.91ms | 47.16ms | 1.9× | 6.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 17.63ms | 35.81ms | 2.0× | 5.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.54ms | 51.08ms | 1.7× | 4.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.91ms | 21.74ms | 1.1× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 10.62ms | 11.23ms | 1.1× | 1.7% | PASS |
| mem_reads | `oltp_sum_range` | 9.84ms | 10.94ms | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_order_range` | 2.09ms | 2.21ms | 1.1× | 2.2% | PASS |
| mem_reads | `oltp_distinct_range` | 2.60ms | 2.72ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_index_scan` | 2.78ms | 3.55ms | 1.3× | 2.8% | PASS |
| mem_reads | `select_random_points` | 16.61ms | 16.92ms | 1.0× | 2.9% | PASS |
| mem_reads | `select_random_ranges` | 4.31ms | 4.69ms | 1.1× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 3.83ms | 5.42ms | 1.4× | 2.8% | PASS |
| mem_reads | `groupby_scan` | 19.91ms | 20.76ms | 1.0× | 1.0% | PASS |
| mem_reads | `index_join` | 4.66ms | 6.12ms | 1.3× | 2.4% | PASS |
| mem_reads | `index_join_scan` | 2.68ms | 4.42ms | 1.6× | 3.7% | PASS |
| mem_reads | `types_table_scan` | 658.96ms | 454.39ms | 0.7× | 0.7% | PASS |
| mem_reads | `table_scan` | 806.82ms | 528.17ms | 0.7× | 3.6% | PASS |
| mem_reads | `oltp_read_only` | 82.69ms | 87.72ms | 1.1× | 2.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 140.28ms | 183.13ms | 1.3× | 1.2% | PASS |
| mem_writes | `oltp_insert` | 10.87ms | 19.38ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 40.23ms | 70.04ms | 1.7× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 31.50ms | 45.99ms | 1.5× | 1.7% | PASS |
| mem_writes | `oltp_delete_insert` | 29.55ms | 50.89ms | 1.7× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 16.70ms | 31.12ms | 1.9× | 1.6% | PASS |
| mem_writes | `types_delete_insert` | 19.86ms | 26.07ms | 1.3× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 53.81ms | 77.45ms | 1.4× | 1.9% | PASS |
| file_reads | `oltp_point_select` | 71.46ms | 35.75ms | 0.5× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 16.00ms | 12.74ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 15.24ms | 12.37ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 2.74ms | 2.45ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 3.21ms | 2.93ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 8.35ms | 5.51ms | 0.7× | 2.4% | PASS |
| file_reads | `select_random_points` | 22.09ms | 18.73ms | 0.8× | 2.2% | PASS |
| file_reads | `select_random_ranges` | 9.72ms | 6.26ms | 0.6× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 9.58ms | 7.45ms | 0.8× | 1.6% | PASS |
| file_reads | `groupby_scan` | 20.64ms | 21.11ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 7.76ms | 7.88ms | 1.0× | 3.3% | PASS |
| file_reads | `index_join_scan` | 3.28ms | 4.48ms | 1.4× | 4.8% | PASS |
| file_reads | `types_table_scan` | 657.98ms | 456.31ms | 0.7× | 0.6% | PASS |
| file_reads | `table_scan` | 756.56ms | 522.31ms | 0.7× | 1.1% | PASS |
| file_reads | `oltp_read_only` | 151.87ms | 104.12ms | 0.7× | 1.4% | PASS |
| file_writes | `oltp_bulk_insert` | 189.13ms | 230.30ms | 1.2× | 3.5% | PASS |
| file_writes | `oltp_insert` | 19.39ms | 29.97ms | 1.5× | 5.7% | PASS |
| file_writes | `oltp_update_index` | 140.41ms | 128.27ms | 0.9× | 5.3% | PASS |
| file_writes | `oltp_update_non_index` | 120.05ms | 90.37ms | 0.8× | 1.2% | PASS |
| file_writes | `oltp_delete_insert` | 120.11ms | 107.30ms | 0.9× | 3.8% | PASS |
| file_writes | `oltp_write_only` | 80.19ms | 78.73ms | 1.0× | 2.5% | PASS |
| file_writes | `types_delete_insert` | 75.49ms | 59.45ms | 0.8× | 3.7% | PASS |
| file_writes | `oltp_read_write` | 122.88ms | 121.60ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_point_select` | 37.07ms | 35.70ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 12.79ms | 12.82ms | 1.0× | 2.3% | PASS |
| ac_reads | `oltp_sum_range` | 11.87ms | 12.48ms | 1.1× | 2.2% | PASS |
| ac_reads | `oltp_order_range` | 2.44ms | 2.46ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_distinct_range` | 2.94ms | 2.96ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 5.05ms | 5.56ms | 1.1× | 1.7% | PASS |
| ac_reads | `select_random_points` | 19.10ms | 18.81ms | 1.0× | 2.5% | PASS |
| ac_reads | `select_random_ranges` | 6.32ms | 6.27ms | 1.0× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 6.17ms | 7.61ms | 1.2× | 2.5% | PASS |
| ac_reads | `groupby_scan` | 20.46ms | 21.15ms | 1.0× | 1.1% | PASS |
| ac_reads | `index_join` | 6.17ms | 8.04ms | 1.3× | 3.0% | PASS |
| ac_reads | `index_join_scan` | 3.01ms | 4.62ms | 1.5× | 4.7% | PASS |
| ac_reads | `types_table_scan` | 658.45ms | 455.72ms | 0.7× | 0.7% | PASS |
| ac_reads | `table_scan` | 755.29ms | 521.80ms | 0.7× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 103.53ms | 104.11ms | 1.0× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.56ms | 24.12ms | 1.2× | 1.9% | PASS |
| ac_writes | `oltp_insert_ac` | 24.23ms | 33.12ms | 1.4× | 3.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.55ms | 48.02ms | 1.9× | 3.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.22ms | 28.06ms | 1.4× | 1.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.43ms | 38.08ms | 1.6× | 3.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.52ms | 37.23ms | 1.6× | 3.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 24.14ms | 35.53ms | 1.5× | 2.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.15ms | 41.28ms | 1.6× | 5.0% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 47s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 22.12ms | 38.00ms | 58.2% | 1.9% | PASS |
| `status_dirty_many_tables` | 24.33ms | 42.00ms | 57.9% | 0.8% | PASS |
| `diff_regular_working_one_table` | 20.79ms | 33.00ms | 63.0% | 1.1% | PASS |
| `diff_regular_working_many_tables` | 26.97ms | 50.00ms | 53.9% | 0.9% | PASS |
| `diff_stat_working_many_tables` | 27.09ms | 48.00ms | 56.4% | 0.8% | PASS |
| `diff_schema_working_many_tables` | 27.67ms | 48.00ms | 57.6% | 0.9% | PASS |
| `branch_list_many_branches` | 15.51ms | 25.00ms | 62.0% | 1.5% | PASS |
| `branch_create_delete` | 16.67ms | 27.00ms | 61.8% | 1.4% | PASS |
| `at_literal_deep_history` | 16.45ms | 28.00ms | 58.8% | 1.8% | PASS |
| `diff_literal_deep_history` | 16.71ms | 28.00ms | 59.7% | 1.6% | PASS |
| `history_literal_deep_history` | 17.35ms | 30.00ms | 57.8% | 1.3% | PASS |
| `checkout_branch_clean` | 22.26ms | 43.00ms | 51.8% | 1.1% | PASS |
| `merge_data_no_conflicts` | 18.35ms | 33.00ms | 55.6% | 1.3% | PASS |
| `merge_data_secondary_index` | 600.60ms | 944.00ms | 63.6% | 2.2% | PASS |
| `merge_schema_no_conflicts` | 14.55ms | 24.00ms | 60.6% | 1.5% | PASS |
| `merge_data_conflicts` | 19.96ms | 33.00ms | 60.5% | 0.6% | PASS |
| `merge_data_conflicts_with_resolve` | 20.64ms | 34.00ms | 60.7% | 0.5% | PASS |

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
| copy_fsync | candidate | 47.204 | 46.821–66.185 | 44.274 | 2118.46 | 107968301 |
| push_initial | candidate | 292.959 | 287.868–297.084 | 291.799 | 341.34 | 107956807 |
| clone_initial | candidate | 329.453 | 319.100–333.107 | 320.270 | 303.53 | 108475105 |
| push_noop | candidate | 0.387 | 0.352–0.402 | 0.217 | — | 0 |
| fetch_noop | candidate | 0.089 | 0.079–0.091 | 0.090 | — | 0 |
| push_incremental | candidate | 41.935 | 41.675–44.695 | 41.133 | 23.85 | 7909775 |
| fetch_incremental | candidate | 48.445 | 47.636–49.461 | 47.531 | 20.64 | 7910084 |
| pull_fast_forward | candidate | 49.333 | 48.774–49.977 | 48.112 | 20.27 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.57 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.43 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.71 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.71 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.71 | 10.738 | 7.910 | 1374 | 125 |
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
| copy_fsync | candidate | 2653.023 | 2637.684–2663.470 | 386.075 | 376.93 | 1087718066 |
| push_initial | candidate | 7116.511 | 7115.821–7254.460 | 4943.080 | 140.52 | 1079566310 |
| clone_initial | candidate | 5451.417 | 5440.367–5454.964 | 5169.577 | 183.44 | 1102407396 |
| push_noop | candidate | 0.912 | 0.840–0.920 | 0.381 | — | 0 |
| fetch_noop | candidate | 0.155 | 0.149–0.178 | 0.156 | — | 0 |
| push_incremental | candidate | 251.636 | 250.604–253.741 | 246.582 | 3.97 | 15806003 |
| fetch_incremental | candidate | 257.286 | 255.593–258.368 | 251.044 | 3.89 | 15806513 |
| pull_fast_forward | candidate | 260.397 | 259.177–262.632 | 252.852 | 3.84 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.63 | 2091.879 | 1087.622 | 263498 | 20541 |
| clone_initial | candidate | 131.57 | 2178.678 | 1133.868 | 284164 | 32259 |
| push_noop | candidate | 44.38 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.38 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.19 | 46.548 | 15.928 | 10069 | 313 |
| fetch_incremental | candidate | 50.49 | 62.129 | 15.928 | 13868 | 313 |
| pull_fast_forward | candidate | 50.55 | 62.132 | 16.978 | 13884 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
