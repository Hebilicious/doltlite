# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-21 21:20 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/50879080253)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.11× | 1.3% | **PASS** |
| Writes | 1.69× | 1.1% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.88× | 1.3% | **PASS** |
| Writes | 1.18× | 1.8% | **PASS** |
| Autocommit writes | 2.05× | 5.9% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.17× | 1.0% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.03× | 1.9% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.09× | 1.1% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.16× | 1.3% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.74× | 1.1% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.64× | 1.3% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.73× | 0.7% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.66× | 1.2% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.95× | 1.5% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.75× | 1.6% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.92× | 0.8% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.90× | 1.3% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.42× | 1.6% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 0.90× | 28.6% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.11× | 2.0% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.28× | 1.5% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.12× | 1.3% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 0.94× | 1.6% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.04× | 0.9% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.11× | 1.3% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.10× | 4.5% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.04× | 63.6% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.06× | 5.1% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 1.98× | 5.7% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.27ms | 27.36ms | 1.2× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 9.67ms | 10.86ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_sum_range` | 8.99ms | 10.34ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 2.40ms | 2.60ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 3.22ms | 3.54ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 3.56ms | 4.88ms | 1.4× | 1.2% | PASS |
| mem_reads | `select_random_points` | 12.15ms | 11.23ms | 0.9× | 2.0% | PASS |
| mem_reads | `select_random_ranges` | 4.04ms | 4.51ms | 1.1× | 0.9% | PASS |
| mem_reads | `covering_index_scan` | 6.53ms | 9.19ms | 1.4× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 27.67ms | 28.37ms | 1.0× | 0.6% | PASS |
| mem_reads | `index_join` | 5.04ms | 8.13ms | 1.6× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 2.71ms | 5.09ms | 1.9× | 1.2% | PASS |
| mem_reads | `types_table_scan` | 956.08ms | 747.92ms | 0.8× | 0.6% | PASS |
| mem_reads | `table_scan` | 1.11s | 873.73ms | 0.8× | 0.3% | PASS |
| mem_reads | `oltp_read_only` | 97.51ms | 109.20ms | 1.1× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 156.62ms | 243.92ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 13.36ms | 24.21ms | 1.8× | 1.5% | PASS |
| mem_writes | `oltp_update_index` | 45.76ms | 92.44ms | 2.0× | 1.8% | PASS |
| mem_writes | `oltp_update_non_index` | 31.18ms | 52.59ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 40.20ms | 71.60ms | 1.8× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 19.11ms | 40.76ms | 2.1× | 1.4% | PASS |
| mem_writes | `types_delete_insert` | 21.60ms | 30.31ms | 1.4× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 61.83ms | 96.47ms | 1.6× | 1.0% | PASS |
| file_reads | `oltp_point_select` | 51.42ms | 34.10ms | 0.7× | 1.6% | PASS |
| file_reads | `oltp_range_select` | 12.50ms | 11.61ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_sum_range` | 11.89ms | 11.20ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 2.80ms | 2.80ms | 1.0× | 2.5% | PASS |
| file_reads | `oltp_distinct_range` | 3.65ms | 3.81ms | 1.0× | 3.3% | PASS |
| file_reads | `oltp_index_scan` | 6.68ms | 5.74ms | 0.9× | 1.6% | PASS |
| file_reads | `select_random_points` | 15.72ms | 12.10ms | 0.8× | 1.8% | PASS |
| file_reads | `select_random_ranges` | 7.14ms | 5.41ms | 0.8× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 9.92ms | 10.35ms | 1.0× | 1.4% | PASS |
| file_reads | `groupby_scan` | 28.10ms | 28.55ms | 1.0× | 0.5% | PASS |
| file_reads | `index_join` | 7.07ms | 8.66ms | 1.2× | 1.5% | PASS |
| file_reads | `index_join_scan` | 3.19ms | 5.24ms | 1.6× | 1.9% | PASS |
| file_reads | `types_table_scan` | 963.50ms | 747.67ms | 0.8× | 0.5% | PASS |
| file_reads | `table_scan` | 1.11s | 873.29ms | 0.8× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 139.38ms | 120.30ms | 0.9× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 169.18ms | 255.04ms | 1.5× | 0.6% | PASS |
| file_writes | `oltp_insert` | 18.18ms | 27.11ms | 1.5× | 2.7% | PASS |
| file_writes | `oltp_update_index` | 63.30ms | 101.83ms | 1.6× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 45.63ms | 57.41ms | 1.3× | 1.9% | PASS |
| file_writes | `oltp_delete_insert` | 53.58ms | 77.69ms | 1.4× | 1.8% | PASS |
| file_writes | `oltp_write_only` | 33.21ms | 50.09ms | 1.5× | 1.6% | PASS |
| file_writes | `types_delete_insert` | 32.12ms | 36.53ms | 1.1× | 1.5% | PASS |
| file_writes | `oltp_read_write` | 77.13ms | 105.15ms | 1.4× | 1.3% | PASS |
| ac_reads | `oltp_point_select` | 32.22ms | 34.19ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 10.66ms | 11.69ms | 1.1× | 1.6% | PASS |
| ac_reads | `oltp_sum_range` | 10.06ms | 11.22ms | 1.1× | 1.5% | PASS |
| ac_reads | `oltp_order_range` | 2.60ms | 2.83ms | 1.1× | 4.1% | PASS |
| ac_reads | `oltp_distinct_range` | 3.44ms | 3.78ms | 1.1× | 3.1% | PASS |
| ac_reads | `oltp_index_scan` | 4.86ms | 5.78ms | 1.2× | 1.1% | PASS |
| ac_reads | `select_random_points` | 13.84ms | 12.30ms | 0.9× | 1.3% | PASS |
| ac_reads | `select_random_ranges` | 5.17ms | 5.44ms | 1.1× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 7.84ms | 10.31ms | 1.3× | 1.6% | PASS |
| ac_reads | `groupby_scan` | 27.88ms | 28.61ms | 1.0× | 0.4% | PASS |
| ac_reads | `index_join` | 5.99ms | 8.68ms | 1.4× | 1.3% | PASS |
| ac_reads | `index_join_scan` | 2.99ms | 5.26ms | 1.8× | 2.2% | PASS |
| ac_reads | `types_table_scan` | 961.04ms | 746.65ms | 0.8× | 0.4% | PASS |
| ac_reads | `table_scan` | 1.12s | 877.19ms | 0.8× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 112.55ms | 121.58ms | 1.1× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 14.58ms | 22.32ms | 1.5× | 4.5% | PASS |
| ac_writes | `oltp_insert_ac` | 18.75ms | 37.68ms | 2.0× | 4.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 18.53ms | 49.96ms | 2.7× | 4.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 16.98ms | 31.79ms | 1.9× | 3.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 18.62ms | 41.63ms | 2.2× | 4.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 17.70ms | 40.54ms | 2.3× | 5.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 16.00ms | 30.48ms | 1.9× | 3.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 19.82ms | 44.93ms | 2.3× | 6.2% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 31.96ms | 30.49ms | 1.0× | 2.4% | PASS |
| mem_reads | `oltp_range_select` | 15.37ms | 13.07ms | 0.8× | 2.4% | PASS |
| mem_reads | `oltp_sum_range` | 13.72ms | 12.73ms | 0.9× | 2.1% | PASS |
| mem_reads | `oltp_order_range` | 2.98ms | 2.85ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 3.81ms | 3.70ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.37ms | 5.26ms | 1.6× | 1.9% | PASS |
| mem_reads | `select_random_points` | 19.59ms | 17.18ms | 0.9× | 2.2% | PASS |
| mem_reads | `select_random_ranges` | 5.72ms | 5.06ms | 0.9× | 1.8% | PASS |
| mem_reads | `covering_index_scan` | 6.07ms | 8.47ms | 1.4× | 1.2% | PASS |
| mem_reads | `groupby_scan` | 29.80ms | 29.92ms | 1.0× | 0.9% | PASS |
| mem_reads | `index_join` | 9.36ms | 8.31ms | 0.9× | 3.1% | PASS |
| mem_reads | `index_join_scan` | 3.21ms | 5.56ms | 1.7× | 2.2% | PASS |
| mem_reads | `types_table_scan` | 994.37ms | 792.80ms | 0.8× | 3.6% | PASS |
| mem_reads | `table_scan` | 1.24s | 881.91ms | 0.7× | 1.3% | PASS |
| mem_reads | `oltp_read_only` | 124.61ms | 115.07ms | 0.9× | 1.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 192.18ms | 259.47ms | 1.4× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 14.70ms | 31.44ms | 2.1× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 60.66ms | 117.18ms | 1.9× | 1.3% | PASS |
| mem_writes | `oltp_update_non_index` | 45.86ms | 70.00ms | 1.5× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 47.96ms | 82.94ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 24.41ms | 47.41ms | 1.9× | 1.6% | PASS |
| mem_writes | `types_delete_insert` | 33.22ms | 39.20ms | 1.2× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 83.72ms | 108.42ms | 1.3× | 2.5% | PASS |
| file_reads | `oltp_point_select` | 101.41ms | 46.30ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 22.83ms | 14.46ms | 0.6× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 21.00ms | 14.20ms | 0.7× | 1.6% | PASS |
| file_reads | `oltp_order_range` | 3.74ms | 3.04ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_distinct_range` | 4.58ms | 3.86ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 10.65ms | 7.00ms | 0.7× | 1.1% | PASS |
| file_reads | `select_random_points` | 27.69ms | 19.14ms | 0.7× | 2.0% | PASS |
| file_reads | `select_random_ranges` | 13.06ms | 6.81ms | 0.5× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 13.55ms | 10.23ms | 0.8× | 0.8% | PASS |
| file_reads | `groupby_scan` | 30.69ms | 30.26ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 13.98ms | 9.48ms | 0.7× | 1.6% | PASS |
| file_reads | `index_join_scan` | 4.13ms | 6.01ms | 1.5× | 2.9% | PASS |
| file_reads | `types_table_scan` | 1.10s | 816.39ms | 0.7× | 2.3% | PASS |
| file_reads | `table_scan` | 1.20s | 850.84ms | 0.7× | 3.8% | PASS |
| file_reads | `oltp_read_only` | 229.29ms | 137.72ms | 0.6× | 1.6% | PASS |
| file_writes | `oltp_bulk_insert` | 302.39ms | 362.61ms | 1.2× | 24.6% | PASS |
| file_writes | `oltp_insert` | 46.41ms | 58.53ms | 1.3× | 44.5% | PASS |
| file_writes | `oltp_update_index` | 235.51ms | 231.11ms | 1.0× | 31.5% | PASS |
| file_writes | `oltp_update_non_index` | 234.99ms | 155.15ms | 0.7× | 30.4% | PASS |
| file_writes | `oltp_delete_insert` | 216.12ms | 163.24ms | 0.8× | 27.3% | PASS |
| file_writes | `oltp_write_only` | 176.12ms | 113.92ms | 0.6× | 29.9% | PASS |
| file_writes | `types_delete_insert` | 186.41ms | 98.02ms | 0.5× | 26.1% | PASS |
| file_writes | `oltp_read_write` | 211.35ms | 184.21ms | 0.9× | 17.5% | PASS |
| ac_reads | `oltp_point_select` | 54.85ms | 46.62ms | 0.8× | 2.0% | PASS |
| ac_reads | `oltp_range_select` | 17.46ms | 14.41ms | 0.8× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 16.45ms | 14.29ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_order_range` | 3.34ms | 3.06ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_distinct_range` | 4.13ms | 3.87ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_index_scan` | 6.04ms | 6.98ms | 1.2× | 1.0% | PASS |
| ac_reads | `select_random_points` | 23.30ms | 19.30ms | 0.8× | 3.3% | PASS |
| ac_reads | `select_random_ranges` | 8.42ms | 6.83ms | 0.8× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 8.82ms | 10.21ms | 1.2× | 1.0% | PASS |
| ac_reads | `groupby_scan` | 29.79ms | 29.96ms | 1.0× | 1.2% | PASS |
| ac_reads | `index_join` | 11.41ms | 9.35ms | 0.8× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 3.68ms | 5.76ms | 1.6× | 2.4% | PASS |
| ac_reads | `types_table_scan` | 1.09s | 817.59ms | 0.7× | 2.7% | PASS |
| ac_reads | `table_scan` | 1.26s | 877.86ms | 0.7× | 1.7% | PASS |
| ac_reads | `oltp_read_only` | 161.16ms | 139.03ms | 0.9× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 54.20ms | 52.50ms | 1.0× | 59.9% | PASS |
| ac_writes | `oltp_insert_ac` | 28.20ms | 49.82ms | 1.8× | 53.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 57.27ms | 143.09ms | 2.5× | 73.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 44.73ms | 95.30ms | 2.1× | 74.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 48.44ms | 127.66ms | 2.6× | 64.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 33.39ms | 92.70ms | 2.8× | 65.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 29.89ms | 59.31ms | 2.0× | 62.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 75.26ms | 121.84ms | 1.6× | 52.6% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 35.07ms | 33.05ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_range_select` | 14.75ms | 15.34ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_sum_range` | 14.20ms | 13.84ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 3.07ms | 3.24ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_distinct_range` | 3.98ms | 4.29ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_index_scan` | 3.77ms | 5.83ms | 1.5× | 0.9% | PASS |
| mem_reads | `select_random_points` | 23.16ms | 20.83ms | 0.9× | 1.6% | PASS |
| mem_reads | `select_random_ranges` | 5.89ms | 5.70ms | 1.0× | 2.0% | PASS |
| mem_reads | `covering_index_scan` | 6.62ms | 9.69ms | 1.5× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 33.66ms | 33.48ms | 1.0× | 0.4% | PASS |
| mem_reads | `index_join` | 11.35ms | 10.32ms | 0.9× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 3.27ms | 6.36ms | 1.9× | 1.7% | PASS |
| mem_reads | `types_table_scan` | 1.12s | 956.60ms | 0.9× | 1.1% | PASS |
| mem_reads | `table_scan` | 1.33s | 1.01s | 0.8× | 1.1% | PASS |
| mem_reads | `oltp_read_only` | 143.36ms | 135.93ms | 0.9× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 198.81ms | 274.73ms | 1.4× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 16.06ms | 34.20ms | 2.1× | 0.5% | PASS |
| mem_writes | `oltp_update_index` | 63.37ms | 131.07ms | 2.1× | 0.7% | PASS |
| mem_writes | `oltp_update_non_index` | 46.02ms | 74.56ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 50.21ms | 94.69ms | 1.9× | 0.7% | PASS |
| mem_writes | `oltp_write_only` | 25.89ms | 54.62ms | 2.1× | 0.8% | PASS |
| mem_writes | `types_delete_insert` | 36.03ms | 44.85ms | 1.2× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 93.63ms | 130.29ms | 1.4× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 66.00ms | 39.70ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 18.07ms | 16.14ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_sum_range` | 17.50ms | 14.74ms | 0.8× | 0.8% | PASS |
| file_reads | `oltp_order_range` | 3.50ms | 3.42ms | 1.0× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 4.43ms | 4.44ms | 1.0× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 7.15ms | 6.70ms | 0.9× | 0.7% | PASS |
| file_reads | `select_random_points` | 27.83ms | 21.99ms | 0.8× | 1.4% | PASS |
| file_reads | `select_random_ranges` | 9.47ms | 6.49ms | 0.7× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 10.04ms | 10.63ms | 1.1× | 0.5% | PASS |
| file_reads | `groupby_scan` | 34.22ms | 33.73ms | 1.0× | 0.5% | PASS |
| file_reads | `index_join` | 13.80ms | 11.12ms | 0.8× | 1.2% | PASS |
| file_reads | `index_join_scan` | 3.80ms | 6.63ms | 1.7× | 1.5% | PASS |
| file_reads | `types_table_scan` | 1.12s | 1.05s | 0.9× | 0.8% | PASS |
| file_reads | `table_scan` | 1.32s | 1.00s | 0.8× | 0.9% | PASS |
| file_reads | `oltp_read_only` | 181.87ms | 145.75ms | 0.8× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 276.54ms | 351.58ms | 1.3× | 2.6% | PASS |
| file_writes | `oltp_insert` | 33.32ms | 62.65ms | 1.9× | 2.4% | PASS |
| file_writes | `oltp_update_index` | 184.11ms | 224.80ms | 1.2× | 1.8% | PASS |
| file_writes | `oltp_update_non_index` | 154.22ms | 145.69ms | 0.9× | 1.6% | PASS |
| file_writes | `oltp_delete_insert` | 181.95ms | 174.09ms | 1.0× | 2.1% | PASS |
| file_writes | `oltp_write_only` | 128.66ms | 119.25ms | 0.9× | 0.8% | PASS |
| file_writes | `types_delete_insert` | 138.61ms | 94.00ms | 0.7× | 4.4% | PASS |
| file_writes | `oltp_read_write` | 199.28ms | 198.61ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_point_select` | 45.67ms | 39.66ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 15.81ms | 16.24ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_sum_range` | 15.37ms | 14.78ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_order_range` | 3.26ms | 3.41ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_distinct_range` | 4.19ms | 4.43ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 5.16ms | 6.71ms | 1.3× | 1.1% | PASS |
| ac_reads | `select_random_points` | 25.30ms | 21.83ms | 0.9× | 1.2% | PASS |
| ac_reads | `select_random_ranges` | 7.45ms | 6.52ms | 0.9× | 0.7% | PASS |
| ac_reads | `covering_index_scan` | 7.93ms | 10.65ms | 1.3× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 33.91ms | 33.71ms | 1.0× | 0.4% | PASS |
| ac_reads | `index_join` | 12.76ms | 11.13ms | 0.9× | 0.9% | PASS |
| ac_reads | `index_join_scan` | 3.67ms | 6.67ms | 1.8× | 1.4% | PASS |
| ac_reads | `types_table_scan` | 1.12s | 1.05s | 0.9× | 0.8% | PASS |
| ac_reads | `table_scan` | 1.32s | 1.00s | 0.8× | 1.2% | PASS |
| ac_reads | `oltp_read_only` | 158.37ms | 145.52ms | 0.9× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 31.62ms | 39.93ms | 1.3× | 5.0% | PASS |
| ac_writes | `oltp_insert_ac` | 33.30ms | 75.37ms | 2.3× | 6.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 33.44ms | 99.04ms | 3.0× | 6.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 30.45ms | 54.28ms | 1.8× | 4.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 33.19ms | 73.69ms | 2.2× | 4.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 32.75ms | 72.90ms | 2.2× | 5.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 31.60ms | 55.81ms | 1.8× | 4.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 38.17ms | 81.70ms | 2.1× | 6.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.22ms | 38.38ms | 1.2× | 1.4% | PASS |
| mem_reads | `oltp_range_select` | 20.28ms | 21.71ms | 1.1× | 1.8% | PASS |
| mem_reads | `oltp_sum_range` | 17.81ms | 20.55ms | 1.2× | 1.3% | PASS |
| mem_reads | `oltp_order_range` | 3.54ms | 4.24ms | 1.2× | 0.9% | PASS |
| mem_reads | `oltp_distinct_range` | 4.70ms | 5.45ms | 1.2× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 4.50ms | 5.95ms | 1.3× | 1.9% | PASS |
| mem_reads | `select_random_points` | 27.62ms | 29.82ms | 1.1× | 1.8% | PASS |
| mem_reads | `select_random_ranges` | 7.65ms | 8.55ms | 1.1× | 1.0% | PASS |
| mem_reads | `covering_index_scan` | 7.67ms | 10.70ms | 1.4× | 1.0% | PASS |
| mem_reads | `groupby_scan` | 36.45ms | 38.97ms | 1.1× | 0.9% | PASS |
| mem_reads | `index_join` | 7.94ms | 10.78ms | 1.4× | 1.2% | PASS |
| mem_reads | `index_join_scan` | 3.92ms | 6.06ms | 1.5× | 1.8% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 859.51ms | 0.8× | 0.5% | PASS |
| mem_reads | `table_scan` | 1.18s | 961.58ms | 0.8× | 1.5% | PASS |
| mem_reads | `oltp_read_only` | 151.88ms | 176.63ms | 1.2× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 249.25ms | 328.79ms | 1.3× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 19.01ms | 34.21ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 67.04ms | 122.11ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 51.71ms | 80.77ms | 1.6× | 1.7% | PASS |
| mem_writes | `oltp_delete_insert` | 49.73ms | 91.73ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 27.02ms | 54.07ms | 2.0× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 33.19ms | 48.82ms | 1.5× | 1.6% | PASS |
| mem_writes | `oltp_read_write` | 102.67ms | 150.33ms | 1.5× | 1.5% | PASS |
| file_reads | `oltp_point_select` | 104.62ms | 56.70ms | 0.5× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 27.68ms | 23.99ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 25.39ms | 23.16ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 4.41ms | 4.59ms | 1.0× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 5.61ms | 5.76ms | 1.0× | 1.7% | PASS |
| file_reads | `oltp_index_scan` | 11.69ms | 8.26ms | 0.7× | 1.5% | PASS |
| file_reads | `select_random_points` | 37.26ms | 33.28ms | 0.9× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 15.17ms | 10.88ms | 0.7× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 14.98ms | 13.10ms | 0.9× | 1.5% | PASS |
| file_reads | `groupby_scan` | 37.44ms | 39.65ms | 1.1× | 1.0% | PASS |
| file_reads | `index_join` | 12.02ms | 12.52ms | 1.0× | 1.5% | PASS |
| file_reads | `index_join_scan` | 4.98ms | 6.55ms | 1.3× | 1.6% | PASS |
| file_reads | `types_table_scan` | 1.03s | 862.53ms | 0.8× | 0.6% | PASS |
| file_reads | `table_scan` | 1.19s | 958.13ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_read_only` | 257.55ms | 207.06ms | 0.8× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 265.31ms | 342.96ms | 1.3× | 0.9% | PASS |
| file_writes | `oltp_insert` | 26.33ms | 38.55ms | 1.5× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 97.53ms | 137.46ms | 1.4× | 1.4% | PASS |
| file_writes | `oltp_update_non_index` | 80.01ms | 89.13ms | 1.1× | 2.1% | PASS |
| file_writes | `oltp_delete_insert` | 78.53ms | 102.74ms | 1.3× | 1.6% | PASS |
| file_writes | `oltp_write_only` | 52.68ms | 66.00ms | 1.3× | 1.7% | PASS |
| file_writes | `types_delete_insert` | 50.59ms | 58.38ms | 1.2× | 1.4% | PASS |
| file_writes | `oltp_read_write` | 131.22ms | 162.02ms | 1.2× | 1.5% | PASS |
| ac_reads | `oltp_point_select` | 57.59ms | 56.56ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 23.02ms | 24.01ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_sum_range` | 20.70ms | 23.12ms | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_order_range` | 3.92ms | 4.59ms | 1.2× | 1.4% | PASS |
| ac_reads | `oltp_distinct_range` | 5.08ms | 5.78ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 7.15ms | 8.30ms | 1.2× | 1.8% | PASS |
| ac_reads | `select_random_points` | 31.72ms | 33.15ms | 1.0× | 1.1% | PASS |
| ac_reads | `select_random_ranges` | 10.40ms | 10.84ms | 1.0× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 10.36ms | 13.07ms | 1.3× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 36.97ms | 39.61ms | 1.1× | 0.7% | PASS |
| ac_reads | `index_join` | 9.55ms | 12.60ms | 1.3× | 2.0% | PASS |
| ac_reads | `index_join_scan` | 4.40ms | 6.54ms | 1.5× | 2.1% | PASS |
| ac_reads | `types_table_scan` | 1.03s | 863.48ms | 0.8× | 0.5% | PASS |
| ac_reads | `table_scan` | 1.18s | 959.53ms | 0.8× | 1.1% | PASS |
| ac_reads | `oltp_read_only` | 189.75ms | 207.76ms | 1.1× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.24ms | 35.31ms | 1.5× | 6.1% | PASS |
| ac_writes | `oltp_insert_ac` | 25.14ms | 50.48ms | 2.0× | 6.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.98ms | 62.97ms | 2.3× | 5.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.47ms | 41.03ms | 1.9× | 5.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.61ms | 52.72ms | 2.1× | 5.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.20ms | 51.16ms | 2.1× | 4.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.46ms | 42.33ms | 1.9× | 7.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.79ms | 61.03ms | 2.0× | 6.8% | PASS |

</details>

</details>

## Version-control latency

Wall time: 6m 45s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 29.42ms | 38.00ms | 77.4% | 1.7% | PASS |
| `status_dirty_many_tables` | 32.79ms | 42.00ms | 78.1% | 1.1% | PASS |
| `diff_regular_working_one_table` | 27.81ms | 33.00ms | 84.3% | 1.5% | PASS |
| `diff_regular_working_many_tables` | 36.63ms | 50.00ms | 73.3% | 1.0% | PASS |
| `diff_stat_working_many_tables` | 36.41ms | 48.00ms | 75.8% | 1.1% | PASS |
| `diff_schema_working_many_tables` | 36.58ms | 48.00ms | 76.2% | 1.3% | PASS |
| `branch_list_many_branches` | 20.61ms | 25.00ms | 82.5% | 1.3% | PASS |
| `branch_create_delete` | 23.25ms | 27.00ms | 86.1% | 1.4% | PASS |
| `at_literal_deep_history` | 22.16ms | 28.00ms | 79.1% | 1.4% | PASS |
| `diff_literal_deep_history` | 22.19ms | 28.00ms | 79.2% | 1.2% | PASS |
| `history_literal_deep_history` | 22.94ms | 30.00ms | 76.5% | 1.2% | PASS |
| `checkout_branch_clean` | 30.08ms | 43.00ms | 69.9% | 1.2% | PASS |
| `merge_data_no_conflicts` | 24.57ms | 33.00ms | 74.4% | 1.4% | PASS |
| `merge_data_secondary_index` | 843.63ms | 944.00ms | 89.4% | 0.5% | PASS |
| `merge_schema_no_conflicts` | 20.58ms | 24.00ms | 85.7% | 1.4% | PASS |
| `merge_data_conflicts` | 27.31ms | 33.00ms | 82.8% | 1.3% | PASS |
| `merge_data_conflicts_with_resolve` | 28.78ms | 34.00ms | 84.7% | 1.1% | PASS |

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
| copy_fsync | candidate | 463.709 | 461.200–565.262 | 37.154 | 215.65 | 107968301 |
| push_initial | candidate | 894.091 | 849.941–965.110 | 361.059 | 111.85 | 107956807 |
| clone_initial | candidate | 797.520 | 789.465–803.088 | 379.355 | 125.39 | 108475105 |
| push_noop | candidate | 0.863 | 0.760–0.949 | 0.350 | — | 0 |
| fetch_noop | candidate | 0.103 | 0.098–0.114 | 0.106 | — | 0 |
| push_incremental | candidate | 82.052 | 76.488–83.015 | 50.822 | 12.19 | 7909775 |
| fetch_incremental | candidate | 90.233 | 86.384–92.065 | 60.028 | 11.08 | 7910084 |
| pull_fast_forward | candidate | 91.949 | 86.286–92.391 | 60.112 | 10.88 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.48 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.32 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.80 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.80 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.80 | 10.743 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.80 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.80 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 2639.258 | 2638.810–2688.456 | 403.537 | 378.89 | 1087718066 |
| push_initial | candidate | 7396.658 | 7322.276–7415.678 | 5185.574 | 135.20 | 1079566310 |
| clone_initial | candidate | 5736.754 | 5661.709–5825.794 | 5459.997 | 174.31 | 1102407396 |
| push_noop | candidate | 0.748 | 0.692–0.796 | 0.352 | — | 0 |
| fetch_noop | candidate | 0.163 | 0.151–0.180 | 0.168 | — | 0 |
| push_incremental | candidate | 280.122 | 272.970–282.514 | 274.633 | 3.57 | 15806003 |
| fetch_incremental | candidate | 268.335 | 266.936–272.628 | 262.517 | 3.73 | 15806513 |
| pull_fast_forward | candidate | 278.362 | 274.436–281.464 | 271.494 | 3.59 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.53 | 2091.634 | 1087.622 | 263438 | 20541 |
| clone_initial | candidate | 131.37 | 2178.432 | 1133.868 | 284104 | 32259 |
| push_noop | candidate | 44.45 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.45 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.11 | 46.960 | 15.928 | 10170 | 313 |
| fetch_incremental | candidate | 50.42 | 62.539 | 15.928 | 13969 | 313 |
| pull_fast_forward | candidate | 50.43 | 62.542 | 16.978 | 13985 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
