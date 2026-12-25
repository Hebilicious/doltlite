# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-25 18:30 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/51816608556)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.11× | 1.2% | **PASS** |
| Writes | 1.66× | 1.4% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.90× | 1.3% | **PASS** |
| Writes | 1.13× | 3.3% | **FAIL** |
| Autocommit writes | 1.70× | 4.9% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.12× | 2.1% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.07× | 1.8% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.08× | 1.2% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.16× | 0.8% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.62× | 1.6% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.66× | 1.8% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.69× | 1.4% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.66× | 0.8% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.79× | 1.5% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.91× | 2.6% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.92× | 1.3% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.98× | 0.7% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.19× | 2.0% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.12× | 4.5% | **FAIL** |
| File-backed | Writes | blobpk | 8 | 55 | 1.19× | 4.1% | **FAIL** |
| File-backed | Writes | compositepk | 8 | 55 | 1.00× | 2.5% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.02× | 1.5% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.02× | 2.7% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.04× | 1.3% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.11× | 0.8% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 1.98× | 5.6% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 1.42× | 6.9% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 1.47× | 3.5% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 1.91× | 3.6% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.40ms | 28.60ms | 1.1× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 11.01ms | 11.77ms | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_sum_range` | 9.71ms | 11.06ms | 1.1× | 2.4% | PASS |
| mem_reads | `oltp_order_range` | 2.64ms | 2.92ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 3.76ms | 4.04ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 4.00ms | 5.37ms | 1.3× | 2.3% | PASS |
| mem_reads | `select_random_points` | 14.97ms | 12.00ms | 0.8× | 2.2% | PASS |
| mem_reads | `select_random_ranges` | 4.69ms | 4.97ms | 1.1× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 7.62ms | 10.63ms | 1.4× | 1.1% | PASS |
| mem_reads | `groupby_scan` | 30.32ms | 32.19ms | 1.1× | 0.6% | PASS |
| mem_reads | `index_join` | 5.81ms | 8.45ms | 1.5× | 2.8% | PASS |
| mem_reads | `index_join_scan` | 3.50ms | 5.70ms | 1.6× | 3.4% | PASS |
| mem_reads | `types_table_scan` | 1.09s | 770.94ms | 0.7× | 1.9% | PASS |
| mem_reads | `table_scan` | 1.24s | 888.92ms | 0.7× | 2.1% | PASS |
| mem_reads | `oltp_read_only` | 108.81ms | 117.47ms | 1.1× | 2.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 177.54ms | 269.05ms | 1.5× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 15.09ms | 26.49ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 52.03ms | 94.17ms | 1.8× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 37.63ms | 57.71ms | 1.5× | 2.4% | PASS |
| mem_writes | `oltp_delete_insert` | 46.06ms | 75.09ms | 1.6× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 23.46ms | 46.54ms | 2.0× | 1.4% | PASS |
| mem_writes | `types_delete_insert` | 25.98ms | 32.94ms | 1.3× | 2.0% | PASS |
| mem_writes | `oltp_read_write` | 76.56ms | 108.50ms | 1.4× | 1.3% | PASS |
| file_reads | `oltp_point_select` | 95.40ms | 47.00ms | 0.5× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 19.19ms | 13.99ms | 0.7× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 17.72ms | 13.27ms | 0.7× | 1.6% | PASS |
| file_reads | `oltp_order_range` | 3.57ms | 3.15ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 4.71ms | 4.28ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 11.51ms | 7.39ms | 0.6× | 1.7% | PASS |
| file_reads | `select_random_points` | 22.39ms | 13.73ms | 0.6× | 2.6% | PASS |
| file_reads | `select_random_ranges` | 11.99ms | 6.87ms | 0.6× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 15.58ms | 12.79ms | 0.8× | 1.3% | PASS |
| file_reads | `groupby_scan` | 31.40ms | 32.64ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 10.36ms | 9.92ms | 1.0× | 1.8% | PASS |
| file_reads | `index_join_scan` | 4.57ms | 6.01ms | 1.3× | 4.0% | PASS |
| file_reads | `types_table_scan` | 1.09s | 769.08ms | 0.7× | 1.4% | PASS |
| file_reads | `table_scan` | 1.24s | 884.40ms | 0.7× | 1.4% | PASS |
| file_reads | `oltp_read_only` | 211.41ms | 144.36ms | 0.7× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 194.04ms | 282.67ms | 1.5× | 0.9% | PASS |
| file_writes | `oltp_insert` | 23.67ms | 30.70ms | 1.3× | 2.3% | PASS |
| file_writes | `oltp_update_index` | 85.00ms | 112.81ms | 1.3× | 1.9% | PASS |
| file_writes | `oltp_update_non_index` | 63.35ms | 65.12ms | 1.0× | 1.9% | PASS |
| file_writes | `oltp_delete_insert` | 73.98ms | 87.65ms | 1.2× | 2.9% | PASS |
| file_writes | `oltp_write_only` | 48.82ms | 57.27ms | 1.2× | 2.2% | PASS |
| file_writes | `types_delete_insert` | 42.58ms | 40.20ms | 0.9× | 1.6% | PASS |
| file_writes | `oltp_read_write` | 103.87ms | 119.30ms | 1.1× | 2.0% | PASS |
| ac_reads | `oltp_point_select` | 49.31ms | 46.84ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 13.54ms | 13.54ms | 1.0× | 2.8% | PASS |
| ac_reads | `oltp_sum_range` | 12.33ms | 12.96ms | 1.1× | 2.6% | PASS |
| ac_reads | `oltp_order_range` | 3.07ms | 3.15ms | 1.0× | 2.6% | PASS |
| ac_reads | `oltp_distinct_range` | 4.12ms | 4.24ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_index_scan` | 7.00ms | 7.50ms | 1.1× | 2.2% | PASS |
| ac_reads | `select_random_points` | 18.23ms | 14.18ms | 0.8× | 2.3% | PASS |
| ac_reads | `select_random_ranges` | 7.32ms | 6.91ms | 0.9× | 1.3% | PASS |
| ac_reads | `covering_index_scan` | 10.96ms | 12.84ms | 1.2× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 30.80ms | 32.58ms | 1.1× | 1.1% | PASS |
| ac_reads | `index_join` | 7.79ms | 10.00ms | 1.3× | 1.7% | PASS |
| ac_reads | `index_join_scan` | 3.81ms | 5.76ms | 1.5× | 3.8% | PASS |
| ac_reads | `types_table_scan` | 1.08s | 774.12ms | 0.7× | 1.1% | PASS |
| ac_reads | `table_scan` | 1.24s | 883.86ms | 0.7× | 1.2% | PASS |
| ac_reads | `oltp_read_only` | 145.86ms | 146.06ms | 1.0× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.77ms | 33.70ms | 1.6× | 6.0% | PASS |
| ac_writes | `oltp_insert_ac` | 23.83ms | 46.35ms | 1.9× | 4.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.13ms | 62.32ms | 2.4× | 6.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.02ms | 40.97ms | 1.9× | 5.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.38ms | 52.72ms | 2.2× | 6.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.10ms | 52.74ms | 2.0× | 4.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.70ms | 41.58ms | 1.9× | 5.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.37ms | 59.97ms | 1.9× | 5.1% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.32ms | 23.65ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 12.02ms | 11.01ms | 0.9× | 1.2% | PASS |
| mem_reads | `oltp_sum_range` | 11.62ms | 10.43ms | 0.9× | 3.3% | PASS |
| mem_reads | `oltp_order_range` | 2.41ms | 2.39ms | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.09ms | 3.14ms | 1.0× | 1.8% | PASS |
| mem_reads | `oltp_index_scan` | 2.91ms | 4.65ms | 1.6× | 1.5% | PASS |
| mem_reads | `select_random_points` | 18.23ms | 16.75ms | 0.9× | 1.6% | PASS |
| mem_reads | `select_random_ranges` | 4.88ms | 4.45ms | 0.9× | 2.2% | PASS |
| mem_reads | `covering_index_scan` | 4.65ms | 6.89ms | 1.5× | 2.0% | PASS |
| mem_reads | `groupby_scan` | 22.87ms | 23.27ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 9.12ms | 7.24ms | 0.8× | 2.9% | PASS |
| mem_reads | `index_join_scan` | 2.69ms | 5.40ms | 2.0× | 2.6% | PASS |
| mem_reads | `types_table_scan` | 740.33ms | 550.94ms | 0.7× | 1.2% | PASS |
| mem_reads | `table_scan` | 851.26ms | 620.52ms | 0.7× | 2.1% | PASS |
| mem_reads | `oltp_read_only` | 90.13ms | 91.43ms | 1.0× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 142.30ms | 193.47ms | 1.4× | 1.1% | PASS |
| mem_writes | `oltp_insert` | 11.47ms | 23.36ms | 2.0× | 3.0% | PASS |
| mem_writes | `oltp_update_index` | 45.81ms | 92.52ms | 2.0× | 2.2% | PASS |
| mem_writes | `oltp_update_non_index` | 33.57ms | 55.55ms | 1.7× | 1.8% | PASS |
| mem_writes | `oltp_delete_insert` | 38.18ms | 67.09ms | 1.8× | 1.7% | PASS |
| mem_writes | `oltp_write_only` | 20.36ms | 39.67ms | 1.9× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 27.62ms | 31.91ms | 1.2× | 2.5% | PASS |
| mem_writes | `oltp_read_write` | 63.04ms | 88.26ms | 1.4× | 1.6% | PASS |
| file_reads | `oltp_point_select` | 46.70ms | 29.41ms | 0.6× | 1.9% | PASS |
| file_reads | `oltp_range_select` | 14.54ms | 12.01ms | 0.8× | 3.0% | PASS |
| file_reads | `oltp_sum_range` | 14.59ms | 11.38ms | 0.8× | 2.3% | PASS |
| file_reads | `oltp_order_range` | 2.70ms | 2.54ms | 0.9× | 2.5% | PASS |
| file_reads | `oltp_distinct_range` | 3.34ms | 3.18ms | 1.0× | 1.6% | PASS |
| file_reads | `oltp_index_scan` | 5.20ms | 5.22ms | 1.0× | 2.6% | PASS |
| file_reads | `select_random_points` | 21.15ms | 17.54ms | 0.8× | 2.8% | PASS |
| file_reads | `select_random_ranges` | 7.19ms | 5.09ms | 0.7× | 2.9% | PASS |
| file_reads | `covering_index_scan` | 7.15ms | 7.55ms | 1.1× | 2.0% | PASS |
| file_reads | `groupby_scan` | 23.67ms | 24.23ms | 1.0× | 2.1% | PASS |
| file_reads | `index_join` | 11.20ms | 8.38ms | 0.7× | 2.9% | PASS |
| file_reads | `index_join_scan` | 3.16ms | 5.90ms | 1.9× | 4.4% | PASS |
| file_reads | `types_table_scan` | 759.02ms | 559.27ms | 0.7× | 2.0% | PASS |
| file_reads | `table_scan` | 881.45ms | 629.71ms | 0.7× | 2.6% | PASS |
| file_reads | `oltp_read_only` | 129.26ms | 102.33ms | 0.8× | 2.9% | PASS |
| file_writes | `oltp_bulk_insert` | 219.90ms | 270.11ms | 1.2× | 3.3% | PASS |
| file_writes | `oltp_insert` | 19.65ms | 46.83ms | 2.4× | 4.2% | FAIL |
| file_writes | `oltp_update_index` | 155.37ms | 176.03ms | 1.1× | 3.5% | PASS |
| file_writes | `oltp_update_non_index` | 131.02ms | 115.28ms | 0.9× | 3.3% | PASS |
| file_writes | `oltp_delete_insert` | 161.08ms | 139.78ms | 0.9× | 4.9% | PASS |
| file_writes | `oltp_write_only` | 110.24ms | 97.18ms | 0.9× | 5.1% | PASS |
| file_writes | `types_delete_insert` | 125.77ms | 70.22ms | 0.6× | 7.4% | PASS |
| file_writes | `oltp_read_write` | 155.36ms | 147.46ms | 0.9× | 5.8% | PASS |
| ac_reads | `oltp_point_select` | 33.96ms | 30.47ms | 0.9× | 2.2% | PASS |
| ac_reads | `oltp_range_select` | 13.65ms | 12.16ms | 0.9× | 2.1% | PASS |
| ac_reads | `oltp_sum_range` | 13.88ms | 11.76ms | 0.8× | 2.3% | PASS |
| ac_reads | `oltp_order_range` | 2.67ms | 2.62ms | 1.0× | 3.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.37ms | 3.41ms | 1.0× | 3.5% | PASS |
| ac_reads | `oltp_index_scan` | 3.99ms | 5.46ms | 1.4× | 2.7% | PASS |
| ac_reads | `select_random_points` | 21.97ms | 18.73ms | 0.9× | 3.0% | PASS |
| ac_reads | `select_random_ranges` | 6.33ms | 5.42ms | 0.9× | 3.7% | PASS |
| ac_reads | `covering_index_scan` | 5.85ms | 8.04ms | 1.4× | 3.7% | PASS |
| ac_reads | `groupby_scan` | 23.36ms | 24.08ms | 1.0× | 1.5% | PASS |
| ac_reads | `index_join` | 10.85ms | 8.41ms | 0.8× | 2.2% | PASS |
| ac_reads | `index_join_scan` | 3.04ms | 5.94ms | 2.0× | 4.9% | PASS |
| ac_reads | `types_table_scan` | 753.52ms | 556.29ms | 0.7× | 1.4% | PASS |
| ac_reads | `table_scan` | 873.03ms | 625.85ms | 0.7× | 2.8% | PASS |
| ac_reads | `oltp_read_only` | 108.30ms | 104.45ms | 1.0× | 2.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 33.57ms | 38.37ms | 1.1× | 7.0% | PASS |
| ac_writes | `oltp_insert_ac` | 35.33ms | 46.34ms | 1.3× | 9.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 36.91ms | 66.98ms | 1.8× | 7.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 32.94ms | 43.54ms | 1.3× | 8.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 34.75ms | 53.78ms | 1.5× | 6.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 35.03ms | 51.33ms | 1.5× | 6.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 32.50ms | 41.90ms | 1.3× | 6.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 37.47ms | 54.82ms | 1.5× | 3.0% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.35ms | 26.03ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 11.80ms | 12.37ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_sum_range` | 11.41ms | 11.14ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 2.59ms | 2.68ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.34ms | 3.55ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.12ms | 4.52ms | 1.4× | 2.5% | PASS |
| mem_reads | `select_random_points` | 17.32ms | 16.09ms | 0.9× | 1.5% | PASS |
| mem_reads | `select_random_ranges` | 4.83ms | 4.56ms | 0.9× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 5.50ms | 7.85ms | 1.4× | 1.2% | PASS |
| mem_reads | `groupby_scan` | 27.84ms | 27.65ms | 1.0× | 0.5% | PASS |
| mem_reads | `index_join` | 9.22ms | 8.13ms | 0.9× | 2.1% | PASS |
| mem_reads | `index_join_scan` | 2.81ms | 5.21ms | 1.9× | 2.0% | PASS |
| mem_reads | `types_table_scan` | 842.89ms | 675.69ms | 0.8× | 0.5% | PASS |
| mem_reads | `table_scan` | 949.04ms | 743.85ms | 0.8× | 0.5% | PASS |
| mem_reads | `oltp_read_only` | 100.87ms | 106.22ms | 1.1× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 165.75ms | 228.12ms | 1.4× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 13.36ms | 26.96ms | 2.0× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 48.49ms | 97.34ms | 2.0× | 1.7% | PASS |
| mem_writes | `oltp_update_non_index` | 35.27ms | 58.40ms | 1.7× | 1.7% | PASS |
| mem_writes | `oltp_delete_insert` | 39.08ms | 70.15ms | 1.8× | 1.5% | PASS |
| mem_writes | `oltp_write_only` | 20.64ms | 41.21ms | 2.0× | 1.5% | PASS |
| mem_writes | `types_delete_insert` | 28.23ms | 35.37ms | 1.3× | 1.2% | PASS |
| mem_writes | `oltp_read_write` | 68.20ms | 97.32ms | 1.4× | 1.3% | PASS |
| file_reads | `oltp_point_select` | 52.05ms | 31.93ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 14.81ms | 13.44ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 14.39ms | 12.12ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 2.94ms | 2.88ms | 1.0× | 1.8% | PASS |
| file_reads | `oltp_distinct_range` | 3.73ms | 3.73ms | 1.0× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 5.82ms | 5.55ms | 1.0× | 1.9% | PASS |
| file_reads | `select_random_points` | 20.55ms | 17.49ms | 0.9× | 1.1% | PASS |
| file_reads | `select_random_ranges` | 7.61ms | 5.30ms | 0.7× | 1.7% | PASS |
| file_reads | `covering_index_scan` | 8.24ms | 8.73ms | 1.1× | 1.3% | PASS |
| file_reads | `groupby_scan` | 28.38ms | 28.02ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 10.81ms | 8.74ms | 0.8× | 2.3% | PASS |
| file_reads | `index_join_scan` | 3.18ms | 5.50ms | 1.7× | 2.4% | PASS |
| file_reads | `types_table_scan` | 844.66ms | 678.38ms | 0.8× | 0.4% | PASS |
| file_reads | `table_scan` | 948.45ms | 744.16ms | 0.8× | 0.7% | PASS |
| file_reads | `oltp_read_only` | 135.78ms | 113.78ms | 0.8× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 229.23ms | 289.91ms | 1.3× | 4.3% | PASS |
| file_writes | `oltp_insert` | 19.50ms | 49.76ms | 2.6× | 4.0% | FAIL |
| file_writes | `oltp_update_index` | 141.41ms | 179.82ms | 1.3× | 4.7% | PASS |
| file_writes | `oltp_update_non_index` | 119.84ms | 115.45ms | 1.0× | 7.0% | PASS |
| file_writes | `oltp_delete_insert` | 145.38ms | 140.13ms | 1.0× | 2.6% | PASS |
| file_writes | `oltp_write_only` | 100.25ms | 92.82ms | 0.9× | 3.8% | PASS |
| file_writes | `types_delete_insert` | 104.06ms | 71.20ms | 0.7× | 3.0% | PASS |
| file_writes | `oltp_read_write` | 153.03ms | 146.29ms | 1.0× | 4.5% | PASS |
| ac_reads | `oltp_point_select` | 35.15ms | 32.10ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 13.08ms | 13.44ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_sum_range` | 12.67ms | 12.06ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 2.77ms | 2.82ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_distinct_range` | 3.58ms | 3.72ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 4.17ms | 5.41ms | 1.3× | 1.9% | PASS |
| ac_reads | `select_random_points` | 19.12ms | 17.41ms | 0.9× | 1.1% | PASS |
| ac_reads | `select_random_ranges` | 6.12ms | 5.43ms | 0.9× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 6.65ms | 8.85ms | 1.3× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 28.36ms | 28.02ms | 1.0× | 0.6% | PASS |
| ac_reads | `index_join` | 10.33ms | 8.99ms | 0.9× | 1.7% | PASS |
| ac_reads | `index_join_scan` | 3.10ms | 5.53ms | 1.8× | 2.0% | PASS |
| ac_reads | `types_table_scan` | 842.29ms | 675.88ms | 0.8× | 0.5% | PASS |
| ac_reads | `table_scan` | 950.86ms | 745.64ms | 0.8× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 116.30ms | 116.40ms | 1.0× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 31.97ms | 35.99ms | 1.1× | 3.4% | PASS |
| ac_writes | `oltp_insert_ac` | 34.78ms | 49.80ms | 1.4× | 5.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 34.63ms | 62.38ms | 1.8× | 3.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 29.23ms | 41.41ms | 1.4× | 3.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 34.35ms | 50.60ms | 1.5× | 3.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 33.01ms | 49.81ms | 1.5× | 3.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 28.36ms | 43.40ms | 1.5× | 4.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 37.33ms | 55.65ms | 1.5× | 3.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.89ms | 32.18ms | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_range_select` | 17.54ms | 20.98ms | 1.2× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 16.50ms | 18.89ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 3.44ms | 3.77ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 4.39ms | 4.81ms | 1.1× | 0.6% | PASS |
| mem_reads | `oltp_index_scan` | 4.14ms | 5.39ms | 1.3× | 1.0% | PASS |
| mem_reads | `select_random_points` | 26.29ms | 27.10ms | 1.0× | 1.0% | PASS |
| mem_reads | `select_random_ranges` | 6.46ms | 7.47ms | 1.2× | 0.9% | PASS |
| mem_reads | `covering_index_scan` | 6.57ms | 9.46ms | 1.4× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 35.74ms | 37.61ms | 1.1× | 0.4% | PASS |
| mem_reads | `index_join` | 7.18ms | 10.23ms | 1.4× | 0.7% | PASS |
| mem_reads | `index_join_scan` | 3.48ms | 5.72ms | 1.6× | 1.1% | PASS |
| mem_reads | `types_table_scan` | 1.01s | 792.21ms | 0.8× | 0.5% | PASS |
| mem_reads | `table_scan` | 1.17s | 899.43ms | 0.8× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 134.80ms | 153.72ms | 1.1× | 0.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 208.52ms | 266.52ms | 1.3× | 0.3% | PASS |
| mem_writes | `oltp_insert` | 16.67ms | 28.76ms | 1.7× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 58.42ms | 107.94ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_update_non_index` | 42.51ms | 68.62ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_delete_insert` | 42.86ms | 78.96ms | 1.8× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 23.06ms | 46.09ms | 2.0× | 1.0% | PASS |
| mem_writes | `types_delete_insert` | 27.34ms | 40.76ms | 1.5× | 0.6% | PASS |
| mem_writes | `oltp_read_write` | 85.20ms | 125.42ms | 1.5× | 0.7% | PASS |
| file_reads | `oltp_point_select` | 58.89ms | 38.94ms | 0.7× | 0.4% | PASS |
| file_reads | `oltp_range_select` | 21.16ms | 21.80ms | 1.0× | 0.7% | PASS |
| file_reads | `oltp_sum_range` | 19.94ms | 19.74ms | 1.0× | 0.7% | PASS |
| file_reads | `oltp_order_range` | 3.85ms | 3.92ms | 1.0× | 0.9% | PASS |
| file_reads | `oltp_distinct_range` | 4.80ms | 4.95ms | 1.0× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 7.47ms | 6.41ms | 0.9× | 0.9% | PASS |
| file_reads | `select_random_points` | 30.11ms | 28.23ms | 0.9× | 0.7% | PASS |
| file_reads | `select_random_ranges` | 9.81ms | 8.39ms | 0.9× | 0.6% | PASS |
| file_reads | `covering_index_scan` | 9.86ms | 10.48ms | 1.1× | 0.6% | PASS |
| file_reads | `groupby_scan` | 36.35ms | 37.97ms | 1.0× | 0.4% | PASS |
| file_reads | `index_join` | 9.17ms | 11.00ms | 1.2× | 1.0% | PASS |
| file_reads | `index_join_scan` | 3.95ms | 5.99ms | 1.5× | 0.8% | PASS |
| file_reads | `types_table_scan` | 1.01s | 789.81ms | 0.8× | 0.4% | PASS |
| file_reads | `table_scan` | 1.18s | 888.38ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_read_only` | 179.32ms | 163.15ms | 0.9× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 266.21ms | 327.64ms | 1.2× | 2.5% | PASS |
| file_writes | `oltp_insert` | 41.83ms | 47.44ms | 1.1× | 4.6% | PASS |
| file_writes | `oltp_update_index` | 172.98ms | 175.75ms | 1.0× | 2.0% | PASS |
| file_writes | `oltp_update_non_index` | 144.61ms | 119.84ms | 0.8× | 2.4% | PASS |
| file_writes | `oltp_delete_insert` | 142.87ms | 139.59ms | 1.0× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 108.83ms | 98.59ms | 0.9× | 3.5% | PASS |
| file_writes | `types_delete_insert` | 91.38ms | 79.46ms | 0.9× | 5.3% | PASS |
| file_writes | `oltp_read_write` | 174.77ms | 177.48ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_point_select` | 38.29ms | 38.94ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_range_select` | 18.92ms | 21.80ms | 1.2× | 0.9% | PASS |
| ac_reads | `oltp_sum_range` | 17.97ms | 19.71ms | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_order_range` | 3.65ms | 3.94ms | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_distinct_range` | 4.59ms | 4.98ms | 1.1× | 0.6% | PASS |
| ac_reads | `oltp_index_scan` | 5.53ms | 6.42ms | 1.2× | 0.9% | PASS |
| ac_reads | `select_random_points` | 28.05ms | 28.16ms | 1.0× | 0.9% | PASS |
| ac_reads | `select_random_ranges` | 7.77ms | 8.39ms | 1.1× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 7.82ms | 10.49ms | 1.3× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 36.12ms | 38.00ms | 1.1× | 0.4% | PASS |
| ac_reads | `index_join` | 8.20ms | 11.05ms | 1.3× | 0.7% | PASS |
| ac_reads | `index_join_scan` | 3.79ms | 6.00ms | 1.6× | 0.9% | PASS |
| ac_reads | `types_table_scan` | 1.01s | 792.49ms | 0.8× | 0.4% | PASS |
| ac_reads | `table_scan` | 1.19s | 890.72ms | 0.7× | 1.3% | PASS |
| ac_reads | `oltp_read_only` | 150.88ms | 164.04ms | 1.1× | 0.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 28.32ms | 37.02ms | 1.3× | 3.4% | PASS |
| ac_writes | `oltp_insert_ac` | 30.32ms | 58.09ms | 1.9× | 3.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 31.50ms | 75.60ms | 2.4× | 5.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 28.43ms | 48.66ms | 1.7× | 3.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 29.80ms | 62.98ms | 2.1× | 4.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 30.12ms | 59.85ms | 2.0× | 3.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 28.09ms | 49.92ms | 1.8× | 3.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 34.88ms | 69.88ms | 2.0× | 3.9% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 25s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 31.62ms | 38.00ms | 83.2% | 1.1% | PASS |
| `status_dirty_many_tables` | 34.91ms | 42.00ms | 83.1% | 0.8% | PASS |
| `diff_regular_working_one_table` | 30.23ms | 33.00ms | 91.6% | 0.9% | PASS |
| `diff_regular_working_many_tables` | 39.97ms | 50.00ms | 79.9% | 1.0% | PASS |
| `diff_stat_working_many_tables` | 40.84ms | 48.00ms | 85.1% | 1.2% | PASS |
| `diff_schema_working_many_tables` | 40.41ms | 48.00ms | 84.2% | 0.9% | PASS |
| `branch_list_many_branches` | 23.04ms | 25.00ms | 92.1% | 1.5% | PASS |
| `branch_create_delete` | 25.59ms | 27.00ms | 94.8% | 1.7% | PASS |
| `at_literal_deep_history` | 25.12ms | 28.00ms | 89.7% | 2.3% | PASS |
| `diff_literal_deep_history` | 24.79ms | 28.00ms | 88.5% | 1.1% | PASS |
| `history_literal_deep_history` | 25.97ms | 30.00ms | 86.6% | 1.1% | PASS |
| `checkout_branch_clean` | 32.05ms | 43.00ms | 74.5% | 1.4% | PASS |
| `merge_data_no_conflicts` | 27.81ms | 33.00ms | 84.3% | 0.9% | PASS |
| `merge_data_secondary_index` | 858.17ms | 944.00ms | 90.9% | 0.6% | PASS |
| `merge_schema_no_conflicts` | 21.85ms | 24.00ms | 91.0% | 1.3% | PASS |
| `merge_data_conflicts` | 30.44ms | 33.00ms | 92.3% | 0.7% | PASS |
| `merge_data_conflicts_with_resolve` | 31.33ms | 34.00ms | 92.2% | 0.7% | PASS |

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
| copy_fsync | candidate | 61.896 | 56.502–63.506 | 38.539 | 1615.61 | 107968301 |
| push_initial | candidate | 503.274 | 496.872–510.865 | 482.806 | 198.70 | 107956807 |
| clone_initial | candidate | 529.535 | 526.397–534.181 | 502.713 | 188.84 | 108475105 |
| push_noop | candidate | 0.639 | 0.572–0.734 | 0.359 | — | 0 |
| fetch_noop | candidate | 0.184 | 0.148–0.193 | 0.187 | — | 0 |
| push_incremental | candidate | 64.299 | 63.437–65.170 | 61.240 | 15.55 | 7909775 |
| fetch_incremental | candidate | 77.905 | 77.152–79.407 | 75.532 | 12.84 | 7910084 |
| pull_fast_forward | candidate | 77.402 | 76.353–78.568 | 74.118 | 12.92 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.41 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.34 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.95 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.95 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.95 | 10.743 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.95 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.95 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 5552.692 | 5525.807–5572.318 | 331.573 | 180.09 | 1087718066 |
| push_initial | candidate | 7297.038 | 7165.707–7391.910 | 3553.269 | 137.04 | 1079566310 |
| clone_initial | candidate | 7637.514 | 7444.726–7973.940 | 3867.745 | 130.93 | 1102407396 |
| push_noop | candidate | 0.621 | 0.617–0.629 | 0.290 | — | 0 |
| fetch_noop | candidate | 0.125 | 0.109–0.133 | 0.126 | — | 0 |
| push_incremental | candidate | 239.347 | 229.870–253.734 | 183.527 | 4.18 | 15806003 |
| fetch_incremental | candidate | 277.378 | 258.845–287.556 | 198.850 | 3.61 | 15806513 |
| pull_fast_forward | candidate | 279.717 | 266.155–291.267 | 209.610 | 3.58 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.71 | 2091.621 | 1087.622 | 263435 | 20541 |
| clone_initial | candidate | 131.69 | 2178.419 | 1133.868 | 284101 | 32259 |
| push_noop | candidate | 44.49 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.49 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.36 | 46.501 | 15.928 | 10057 | 313 |
| fetch_incremental | candidate | 50.48 | 62.081 | 15.928 | 13856 | 313 |
| pull_fast_forward | candidate | 50.57 | 62.084 | 16.978 | 13872 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
