# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-28 21:51 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/52376867798)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.10× | 1.5% | **PASS** |
| Writes | 1.65× | 1.0% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.93× | 1.2% | **PASS** |
| Writes | 1.19× | 1.5% | **PASS** |
| Autocommit writes | 1.94× | 1.7% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.12× | 1.1% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.07× | 1.6% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.09× | 2.6% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.13× | 0.9% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.60× | 0.9% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.69× | 1.3% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.71× | 1.2% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.61× | 0.6% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.92× | 0.9% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.90× | 1.6% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.92× | 3.0% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.97× | 0.7% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.32× | 1.3% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.03× | 2.3% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.03× | 2.3% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.37× | 1.2% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.06× | 1.6% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.02× | 1.7% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.06× | 2.5% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.09× | 0.9% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.11× | 1.7% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 1.83× | 3.3% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 1.73× | 1.6% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.09× | 1.4% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 16.17ms | 18.10ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 8.20ms | 8.72ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 7.48ms | 8.36ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 2.05ms | 2.17ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 2.70ms | 2.91ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.82ms | 3.68ms | 1.3× | 1.7% | PASS |
| mem_reads | `select_random_points` | 10.67ms | 9.50ms | 0.9× | 1.1% | PASS |
| mem_reads | `select_random_ranges` | 3.24ms | 3.30ms | 1.0× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 4.80ms | 6.80ms | 1.4× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 21.25ms | 22.65ms | 1.1× | 0.4% | PASS |
| mem_reads | `index_join` | 4.28ms | 6.45ms | 1.5× | 1.4% | PASS |
| mem_reads | `index_join_scan` | 2.42ms | 4.30ms | 1.8× | 3.3% | PASS |
| mem_reads | `types_table_scan` | 764.22ms | 504.72ms | 0.7× | 0.7% | PASS |
| mem_reads | `table_scan` | 862.59ms | 581.74ms | 0.7× | 0.9% | PASS |
| mem_reads | `oltp_read_only` | 73.31ms | 80.30ms | 1.1× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 108.30ms | 160.57ms | 1.5× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 9.78ms | 16.61ms | 1.7× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 35.78ms | 64.93ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 23.71ms | 37.29ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 32.51ms | 50.93ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 15.68ms | 29.89ms | 1.9× | 0.9% | PASS |
| mem_writes | `types_delete_insert` | 16.75ms | 20.97ms | 1.3× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 45.51ms | 68.48ms | 1.5× | 0.8% | PASS |
| file_reads | `oltp_point_select` | 37.61ms | 22.86ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 10.26ms | 9.25ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_sum_range` | 9.50ms | 8.87ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 2.25ms | 2.21ms | 1.0× | 2.4% | PASS |
| file_reads | `oltp_distinct_range` | 2.90ms | 2.94ms | 1.0× | 2.5% | PASS |
| file_reads | `oltp_index_scan` | 5.05ms | 4.24ms | 0.8× | 1.4% | PASS |
| file_reads | `select_random_points` | 12.89ms | 10.12ms | 0.8× | 1.5% | PASS |
| file_reads | `select_random_ranges` | 5.33ms | 3.75ms | 0.7× | 1.6% | PASS |
| file_reads | `covering_index_scan` | 7.07ms | 7.24ms | 1.0× | 0.8% | PASS |
| file_reads | `groupby_scan` | 22.12ms | 22.60ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 5.50ms | 6.59ms | 1.2× | 1.5% | PASS |
| file_reads | `index_join_scan` | 2.69ms | 4.45ms | 1.7× | 3.0% | PASS |
| file_reads | `types_table_scan` | 763.55ms | 504.54ms | 0.7× | 0.4% | PASS |
| file_reads | `table_scan` | 856.47ms | 578.29ms | 0.7× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 101.09ms | 86.01ms | 0.9× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 117.86ms | 169.99ms | 1.4× | 1.3% | PASS |
| file_writes | `oltp_insert` | 12.86ms | 18.44ms | 1.4× | 1.0% | PASS |
| file_writes | `oltp_update_index` | 48.47ms | 72.14ms | 1.5× | 1.2% | PASS |
| file_writes | `oltp_update_non_index` | 34.72ms | 40.85ms | 1.2× | 1.0% | PASS |
| file_writes | `oltp_delete_insert` | 42.23ms | 55.23ms | 1.3× | 1.3% | PASS |
| file_writes | `oltp_write_only` | 25.51ms | 35.63ms | 1.4× | 1.6% | PASS |
| file_writes | `types_delete_insert` | 23.61ms | 24.54ms | 1.0× | 2.0% | PASS |
| file_writes | `oltp_read_write` | 55.05ms | 71.70ms | 1.3× | 1.4% | PASS |
| ac_reads | `oltp_point_select` | 22.48ms | 22.40ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_range_select` | 8.65ms | 9.11ms | 1.1× | 2.0% | PASS |
| ac_reads | `oltp_sum_range` | 8.00ms | 8.78ms | 1.1× | 1.7% | PASS |
| ac_reads | `oltp_order_range` | 2.13ms | 2.20ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_distinct_range` | 2.76ms | 2.88ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 3.56ms | 4.07ms | 1.1× | 2.0% | PASS |
| ac_reads | `select_random_points` | 11.42ms | 10.01ms | 0.9× | 1.1% | PASS |
| ac_reads | `select_random_ranges` | 3.93ms | 3.77ms | 1.0× | 1.7% | PASS |
| ac_reads | `covering_index_scan` | 5.61ms | 7.26ms | 1.3× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 21.77ms | 22.67ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 4.82ms | 6.53ms | 1.4× | 1.7% | PASS |
| ac_reads | `index_join_scan` | 2.58ms | 4.33ms | 1.7× | 2.7% | PASS |
| ac_reads | `types_table_scan` | 759.06ms | 503.27ms | 0.7× | 0.2% | PASS |
| ac_reads | `table_scan` | 858.78ms | 579.44ms | 0.7× | 0.7% | PASS |
| ac_reads | `oltp_read_only` | 81.49ms | 86.16ms | 1.1× | 0.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.41ms | 13.07ms | 1.6× | 0.8% | PASS |
| ac_writes | `oltp_insert_ac` | 9.58ms | 19.63ms | 2.0× | 1.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.25ms | 28.03ms | 2.7× | 1.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.57ms | 16.10ms | 1.9× | 1.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.37ms | 22.07ms | 2.4× | 2.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.54ms | 21.87ms | 2.3× | 2.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.41ms | 16.67ms | 2.0× | 2.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.90ms | 25.35ms | 2.1× | 1.2% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.52ms | 27.35ms | 1.0× | 1.9% | PASS |
| mem_reads | `oltp_range_select` | 13.93ms | 12.82ms | 0.9× | 1.3% | PASS |
| mem_reads | `oltp_sum_range` | 14.02ms | 12.31ms | 0.9× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 2.72ms | 2.75ms | 1.0× | 2.5% | PASS |
| mem_reads | `oltp_distinct_range` | 3.47ms | 3.55ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_index_scan` | 3.22ms | 5.25ms | 1.6× | 1.6% | PASS |
| mem_reads | `select_random_points` | 21.27ms | 18.94ms | 0.9× | 1.5% | PASS |
| mem_reads | `select_random_ranges` | 5.42ms | 5.04ms | 0.9× | 1.9% | PASS |
| mem_reads | `covering_index_scan` | 5.27ms | 7.88ms | 1.5× | 0.8% | PASS |
| mem_reads | `groupby_scan` | 26.30ms | 26.96ms | 1.0× | 0.5% | PASS |
| mem_reads | `index_join` | 10.91ms | 9.14ms | 0.8× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 3.07ms | 6.33ms | 2.1× | 2.0% | PASS |
| mem_reads | `types_table_scan` | 893.83ms | 653.39ms | 0.7× | 5.3% | PASS |
| mem_reads | `table_scan` | 1.06s | 712.39ms | 0.7× | 8.6% | PASS |
| mem_reads | `oltp_read_only` | 115.07ms | 111.08ms | 1.0× | 1.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 161.88ms | 222.46ms | 1.4× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 12.89ms | 28.20ms | 2.2× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 56.32ms | 114.60ms | 2.0× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 40.99ms | 65.87ms | 1.6× | 2.1% | PASS |
| mem_writes | `oltp_delete_insert` | 45.22ms | 80.87ms | 1.8× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 23.48ms | 47.05ms | 2.0× | 1.5% | PASS |
| mem_writes | `types_delete_insert` | 32.72ms | 38.63ms | 1.2× | 1.3% | PASS |
| mem_writes | `oltp_read_write` | 80.45ms | 109.80ms | 1.4× | 2.4% | PASS |
| file_reads | `oltp_point_select` | 54.55ms | 33.81ms | 0.6× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 16.93ms | 13.63ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 16.95ms | 13.05ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 3.09ms | 2.89ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_distinct_range` | 3.85ms | 3.67ms | 1.0× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 6.04ms | 5.91ms | 1.0× | 1.8% | PASS |
| file_reads | `select_random_points` | 24.23ms | 19.49ms | 0.8× | 2.4% | PASS |
| file_reads | `select_random_ranges` | 8.02ms | 5.65ms | 0.7× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 8.11ms | 8.60ms | 1.1× | 1.1% | PASS |
| file_reads | `groupby_scan` | 26.56ms | 27.02ms | 1.0× | 0.5% | PASS |
| file_reads | `index_join` | 12.66ms | 9.40ms | 0.7× | 1.9% | PASS |
| file_reads | `index_join_scan` | 3.51ms | 6.47ms | 1.8× | 3.0% | PASS |
| file_reads | `types_table_scan` | 882.83ms | 641.90ms | 0.7× | 3.5% | PASS |
| file_reads | `table_scan` | 1.02s | 718.97ms | 0.7× | 4.6% | PASS |
| file_reads | `oltp_read_only` | 149.68ms | 117.43ms | 0.8× | 1.6% | PASS |
| file_writes | `oltp_bulk_insert` | 244.76ms | 298.68ms | 1.2× | 3.9% | PASS |
| file_writes | `oltp_insert` | 30.07ms | 54.37ms | 1.8× | 1.4% | PASS |
| file_writes | `oltp_update_index` | 175.38ms | 200.43ms | 1.1× | 2.1% | PASS |
| file_writes | `oltp_update_non_index` | 148.52ms | 131.98ms | 0.9× | 1.4% | PASS |
| file_writes | `oltp_delete_insert` | 184.80ms | 155.29ms | 0.8× | 2.6% | PASS |
| file_writes | `oltp_write_only` | 123.93ms | 107.17ms | 0.9× | 1.1% | PASS |
| file_writes | `types_delete_insert` | 147.29ms | 87.46ms | 0.6× | 5.4% | PASS |
| file_writes | `oltp_read_write` | 186.74ms | 173.09ms | 0.9× | 2.5% | PASS |
| ac_reads | `oltp_point_select` | 38.45ms | 34.01ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_range_select` | 15.08ms | 13.58ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 15.25ms | 13.13ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 2.89ms | 2.89ms | 1.0× | 2.5% | PASS |
| ac_reads | `oltp_distinct_range` | 3.64ms | 3.68ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_index_scan` | 4.37ms | 5.95ms | 1.4× | 2.4% | PASS |
| ac_reads | `select_random_points` | 22.78ms | 19.54ms | 0.9× | 1.8% | PASS |
| ac_reads | `select_random_ranges` | 6.62ms | 5.67ms | 0.9× | 1.7% | PASS |
| ac_reads | `covering_index_scan` | 6.39ms | 8.58ms | 1.3× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 26.46ms | 27.11ms | 1.0× | 0.6% | PASS |
| ac_reads | `index_join` | 11.63ms | 9.29ms | 0.8× | 2.2% | PASS |
| ac_reads | `index_join_scan` | 3.27ms | 6.41ms | 2.0× | 4.2% | PASS |
| ac_reads | `types_table_scan` | 853.07ms | 632.74ms | 0.7× | 1.4% | PASS |
| ac_reads | `table_scan` | 967.62ms | 707.59ms | 0.7× | 2.5% | PASS |
| ac_reads | `oltp_read_only` | 122.16ms | 116.94ms | 1.0× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 34.47ms | 41.83ms | 1.2× | 3.3% | PASS |
| ac_writes | `oltp_insert_ac` | 36.37ms | 56.92ms | 1.6× | 3.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 36.82ms | 91.84ms | 2.5× | 3.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 33.43ms | 55.28ms | 1.7× | 3.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 35.73ms | 73.60ms | 2.1× | 4.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 34.89ms | 69.66ms | 2.0× | 2.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 33.90ms | 55.26ms | 1.6× | 3.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 40.25ms | 80.73ms | 2.0× | 6.3% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.66ms | 20.35ms | 1.0× | 2.8% | PASS |
| mem_reads | `oltp_range_select` | 8.61ms | 9.55ms | 1.1× | 3.3% | PASS |
| mem_reads | `oltp_sum_range` | 8.24ms | 8.88ms | 1.1× | 4.3% | PASS |
| mem_reads | `oltp_order_range` | 1.95ms | 2.07ms | 1.1× | 2.7% | PASS |
| mem_reads | `oltp_distinct_range` | 2.53ms | 2.73ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_index_scan` | 2.38ms | 3.58ms | 1.5× | 2.9% | PASS |
| mem_reads | `select_random_points` | 15.26ms | 13.67ms | 0.9× | 3.4% | PASS |
| mem_reads | `select_random_ranges` | 3.50ms | 3.62ms | 1.0× | 2.6% | PASS |
| mem_reads | `covering_index_scan` | 4.45ms | 6.21ms | 1.4× | 0.4% | PASS |
| mem_reads | `groupby_scan` | 21.34ms | 22.06ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 6.97ms | 6.49ms | 0.9× | 4.1% | PASS |
| mem_reads | `index_join_scan` | 2.06ms | 3.73ms | 1.8× | 2.4% | PASS |
| mem_reads | `types_table_scan` | 712.25ms | 539.91ms | 0.8× | 0.4% | PASS |
| mem_reads | `table_scan` | 794.54ms | 597.05ms | 0.8× | 1.8% | PASS |
| mem_reads | `oltp_read_only` | 81.75ms | 84.51ms | 1.0× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.30ms | 179.77ms | 1.3× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 10.77ms | 21.31ms | 2.0× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 37.99ms | 76.98ms | 2.0× | 1.1% | PASS |
| mem_writes | `oltp_update_non_index` | 26.51ms | 45.84ms | 1.7× | 1.4% | PASS |
| mem_writes | `oltp_delete_insert` | 30.50ms | 56.59ms | 1.9× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 15.46ms | 32.67ms | 2.1× | 1.6% | PASS |
| mem_writes | `types_delete_insert` | 22.18ms | 28.40ms | 1.3× | 2.0% | PASS |
| mem_writes | `oltp_read_write` | 54.64ms | 77.35ms | 1.4× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 42.40ms | 25.91ms | 0.6× | 2.5% | PASS |
| file_reads | `oltp_range_select` | 11.36ms | 10.44ms | 0.9× | 4.1% | PASS |
| file_reads | `oltp_sum_range` | 11.08ms | 9.86ms | 0.9× | 3.9% | PASS |
| file_reads | `oltp_order_range` | 2.30ms | 2.21ms | 1.0× | 3.0% | PASS |
| file_reads | `oltp_distinct_range` | 2.84ms | 2.87ms | 1.0× | 3.5% | PASS |
| file_reads | `oltp_index_scan` | 4.51ms | 4.21ms | 0.9× | 3.4% | PASS |
| file_reads | `select_random_points` | 16.94ms | 14.49ms | 0.9× | 4.2% | PASS |
| file_reads | `select_random_ranges` | 6.04ms | 4.29ms | 0.7× | 3.5% | PASS |
| file_reads | `covering_index_scan` | 6.62ms | 6.80ms | 1.0× | 0.8% | PASS |
| file_reads | `groupby_scan` | 21.63ms | 22.18ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 8.53ms | 6.82ms | 0.8× | 2.9% | PASS |
| file_reads | `index_join_scan` | 2.42ms | 4.18ms | 1.7× | 3.6% | PASS |
| file_reads | `types_table_scan` | 712.95ms | 540.36ms | 0.8× | 0.3% | PASS |
| file_reads | `table_scan` | 796.40ms | 596.67ms | 0.7× | 1.1% | PASS |
| file_reads | `oltp_read_only` | 110.08ms | 91.98ms | 0.8× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 201.35ms | 244.98ms | 1.2× | 2.1% | PASS |
| file_writes | `oltp_insert` | 26.16ms | 45.63ms | 1.7× | 2.4% | PASS |
| file_writes | `oltp_update_index` | 142.30ms | 159.13ms | 1.1× | 1.9% | PASS |
| file_writes | `oltp_update_non_index` | 119.19ms | 107.23ms | 0.9× | 2.2% | PASS |
| file_writes | `oltp_delete_insert` | 145.90ms | 125.81ms | 0.9× | 3.3% | PASS |
| file_writes | `oltp_write_only` | 104.31ms | 89.21ms | 0.9× | 2.4% | PASS |
| file_writes | `types_delete_insert` | 112.02ms | 69.64ms | 0.6× | 2.5% | PASS |
| file_writes | `oltp_read_write` | 146.35ms | 133.90ms | 0.9× | 1.9% | PASS |
| ac_reads | `oltp_point_select` | 27.70ms | 25.64ms | 0.9× | 2.4% | PASS |
| ac_reads | `oltp_range_select` | 9.53ms | 10.35ms | 1.1× | 4.7% | PASS |
| ac_reads | `oltp_sum_range` | 9.22ms | 9.78ms | 1.1× | 4.1% | PASS |
| ac_reads | `oltp_order_range` | 2.08ms | 2.17ms | 1.0× | 3.2% | PASS |
| ac_reads | `oltp_distinct_range` | 2.73ms | 2.84ms | 1.0× | 3.0% | PASS |
| ac_reads | `oltp_index_scan` | 3.20ms | 4.20ms | 1.3× | 2.1% | PASS |
| ac_reads | `select_random_points` | 15.68ms | 14.30ms | 0.9× | 4.2% | PASS |
| ac_reads | `select_random_ranges` | 4.55ms | 4.23ms | 0.9× | 4.7% | PASS |
| ac_reads | `covering_index_scan` | 5.15ms | 6.81ms | 1.3× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 21.48ms | 22.08ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 7.40ms | 6.81ms | 0.9× | 2.5% | PASS |
| ac_reads | `index_join_scan` | 2.25ms | 4.14ms | 1.8× | 3.5% | PASS |
| ac_reads | `types_table_scan` | 712.32ms | 540.91ms | 0.8× | 0.3% | PASS |
| ac_reads | `table_scan` | 796.00ms | 597.44ms | 0.8× | 1.2% | PASS |
| ac_reads | `oltp_read_only` | 92.50ms | 91.87ms | 1.0× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 36.10ms | 41.92ms | 1.2× | 1.3% | PASS |
| ac_writes | `oltp_insert_ac` | 37.20ms | 65.83ms | 1.8× | 1.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 37.41ms | 85.63ms | 2.3× | 1.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 34.66ms | 53.44ms | 1.5× | 1.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 36.50ms | 67.47ms | 1.8× | 2.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 36.58ms | 67.23ms | 1.8× | 1.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 36.15ms | 54.12ms | 1.5× | 1.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 39.26ms | 71.60ms | 1.8× | 2.6% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.37ms | 24.04ms | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_range_select` | 14.01ms | 15.22ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_sum_range` | 13.11ms | 13.71ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_order_range` | 2.67ms | 2.78ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_distinct_range` | 3.23ms | 3.47ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 3.13ms | 4.05ms | 1.3× | 2.2% | PASS |
| mem_reads | `select_random_points` | 20.26ms | 20.85ms | 1.0× | 0.9% | PASS |
| mem_reads | `select_random_ranges` | 4.91ms | 5.63ms | 1.1× | 1.9% | PASS |
| mem_reads | `covering_index_scan` | 4.76ms | 6.72ms | 1.4× | 0.4% | PASS |
| mem_reads | `groupby_scan` | 24.96ms | 26.93ms | 1.1× | 0.4% | PASS |
| mem_reads | `index_join` | 5.75ms | 8.20ms | 1.4× | 1.2% | PASS |
| mem_reads | `index_join_scan` | 2.86ms | 4.82ms | 1.7× | 3.7% | PASS |
| mem_reads | `types_table_scan` | 771.30ms | 555.55ms | 0.7× | 0.5% | PASS |
| mem_reads | `table_scan` | 889.09ms | 630.38ms | 0.7× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 96.76ms | 110.39ms | 1.1× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 150.18ms | 188.35ms | 1.3× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 12.35ms | 20.71ms | 1.7× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 46.10ms | 83.87ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 33.62ms | 53.22ms | 1.6× | 0.6% | PASS |
| mem_writes | `oltp_delete_insert` | 34.09ms | 61.01ms | 1.8× | 0.5% | PASS |
| mem_writes | `oltp_write_only` | 18.58ms | 34.78ms | 1.9× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 21.17ms | 31.17ms | 1.5× | 0.5% | PASS |
| mem_writes | `oltp_read_write` | 66.33ms | 95.60ms | 1.4× | 0.7% | PASS |
| file_reads | `oltp_point_select` | 43.20ms | 29.33ms | 0.7× | 0.5% | PASS |
| file_reads | `oltp_range_select` | 16.20ms | 15.77ms | 1.0× | 0.7% | PASS |
| file_reads | `oltp_sum_range` | 15.63ms | 14.49ms | 0.9× | 0.5% | PASS |
| file_reads | `oltp_order_range` | 2.89ms | 2.87ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 3.57ms | 3.59ms | 1.0× | 1.9% | PASS |
| file_reads | `oltp_index_scan` | 5.46ms | 4.95ms | 0.9× | 1.1% | PASS |
| file_reads | `select_random_points` | 23.17ms | 22.18ms | 1.0× | 0.6% | PASS |
| file_reads | `select_random_ranges` | 7.38ms | 6.51ms | 0.9× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 7.05ms | 7.49ms | 1.1× | 0.6% | PASS |
| file_reads | `groupby_scan` | 25.28ms | 27.04ms | 1.1× | 0.3% | PASS |
| file_reads | `index_join` | 7.08ms | 8.69ms | 1.2× | 1.1% | PASS |
| file_reads | `index_join_scan` | 3.17ms | 5.04ms | 1.6× | 1.6% | PASS |
| file_reads | `types_table_scan` | 772.29ms | 555.37ms | 0.7× | 0.4% | PASS |
| file_reads | `table_scan` | 887.61ms | 630.01ms | 0.7× | 1.1% | PASS |
| file_reads | `oltp_read_only` | 130.23ms | 118.12ms | 0.9× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 160.40ms | 198.81ms | 1.2× | 0.8% | PASS |
| file_writes | `oltp_insert` | 15.69ms | 24.20ms | 1.5× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 59.35ms | 89.32ms | 1.5× | 1.1% | PASS |
| file_writes | `oltp_update_non_index` | 45.03ms | 56.11ms | 1.2× | 1.3% | PASS |
| file_writes | `oltp_delete_insert` | 45.95ms | 65.49ms | 1.4× | 1.3% | PASS |
| file_writes | `oltp_write_only` | 28.92ms | 41.20ms | 1.4× | 1.2% | PASS |
| file_writes | `types_delete_insert` | 29.74ms | 36.52ms | 1.2× | 2.7% | PASS |
| file_writes | `oltp_read_write` | 76.60ms | 101.07ms | 1.3× | 0.7% | PASS |
| ac_reads | `oltp_point_select` | 28.60ms | 29.46ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_range_select` | 15.10ms | 15.86ms | 1.1× | 0.7% | PASS |
| ac_reads | `oltp_sum_range` | 14.52ms | 14.56ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_order_range` | 2.85ms | 2.89ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 3.52ms | 3.62ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 4.15ms | 5.04ms | 1.2× | 1.3% | PASS |
| ac_reads | `select_random_points` | 21.69ms | 22.15ms | 1.0× | 0.7% | PASS |
| ac_reads | `select_random_ranges` | 5.90ms | 6.50ms | 1.1× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 5.58ms | 7.49ms | 1.3× | 0.4% | PASS |
| ac_reads | `groupby_scan` | 25.12ms | 27.06ms | 1.1× | 0.3% | PASS |
| ac_reads | `index_join` | 6.38ms | 8.71ms | 1.4× | 1.0% | PASS |
| ac_reads | `index_join_scan` | 3.10ms | 5.00ms | 1.6× | 1.7% | PASS |
| ac_reads | `types_table_scan` | 772.01ms | 555.76ms | 0.7× | 0.5% | PASS |
| ac_reads | `table_scan` | 877.29ms | 629.83ms | 0.7× | 1.5% | PASS |
| ac_reads | `oltp_read_only` | 108.26ms | 117.70ms | 1.1× | 0.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.61ms | 12.59ms | 1.5× | 0.8% | PASS |
| ac_writes | `oltp_insert_ac` | 9.87ms | 20.86ms | 2.1× | 1.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.75ms | 28.98ms | 2.7× | 1.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.98ms | 16.55ms | 1.8× | 1.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.74ms | 22.88ms | 2.3× | 1.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.88ms | 22.04ms | 2.2× | 2.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.57ms | 16.81ms | 2.0× | 1.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.00ms | 26.78ms | 2.1× | 1.3% | PASS |

</details>

</details>

## Version-control latency

Wall time: 6m 29s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 26.45ms | 38.00ms | 69.6% | 1.5% | PASS |
| `status_dirty_many_tables` | 28.92ms | 42.00ms | 68.9% | 1.4% | PASS |
| `diff_regular_working_one_table` | 24.93ms | 33.00ms | 75.5% | 1.0% | PASS |
| `diff_regular_working_many_tables` | 32.90ms | 50.00ms | 65.8% | 1.2% | PASS |
| `diff_stat_working_many_tables` | 32.77ms | 48.00ms | 68.3% | 1.1% | PASS |
| `diff_schema_working_many_tables` | 33.15ms | 48.00ms | 69.1% | 1.2% | PASS |
| `branch_list_many_branches` | 20.00ms | 25.00ms | 80.0% | 2.2% | PASS |
| `branch_create_delete` | 22.20ms | 27.00ms | 82.2% | 2.5% | PASS |
| `at_literal_deep_history` | 21.73ms | 28.00ms | 77.6% | 1.9% | PASS |
| `diff_literal_deep_history` | 21.60ms | 28.00ms | 77.1% | 2.3% | PASS |
| `history_literal_deep_history` | 22.91ms | 30.00ms | 76.4% | 2.2% | PASS |
| `checkout_branch_clean` | 26.91ms | 43.00ms | 62.6% | 1.8% | PASS |
| `merge_data_no_conflicts` | 24.12ms | 33.00ms | 73.1% | 2.6% | PASS |
| `merge_data_secondary_index` | 753.43ms | 944.00ms | 79.8% | 0.8% | PASS |
| `merge_schema_no_conflicts` | 19.31ms | 24.00ms | 80.5% | 2.5% | PASS |
| `merge_data_conflicts` | 26.21ms | 33.00ms | 79.4% | 2.1% | PASS |
| `merge_data_conflicts_with_resolve` | 26.74ms | 34.00ms | 78.6% | 2.0% | PASS |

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
| copy_fsync | candidate | 401.689 | 399.387–525.630 | 31.676 | 248.95 | 107968301 |
| push_initial | candidate | 730.647 | 721.252–766.323 | 355.134 | 136.86 | 107956807 |
| clone_initial | candidate | 889.717 | 882.823–910.838 | 376.916 | 112.40 | 108475105 |
| push_noop | candidate | 0.603 | 0.582–0.634 | 0.318 | — | 0 |
| fetch_noop | candidate | 0.139 | 0.130–0.150 | 0.140 | — | 0 |
| push_incremental | candidate | 69.564 | 67.012–80.224 | 49.578 | 14.38 | 7909775 |
| fetch_incremental | candidate | 76.078 | 72.921–78.516 | 58.300 | 13.14 | 7910084 |
| pull_fast_forward | candidate | 74.748 | 73.411–78.008 | 58.809 | 13.38 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.52 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.40 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.84 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.84 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.84 | 10.738 | 7.910 | 1374 | 125 |
| fetch_incremental | candidate | 41.84 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.84 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 3212.471 | 3204.972–4152.534 | 514.669 | 311.29 | 1087718066 |
| push_initial | candidate | 5737.022 | 5719.720–5762.384 | 3073.192 | 174.31 | 1079566310 |
| clone_initial | candidate | 4348.125 | 4346.898–4869.498 | 3277.961 | 229.98 | 1102407396 |
| push_noop | candidate | 0.443 | 0.420–0.506 | 0.202 | — | 0 |
| fetch_noop | candidate | 0.083 | 0.081–0.083 | 0.085 | — | 0 |
| push_incremental | candidate | 175.424 | 172.233–176.408 | 172.042 | 5.70 | 15806003 |
| fetch_incremental | candidate | 178.806 | 174.436–181.511 | 175.321 | 5.59 | 15806513 |
| pull_fast_forward | candidate | 179.805 | 175.801–181.248 | 175.537 | 5.56 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.83 | 2091.208 | 1087.622 | 263334 | 20541 |
| clone_initial | candidate | 131.57 | 2178.006 | 1133.868 | 284000 | 32259 |
| push_noop | candidate | 44.09 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.09 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.37 | 46.329 | 15.928 | 10015 | 313 |
| fetch_incremental | candidate | 50.67 | 61.909 | 15.928 | 13814 | 313 |
| pull_fast_forward | candidate | 50.59 | 61.912 | 16.978 | 13830 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
