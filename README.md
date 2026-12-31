# SysMon for Windows

**Phase 5B · Concurrent metric collection and UI responsiveness**

SysMon shows overall and per-logical-processor CPU usage, memory, GPU load and memory, available GPU temperatures, disks, network traffic and Windows processes. It refreshes once per second by default. The terminal and [native dashboard](#native-dashboard) show the five busiest processes by default. Use the [Process Explorer](#process-explorer) to search the full live list or inspect a selected process. Open [Hardware](#hardware-monitoring-and-device-graphs) to follow a specific logical processor, GPU, drive or network interface over time. All views share the same Blood collectors. The [live dashboard](#concurrent-collection) collects data and records history on a background worker. [Profile SysMon](#performance-profiling) to check how much CPU and memory the monitor uses and how long each refresh takes. Set [resource alerts](#resource-usage-alerts), [record local SQLite history](#historical-metric-recording), [inspect a timeline](#inspect-a-live-or-recorded-graph) or [browse a recording](#replay-sqlite-history).

## Run the monitor

From the project root in PowerShell, run the built executable. Press **Ctrl+C** to stop.

```powershell
.\build\SysMon.exe
```

On a Windows terminal with virtual terminal processing enabled, memory, available GPU sensors and memory counts, disk space and cumulative network counts appear immediately. CPU and GPU percentages and network speeds appear after one interval. Use at least 80 columns. The process list fits the space below the system metrics using [the current console window height](https://learn.microsoft.com/en-us/windows/console/getconsolescreenbufferinfo). Enlarge the terminal or pipe the output to see more rows.

```text
SysMon  |  PID 30760  |  250 ms  |  CPU window 60  |  Ctrl+C to stop
CPU  [####----------------]  18.8%    Avg  18.8%    Peak  18.8%
Logical CPUs  0= 50.0%  1= 12.5%  2=  0.0%  3= 12.5%
RAM  [############--------]  61.2%   Used 14.34/23.43 GiB   Avail 9.10 GiB
SysMon virtual  131067.918 GiB available / 131072.000 GiB total
GPU 0 Example Graphics  47.5%  52.3°C  D 2.25/8.00 S 0.18/12.00 GiB
Disk C: System [####----]  49.5%  Used 234.83/474.53 GiB  Avail 239.70 GiB
Network  Ethernet  Download 2.00 MiB/s  Upload 64.00 KiB/s
         Received 384.00 MiB  Sent 16.00 MiB  Total 400.00 MiB
Processes  2 of 180  by CPU
       PID     CPU     RAM     WS MiB  Private MiB  Status   Name
      4280   12.5%    2.1%      500.0        635.0  Active   Example.exe
      9056    3.1%    0.5%      120.0         95.0  Active   Editor.exe
```

This illustrative example uses `--cores all --interval-ms 250 --top 2` on a four-logical-processor system. CPU average and peak cover the last 60 overall intervals. GPU memory shows dedicated (D) and shared (S) usage / capacity in GiB. RAM and disk figures show used / total and available space. Each value is rounded independently, so displayed parts can differ from the displayed total by 0.01 GiB.

| Option | Meaning |
| --- | --- |
| `--profile` | Show [performance timings](#performance-profiling) in the dashboard and write a JSON summary to stderr on normal exit in live CLI, dashboard or replay mode. Incompatible with `--history-last`. |
| `--gui` | Open the native Windows dashboard. Use with live options, including `--history` and `--count`. Incompatible with `--history-last`. |
| `--explorer` | Open the dashboard directly in [Process Explorer](#process-explorer). Implies `--gui` and supports live monitoring or replay. |
| `--hardware` | Open [Hardware](#hardware-monitoring-and-device-graphs) directly. Implies `--gui` and supports live monitoring or replay. Choose either `--hardware` or `--explorer`. |
| `--replay FILE` | Open a recorded SysMon database read-only. Requires `--gui`, `--hardware` or `--explorer`. Use separately from live collection, recording and JSON export. |
| `-i`, `--interval-ms` | Milliseconds between samples, from 100 to 60000 inclusive. Default 1000. |
| `-n`, `--count` | Stop after a positive number of intervals. Omit for continuous monitoring. The baseline is excluded. Missing intervals count toward the limit. |
| `--cores` | `auto` (default) fits the grid to the terminal and shows the busiest logical processor if space is tight. `all` shows every logical processor, scrolling if necessary. `off` skips the logical processor query. |
| `--gpu` | `on` (default) includes [GPU monitoring](#gpu-monitoring). `off` skips the adapter and performance queries. |
| `--alerts` | Enable the CPU, RAM, disk and GPU [alert preset](#resource-usage-alerts). Omit all alert options for silent monitoring. |
| `--alert-samples N` | Consecutive samples required to raise or clear an alert. Positive integer, default 3. Requires a preset or threshold. |
| `--history FILE` | Append completed samples to a dedicated local SQLite file. Omit to leave recording off. |
| `--history-limit N` | Keep the newest 1 to 1,000,000 samples across runs. Default 3,600. Requires `--history`. |
| `--history-last N` | Print the newest 1 to 1,000,000 available samples as JSON lines and exit. Requires `--history` and excludes `--history-limit`. |
| `-t`, `--top` | Maximum process rows in the terminal, overview and each saved sample. Default 5. The live explorer can search the full list. Use 0 to disable process collection. |
| `-s`, `--sort` | Rank by `cpu` (default) or `memory` (working set), largest first. |
| `-h`, `--help` | Show all options and exit. |

```powershell
.\build\SysMon.exe --cores all --interval-ms 1000 --count 5
.\build\SysMon.exe --cores all --interval-ms 250 --count 8 --top 2
.\build\SysMon.exe --cores off --count 3
.\build\SysMon.exe --gpu off --count 3
.\build\SysMon.exe --sort memory --top 10
.\build\SysMon.exe -i 1000 -n 5 -s cpu -t 20 | ForEach-Object { $_ }
.\build\SysMon.exe --top 0 --count 3
```

Pipes, files and consoles without virtual terminal support receive one combined line per interval without cursor controls. Both `auto` and `all` include every logical processor in that line. Exit code 0 means completion or a closed output pipe, 1 means an output or history failure, and 2 means a usage error. If a collector fails, its fields show `N/A` with a reason. The other collectors keep reporting, and SysMon retries on the next interval.

Ctrl+C uses the Windows console's interrupt handling. An isolated console test confirmed exit with status `0xC000013A`. A host that passes a literal control character as input may leave the monitor running. Use `--count` for automated runs.

## Native dashboard

Open the live window from PowerShell in the project root after the [build](#build-and-verify).

```powershell
.\build\SysMon.exe --gui
.\build\SysMon.exe --gui --interval-ms 500 --sort memory --top 8 --alerts
.\build\SysMon.exe --gui --history .\build\session.db --count 30
.\build\SysMon.exe --history .\build\session.db --history-last 30
```

**Using the window**

- The first frame says **Measuring** during counter startup and the first interval. Once live, select **CPU**, **Memory**, **GPU** or **Disk** to change the large graph. Each card shows the value at the selected time. The border identifies the selected series.
- CPU uses the existing overall CPU measurement. Memory shows physical RAM in use. GPU shows the highest available engine utilization across adapters. Disk shows capacity used on the fullest readable drive. The leading GPU or drive can change between samples.
- The large graph starts at 0–100%. The network panel uses a shared scale for download and upload, adjusted to the largest displayed rate. It sums interfaces with valid rates, so a VPN and its physical link may count the same traffic twice. `N/A` and gaps indicate missing data. Zero is a valid reading.
- Both graphs use [elapsed time and a shared cursor](#inspect-a-live-or-recorded-graph). The newest reading appears on the right.
- **Refresh** cycles through 500, 1000, 2000 and 5000 ms and any custom starting interval. **Sort by** switches the top processes between CPU share and working set on the next sample. Sorting also changes which process rows are retained in SQLite. `--top 0` disables this panel's collector.
- Resize below 900 logical pixels for two columns of cards and stacked charts. Scroll the body to see additional processes and alerts. The compact table keeps name, PID, CPU and working set. From the overview, use **Esc** or close the window to stop. `--count` closes it after the requested number of samples.
- Use the same [alert options](#resource-usage-alerts) as the CLI. The window shows alert states and stderr reports transitions. Recording is opt-in with `--history`. Read existing rows separately with `--history-last`.

### Process Explorer

Select **Processes** in the dashboard or open a process directly by clicking its overview row. The shortcut clears any previous search and status filter and jumps to the selected row's page. To start in the explorer, run one of these commands after [building SysMon](#build-and-verify).

```powershell
.\build\SysMon.exe --explorer
.\build\SysMon.exe --explorer --sort memory --top 10 --history .\build\explorer.db --count 30
.\build\SysMon.exe --explorer --replay .\build\explorer.db
```

The second command records 30 samples. The live table includes every process in the latest snapshot, even if the overview and database show just the ten largest working sets. The third command opens that recording read-only. A heading such as **10 of 345 recorded** means only those ten rows are available for that interval. Use **‹**, **›** and **Latest** to change recorded samples. **Prev** and **Next** only change the table page. Holding the graph cursor in a live session leaves process sampling running and the table current.

| To do this | Use these controls |
| --- | --- |
| Find an executable | Type part of its name or PID. Search ignores case and surrounding whitespace. Combine it with **All**, **Active**, **Denied**, **Exited** or **Unknown**. Counts cover the full available snapshot. **Clear** resets search and status. |
| Compare readings | Click a column to sort and click again to reverse. Name, PID, CPU, RAM, working set, private bytes and status are sortable. Missing metrics appear last in both directions. Changes here leave overview and recording order alone. |
| Inspect one instance | Select a row to see CPU and RAM meters, working set, private bytes, start time in UTC, cumulative kernel and user CPU time and matching process alerts. In live mode the CPU chart grows from selection up to 60 samples. Gaps indicate missing readings. |
| Navigate | Page through 12 rows at a time. In a narrow window the details appear above the table. The compact table moves RAM and private bytes into details. Choose **Dismiss** to release a selection or **Overview** to return. Outside the search field, **Esc** dismisses a selection, goes back, then closes the overview. |

The explorer is read-only. A process can disappear, fall outside the recorded ranks or lose query access. **Last seen** preserves the dated reading. A missing creation time limits selection to one snapshot. SysMon never follows a replacement process solely because Windows reused the PID. `--top 0` disables live process collection entirely.

#### How Blood keeps the explorer independent

- **Borrowed data and typed sorting.** `process_listing` borrows a slice of `ProcessReading` values. It sorts a separate `Vec<ProcessRank>` containing source indices, PIDs and keys. The `ProcessSortKey` enum keeps byte counts as `u64`, percentages as `f64`, text as strings and missing values explicit. Numeric ties use ascending PID. A generated test varies list size, missing readings, ties and direction.
- **Messages and state.** A native `ui.TextField` emits `ui.FieldChange` through `DashMsg.Search`. The update function uses `match move` to consume each message and applies edits to the field. `Option<ProcessSelection>` owns a selected reading so it can outlive the current snapshot. Only that selection needs a bounded `std.VecDeque` of CPU readings. Replay updates the details without appending to the live chart.
- **Ownership and effects.** The dashboard moves the complete sample into the model. For a limited recording, `save_dashboard_sample` temporarily swaps in the ranked prefix with `std.mem.replace`. A scoped `defer` restores the full vector even if `save_history` propagates an error through `?`. The writer declares `WindowsSqlite`. Searching, sorting and painting need no process handles or database calls. The explorer uses the same worker and schedule as the overview.
- **Native time values.** [GetProcessTimes](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getprocesstimes) supplies the creation time used alongside the PID. The view subtracts the [Windows to Unix epoch offset](https://learn.microsoft.com/en-us/windows/win32/sysinfo/converting-a-time-t-value-to-a-file-time) and checks the nanosecond conversion before constructing a Blood timestamp. Kernel and user values are durations, so dividing by 10 million converts their 100 ns ticks to seconds.

### Hardware monitoring and device graphs

Select **Hardware** in the overview, or open it directly from PowerShell after [building SysMon](#build-and-verify).

```powershell
.\build\SysMon.exe --hardware
.\build\SysMon.exe --hardware --interval-ms 500 --history .\build\devices.db --count 60
.\build\SysMon.exe --hardware --replay .\build\devices.db
```

The first command starts live monitoring. The second records 60 samples and closes. The third opens those samples read-only. Earlier SysMon recordings already contain the device readings. There is no database migration. Choose one starting view per launch, either `--hardware` or `--explorer`. Use **Overview** or **Esc** to return to the main dashboard.

| Category | What to select | Readings |
| --- | --- | --- |
| CPU | A numbered cell or a logical CPU preview | Utilization for that Windows logical processor. The activity grid shows up to 24 processors at once. The arrows page through six previews at a time. |
| Memory | A metric preview | Physical memory in use as a percentage, bytes used or bytes available. |
| GPU | An adapter row and a metric preview | Busiest engine utilization, dedicated memory, shared memory or temperature. The details show the adapter ID, physical index and reported memory capacities. |
| Drives | A local drive and a metric preview | Capacity used as a percentage, bytes used or bytes available to the current user. The graph measures storage space. |
| Network | An interface and a direction | Download or upload speed on that interface. The received and sent counters are cumulative bytes reported by Windows. |

**Inspect a spike.** Select a time range, drag across the large graph or choose **Peak**. The timestamp, previews, detail values and [overview](#native-dashboard) share one cursor. **Fit** adjusts the vertical scale. Minimum, average and peak use every valid reading in the visible range. **Hold** keeps the cursor in place while collection continues. **Go live** follows new data. In replay, use **Latest**, **Older** or **Newer** to navigate the recording. Gold marks refer to alerts for the selected device and applicable metric. The overview retains the complete alert list.

**Missing values.** A disconnected device stays selectable while its readings are in the 3,600-sample buffer or current replay page. Missing samples break the line. Zero is a valid CPU reading or network rate. Some adapters expose no temperature or memory counters. These show `N/A`. With `--gpu off` or `--cores off`, the corresponding category reports that collection is disabled. Narrow windows stack the preview graphs below the details.

#### How Blood connects device readings to graphs

- **Typed identities.** The `DeviceId` enum distinguishes a logical CPU index, physical RAM, a GPU's Windows LUID plus physical index, a drive letter and a network LUID. Reordering two identically named devices leaves each graph attached to its original key. These identifiers describe the sampled Windows configuration. Drive letters can be reassigned and adapter IDs can change across restarts. The recording does not include physical serial numbers.
- **Ownership and borrowing.** Each chart point owns its hardware readings and the alert keys for those devices. The full process table stays in the displayed snapshot. `DeviceReading` uses borrowed `view` fields for GPUs, disks and network adapters, so the renderer can inspect them without copying device names on every lookup. A `Map<DeviceId, u64>` tracks last-seen times and drops expired entries.
- **Optional data and matching.** `ChartSeries.Device(id, sensor)` selects the exact sensor. `match` extracts percentages, raw bytes, rates or degrees Celsius. `Option<f64>` represents missing measurements. The [chart renderer](#how-blood-draws-the-timeline) handles gaps, preserves peaks and scales the selected units.
- **Effects and sampling.** The view uses the existing Windows collectors and their intervals. It adds no native bindings, background workers or OS calls during drawing. The timeline uses the snapshot timestamp for alignment. Individual readings still have their own measurement times. The replay loop supplies `WindowsSqlite` and the window host supplies `ui.WindowHost`. The data selection functions need neither effect.

### Inspect a live or recorded graph

Select **1 min**, **5 min**, **15 min**, **1 hr** or **All**. Both graphs share the same time window. Live mode starts at one minute. Replay starts at **All** on the newest page. The graph spans the available readings in that range. A shorter recording fills the graph, with its actual start and end times shown in UTC.

| Control | Effect |
| --- | --- |
| Click or drag either graph | Inspect the nearest raw sample. Both cursors, the four resource cards, the selected value and the network rates follow that sample. |
| **Fit** | Switch the main graph between 0–100% and a padded range around the visible values. The axis label shows the new bounds. |
| **Peak** | Jump to the first occurrence of the highest value in the visible range. |
| **‹** or **›**, Left or Right arrow | Move one saved reading at a time, shifting the range when you step past its edge. |
| **Hold** | Hold the live charts on the newest reading while sampling, alert evaluation and recording continue. Live processes and alerts stay current. |
| **Home**, **End** | Inspect the first retained reading, or follow the newest one. **Go live** and **Latest** also return to the newest reading. |
| **Older** and **Newer** | Browse adjacent pages in replay when the recording spans more than one page. |

The resource graph reports how many readings were valid. Min, average and peak use every valid reading in the range. Each sample has equal weight in the average. An amber mark above the graph identifies a sample with alert information. Gaps separate unavailable readings, clock resets and pauses longer than three requested intervals. A backward or repeated timestamp advances one requested interval for plotting, preserving insertion order. The selected timestamp still shows the original UTC time to millisecond precision.

### Replay SQLite history

To inspect a spike after a session ends, choose a fresh database path and run both commands from the project root. The first records 80 samples in about 20 seconds. The second opens the recording in the dashboard.

```powershell
.\build\SysMon.exe --gui --history .\build\session.db --interval-ms 250 --count 80 --alerts
.\build\SysMon.exe --gui --replay .\build\session.db
```

Replay uses a read-only SQLite connection and starts no live collectors. Select **Peak** to see the processes and alerts saved at that instant. Process details are limited to the ranks retained by the original `--top` and `--sort` settings. Alerts reflect the original rules. To export JSON, continue using `--history FILE --history-last N` without `--gui`, `--hardware` or `--explorer`.

The live buffer and each replay page hold up to 3,600 samples. At one reading per second that is about an hour, or six minutes at 100 ms. **All** covers the current buffer or page. Opening a live session starts empty even when appending to an existing database. As old points expire, a held cursor at the oldest point advances to the first available reading. Replay pins the newest row ID at open. Reopen to see later writes. If another writer prunes a selected row, SysMon reports its expiry. Page loading is synchronous, so very large process lists can delay a page change.

### How Blood draws the timeline

- **Time and selection.** `std.time.parse_rfc3339` converts the recorded timestamp to an instant. The model uses elapsed milliseconds for horizontal spacing. Binary search locates the range boundary and the closest reading under the pointer.
- **Bounded drawing.** `Series` keeps statistics for the full window. For more than 64 samples, the renderer retains the endpoints and the minimum and maximum in each of 31 time buckets, in timestamp order. Up to 64 vertices cost at most 126 fill triangles on the native canvas. A run number prevents a line from crossing missing data. The selected dot comes directly from the raw reading and can sit off the simplified line.
- **Ownership and effects.** Each decoded row moves into the model. Only the displayed snapshot retains its full process and alert lists. The draw functions borrow data. The replay loop handles `WindowsSqlite`, refreshes the selected row by ID and uses `defer` to release the connection and statements. Read failures propagate as `HistoryError` through `?`.

### Framework investigation and Blood concepts

Blood 0.0.26 ships a [first-party UI package](https://github.com/anomalyco/blood/blob/v0.0.26/pkg/ui/README.md) with experimental Windows support through Win32, Direct3D 12 and DirectWrite. SysMon needs a single window, so it uses `ui.Window` and `ui.Scene` directly. The separate [ui.app runner](https://github.com/anomalyco/blood/tree/v0.0.26/pkg/ui/app) is useful for multiple windows, panels and overlays. The native host, text layout and graphics backend come from [Blood's UI package](https://github.com/anomalyco/blood/blob/v0.0.26/pkg/ui/package.blood). SysMon's application code stays in Blood.

- **Packages and effects.** [package.lock](package.lock) pins the ten resolved packages. The [manifest](package.blood) grants `ui` native FFI and the specific live resize callback `blood_ui_live_relayout_cb`. Only the window loop and presentation need `ui.WindowHost`. A failed window open propagates as `DashboardError` and exits with code 1. Omit `--gui`, `--hardware` and `--explorer` for the terminal.
- **State and messages.** `ui.View<DashMsg>` describes the controls. The `DashMsg` enum lists the events and `match` handles each one. The draw function borrows the model. The update function takes `mut state` to change selection, cadence or sorting. Neither calls Windows collectors.
- **Ownership.** Once per interval, `sample_system` collects the readings and `evaluate_alerts` checks all processes before any limit is applied. `history_sample` consumes the frame with `move`. The optional SQLite writer borrows the limited row, then the dashboard takes ownership of the complete snapshot. A bounded `std.VecDeque` stores the chart values and card details. `Option<f64>` keeps missing measurements distinct from zero.
- **Timing and cleanup.** The host waits for input or the remaining monotonic interval. Repaints can use the latest snapshot without taking a new sample. `defer` closes the window, GPU query and writer on normal exit and propagated failures. The [live worker](#concurrent-collection) handles collection and SQLite writes. A slow query can delay the next frame while the window continues to handle input. Each collector retains its own timestamp.

## Concurrent collection

The dashboard opens while Windows initializes the counters. Try opening Hardware or Process Explorer, changing the refresh interval or holding the graph while the monitor records.

```powershell
.\build\SysMon.exe --gui --profile --interval-ms 100 --history .\build\live.db
.\build\SysMon.exe --hardware --profile --count 30
.\build\SysMon.exe --explorer --profile --interval-ms 250
```

Click **Profile +** to inspect **Read overlap** and **UI delivery**. A positive overlap means the process and device acquisition intervals intersected. Delivery measures how long the completed frame waited for the window to accept it. A slow sensor or busy disk can still delay the next reading. The window continues handling input and displaying its latest completed snapshot.

### How the work is divided

1. The window thread handles input, graph selection, the process table and rendering. A [live worker](src/core/live.blood) opens the optional database, warms the GPU query and establishes rate baselines. The initial timestamp starts the schedule. The baseline never counts toward `--count`.
2. At each deadline the window sends the current interval and sort order. While a request is pending the host waits up to 8 ms for input between checks for a reply. Windows scheduling can extend that wait. If Blood reports only one runnable task slot, a 1 ms channel wait lets the worker use that slot. Between requests the host can sleep until input or the next deadline.
3. In both CLI and dashboard modes, [sample_system](src/core/sampler.blood) reads CPU, cores and RAM, then forks process enumeration while the sampler reads network interfaces, disks and GPUs. `--top 0` skips the process task. The branches keep independent timestamps. Either can finish first. Each CPU percentage or transfer rate uses its own baseline and elapsed time.
4. After the join, the sampler updates the PID map, ranks processes using this frame's RAM reading, evaluates alerts and writes the requested rows to SQLite. The live window receives the full snapshot. Refresh and sort changes during a read affect the next request. Selection and cursor state stay on the window thread.

The window sends at most one request at a time. A delayed sample cannot queue a burst of catch-up work. Closing the window closes the channels and joins the worker. A native call already running can delay process exit. An in-progress transaction may finish after the final displayed frame. Use a finite `--count` to record an exact number of completed samples. Storage errors return exit code 1. [Replay](#replay-sqlite-history) remains read-only and loads pages synchronously without starting live tasks.

### Blood concurrency concepts

- **Structured concurrency.** The [manifest](package.blood) allows `.Scheduler`. `main` provides `std.tasks.PoolTasks` to functions that declare `needs { std.tasks.Tasks }`. Each `fork` belongs to a `scope`. A linear task handle is consumed once with `Task.join_ok(move task)`. The worker returns a typed `Result` so the caller can propagate a recording error after joining.
- **Ownership and backpressure.** Two `std.sync.Channel` values each hold one item. The window passes a small copyable request. The sampler transfers an owned frame with `move`. Only the sampler mutates previous readings and alert streaks. The process task receives a copy of its query configuration and returns owned rows. The UI and sampler share no lock around collection or drawing.
- **Native services.** `shareable extern service` permits a binding on a worker. SysMon is responsible for correct handle use. The live sampler owns the [PDH query and counters](https://learn.microsoft.com/en-us/windows/win32/api/pdh/nf-pdh-pdhclosequery) and the [SQLite connection and statements](https://www.sqlite.org/threadsafe.html) from creation to cleanup. Disk collection restores the [calling thread's error mode](https://learn.microsoft.com/en-us/windows/win32/api/errhandlingapi/nf-errhandlingapi-setthreaderrormode). Process and adapter buffers stay local to their calls. Only the window thread uses `ui.WindowHost`.
- **Cleanup.** Closing a channel wakes blocked peers. `defer` releases the GPU query, writer and channel handles. Test clocks exercise interval and ordering rules without waiting for real refresh periods. See [responsiveness checks](#responsiveness-checks) for real Windows measurements.

## Performance profiling

Start with `--profile` to inspect **SysMon's own cost**. It works in the terminal and in all three dashboard views. Profiling is off by default. The same executable can compare configurations without recompiling.

```powershell
.\build\SysMon.exe --gui --profile -i 250
.\build\SysMon.exe --hardware --profile --interval-ms 100 --count 60
.\build\SysMon.exe --explorer --profile --history .\build\session.db --count 30
.\build\SysMon.exe --gui --profile --replay .\build\session.db
```

The summary updates with each sample and draw. Click **Profile +** to compare the mean and maximum for each stage. The performance panel always describes the running monitor, even while the graph cursor is held. In replay it measures page and row reads and rendering. Replay starts no live collectors.

On normal exit, SysMon writes one line starting with `SysMon profile ` to stderr. Use a finite `--count` or close the dashboard to get the final summary. Interrupting the process can skip cleanup. Monitoring output on stdout and the SQLite schema stay unchanged. Alert messages can also appear on stderr. The profile contains timings, counts and SysMon's resource use, without process lists or device names. JSON history export with `--history-last` is separate.

```powershell
$log = .\build\SysMon.exe --profile --count 30 -i 100 2>&1
$line = $log | ForEach-Object { $_.ToString() } | Where-Object { $_.StartsWith('SysMon profile ') }
$report = $line.Substring('SysMon profile '.Length) | ConvertFrom-Json
$report | Select-Object mode, process_source, mean_cpu_percent, peak_sampled_working_set_bytes, missed_intervals
$report.collect
$report.processes
$report.overlap
```

| Field | Interpretation |
| --- | --- |
| `first_frame_ms`, `first_sample_ms` | Elapsed from entering Blood's `main` to the first completed window submission or the end of the first collection. Launch and loader time before `main` are excluded. |
| `cpu_percent`, `mean_cpu_percent` | SysMon CPU time divided by elapsed time and logical processor count. The mean averages valid interval percentages. Very short intervals can read zero due to CPU accounting granularity. |
| `working_set_bytes`, `private_bytes`, `peak_sampled_working_set_bytes` | Current resident and private memory and the largest observed working set. Peaks between samples can be missed. Profiling queries SysMon's own process even with `--top 0`. |
| `interval`, `late_by`, `missed_intervals` | Time between consecutive CPU readings, nonnegative delay past the requested interval and total full extra periods elapsed. For example, 350 ms between readings at a 100 ms target counts two missed intervals. The first interval includes any work after the baseline. |
| `collect`, `system`, `disks_and_gpu`, `processes` | Collection includes the join and ranking. System covers CPU through RAM. The existing `disks_and_gpu` field now includes network, disks and GPU. The `processes` timer covers enumeration and process reads independently. `process_source` identifies the last enumeration path. Concurrent stage durations can sum to more than `collect`. |
| `overlap`, `delivery` | Intersection of the process and device read intervals, and time from a prepared live frame (including any recording) to acceptance by the window. Overlap is zero for disjoint reads. Counts stay zero for skipped stages. |
| `model`, `present` | Live dashboard state update and scene update through submission, measured separately. The panel shows the previous completed draw. Presentation timing excludes idle waits, display scan-out and GPU completion. |
| `storage` | Recording work or replay page and snapshot reads. CLI recording includes snapshot construction. Dashboard recording times the write of an already prepared snapshot. |

Each stage timing has `count`, `last_ms`, `mean_ms` and `max_ms`. A count of zero means the stage has no observations. An unavailable CPU or memory reading is `null`. Profiling adds its own clock reads, self-query and UI work. For comparisons of the uninstrumented program, use the [external measurements](#performance-checks).

### Blood performance techniques

- **Streaming statistics.** `observe_time` updates the mean by adding the difference between the new reading and the previous mean divided by the count. Memory use stays constant. Reversed clocks are discarded and real zero durations are counted.
- **Borrowing and allocation budgets.** Drawing borrows chart points and reserves at most 64 vertices for a series. A test-only `@budget` permits one heap allocation and zero buffer copies for a complete 3,600-sample series. The live deque starts at 64 points and grows up to the same 3,600-point history limit.
- **Typed effects and cleanup.** `std.sys.Clock` supplies monotonic times. The profiler passes numeric samples to pure functions that can also run with a test clock. `defer` releases native buffers and handles on early returns, including fallback, and emits the final profile on normal closure. Monitor data stays independent of the UI.
- **Benchmarking.** The [Blood benchmarks](src/benchmarks.blood) isolate parsing two GPU counter names and reducing a full hardware timeline. `std.perf.Bencher.step()` controls each measured loop. Setup occurs before the loop and the return value keeps the computation observable.

```powershell
blood bench --samples 11 --warmup-ms 100 --min-ms 75
blood profile sysmon.main --alloc --limit 16 --runs 1 --warmup 0 --no-checksum -- --count 4 -i 100
```

Blood 0.0.26 on this Windows machine reported static findings only for `--alloc`. Its runtime allocation report requires a POSIX host. The chart budget, native Windows process measurements and `--profile` provide separate checks.

## Build and verify

Use PowerShell 7 beside [package.blood](package.blood). If a terminal predates the tools' installation on the development machine, reopen it or update PATH for this session.

```powershell
$env:Path = "$env:LOCALAPPDATA\Programs\Blood-0.0.26\bin;$env:ProgramFiles\LLVM\bin;$env:Path"
```

The following commands stop on the first failure. Each suite runs 184 tests. The 16,384 additional property cases cover overall CPU, logical CPU, GPU, RAM, disk, network, process CPU, history, alerts, chart coordinates, peak preservation, process ordering, interface identity, sampling intervals, concurrent deadlines and read overlap. The executable then prints three combined readings. Lint exits successfully with one advisory about the size of the native network row. The network section explains why.

```powershell
New-Item -ItemType Directory -Force -Path .\build | Out-Null
blood pkg fetch --frozen &&
    blood test &&
    blood test --engine native &&
    blood test --engine native --release &&
    blood test --engine vm --seeds 1024 -k 'percentage is bounded' &&
    blood test --engine vm --seeds 1024 -k 'network rates are nonnegative' &&
    blood test --engine vm --seeds 1024 -k 'history process retention' &&
    blood test --engine vm --seeds 1024 -k 'alert transitions require' &&
    blood test --engine vm --seeds 1024 -k 'dashboard chart coordinates' &&
    blood test --engine vm --seeds 1024 -k 'timeline reduction' &&
    blood test --engine vm --seeds 1024 -k 'explorer ordering' &&
    blood test --engine vm --seeds 1024 -k 'hardware identity' &&
    blood test --engine vm --seeds 1024 -k 'profile cadence' &&
    blood test --engine vm --seeds 1024 -k 'concurrent schedule' &&
    blood test --engine vm --seeds 1024 -k 'concurrent overlap' &&
    blood check &&
    blood lint &&
    blood build sysmon.main --target x86_64-pc-windows-msvc -o .\build\SysMon.exe &&
    .\build\SysMon.exe --count 3
```

The first fetch needs network access to the pinned Blood packages. Keep `package.lock` in the checkout. For a quick iteration, run `blood test` and `blood run -- --interval-ms 250 --count 6`. Use `blood test --list` to see the individual tests.

## Resource usage alerts

**Alerts are opt-in.** Run the preset to watch overall CPU, physical RAM and each drive at 90% usage, plus each enabled GPU at 95% utilization. An explicit threshold overrides its preset. Without `--alerts`, only the rules you name run.

```powershell
.\build\SysMon.exe --alerts
.\build\SysMon.exe --alerts --alert-memory 85 --alert-samples 5
.\build\SysMon.exe --alert-cpu 80 --alert-disk 90 --alert-gpu-temp 82
```

| Threshold option | Measurement | Accepted integer |
| --- | --- | --- |
| `--alert-cpu` | Overall CPU utilization | 1–100% |
| `--alert-core` | Each logical processor, even when the console shows only the busiest one | 1–100% |
| `--alert-memory` | Physical RAM in use | 1–100% |
| `--alert-disk` | Space used on each local drive | 1–100% |
| `--alert-gpu` | Each GPU's busiest engine | 1–100% |
| `--alert-gpu-temp` | Each available GPU temperature sensor | 1–200°C |
| `--alert-download`, `--alert-upload` | Each network interface and direction separately | Positive MiB/s |
| `--alert-process-cpu`, `--alert-process-memory` | Each identifiable process's CPU share or working set as a share of physical RAM | 1–100% |

The thresholds are configurable starting points. Set temperature limits according to the hardware you monitor. The preset skips disabled GPUs. A rule that explicitly needs a disabled collector is a usage error. Process rules require a positive `--top` and check every eligible process **before** sorting results are truncated for display or storage. An alert can therefore include a PID and executable name outside the saved top rows. SysMon skips processes without a creation time because Windows can reuse a PID.

### When an alert fires

The default is **three consecutive samples**. Set `--alert-samples 1` for an immediate response. The initial measuring frame does not count. At a refresh interval of 250 ms, three observations usually take about 750 ms from startup. A slow device can lengthen that interval. Decisions use full precision even when a displayed percentage rounds to the threshold.

For a CPU limit of 90% and two required samples, the sequence below triggers one warning and one recovery.

| CPU samples | What happens |
| --- | --- |
| 92%, 83% | The brief spike ends before the alert can fire. |
| 90%, 94% | The second reading at or above 90% produces `ALERT`. |
| 96%, 86% | The alert stays `ACTIVE`. One lower reading starts the recovery count. |
| 78% | The second consecutive reading below 90% produces `RECOVERED`. |

Missing data breaks a pending streak. An active target that loses its reading produces one `UNAVAILABLE` notice. A temporary collection failure preserves the active state until a fresh measurement arrives. An absent device or process in a successful enumeration is retired. A new identity starts with an empty streak. Alert state resets when SysMon exits.

### See changes and record them

The live console title shows the number of enabled rules. The display gives changes priority and rotates ongoing alerts through two rows on short terminals or four on taller ones. The overflow count shows how many other rows exist. For a complete event stream, pipe stdout. SysMon keeps the usual one sample per line on stdout and sends UTC-stamped changes to stderr. It suppresses repeated `ACTIVE` lines there. Alerts do not change the monitor's exit code.

For a quick check without generating CPU load, use a deliberately low RAM threshold. If RAM usage stays at or above 1%, expect one `ALERT` on the second interval.

```powershell
.\build\SysMon.exe --alert-memory 1 --alert-samples 2 -i 250 -n 4 | Out-Null
```

With `--history`, every reported alert is saved with its sample, including ongoing activity and changes that did not fit on screen. Read the stored transitions in PowerShell 7 with the following commands.

```powershell
$db = Join-Path $env:LOCALAPPDATA 'SysMon-alert-demo.db'
.\build\SysMon.exe --history $db --alert-memory 1 --alert-samples 2 --count 4
.\build\SysMon.exe --history $db --history-last 4 |
    ForEach-Object { $_ | ConvertFrom-Json } |
    ForEach-Object {
        $stamp = $_.recorded_utc
        foreach ($event in $_.alerts) {
            if ($event.status -ne 'Active') {
                $event | Select-Object @{Name='UTC'; Expression={$stamp}}, status, target, value, threshold
            }
        }
    }
```

The optional `alerts` array contains the metric and resource key, target label, status, measured value, threshold and required sample count. Status values are `Raised`, `Active`, `Recovered` and `Unavailable`. Old samples and quiet intervals omit the array. Replay prints what was recorded without evaluating rules again. Leave alert flags off when using `--history-last`. Notifications stay local to the console and optional history.

### Blood concepts in the alert engine

- **Borrowed samples.** `evaluate_alerts` reads the same `SystemSample` the console and recorder use. It borrows the monitor with `mut` to advance streaks. No second collection, background thread or Windows call is needed.
- **Typed keys and bounded state.** `@derive(Eq, Hash)` lets a `Map` distinguish independent rules and targets. The key uses a logical CPU index, drive letter, interface LUID, GPU LUID plus physical index, or PID plus creation time. `move` transfers the next map into the monitor. Only pending and active targets need state.
- **Options, enums and errors.** `Option<f64>` distinguishes a missing reading from zero. `AlertStatus` makes each outcome explicit. `fails { AlertUsage }` reports incompatible options before starting a collector or opening history.
- **Closures and serialization.** The label closure runs only when there is a row to show. This avoids building hundreds of process labels during quiet intervals. `@derive(std.Json)` stores the alert records. A default empty vector and `@std.Json(omit_empty)` preserve the version 1 history format.

## Historical metric recording

Phase 3D saves each completed monitoring interval to a local SQLite file. **Recording is off by default.** The existing 60-interval CPU average and peak work independently of the file.

### Record, inspect and resume

In PowerShell 7, record ten one-second intervals and keep up to 3,600 samples. Use a local path outside synced folders. The parent directory must exist.

```powershell
$db = Join-Path $env:LOCALAPPDATA 'SysMon.db'
.\build\SysMon.exe --history $db --history-limit 3600 --count 10
```

The live title includes `REC SQLite 3600`. The first measuring frame establishes baselines and adds no row. Piped live output keeps its usual format. Omit `--count` for continuous recording. Running the command again appends to the same database.

Read the last five committed samples while the monitor runs or after it stops. The read command returns one JSON object per line, oldest first within that selection. It exits without starting any collectors. A missing database produces an error.

```powershell
.\build\SysMon.exe --history $db --history-last 5 |
    ForEach-Object { $_ | ConvertFrom-Json } |
    Select-Object recorded_utc, cpu_percent, @{Name='RAM_percent'; Expression={$_.memory.percent}}, process_count
```

Use `--history-limit` to set the **total row limit across sessions**. The default is 3,600 rows per database, roughly an hour at one second per interval or six minutes at 100 ms. Each new write enforces the current run's limit, including when it is lower than a previous run's. Retention follows insertion order even if the computer's clock changes. Disk use depends on the size of each sample. SQLite can reuse freed pages and the file may stay at its previous size. A single JSON sample is limited to 16 MiB.

**Local data.** The file contains unencrypted names of processes, adapters, interfaces and disk labels. Use `--top 0` to skip process data. Keep the database and its sidecars private. This repository ignores common SQLite filenames and journals. SysMon never uploads the history.

### What a sample contains

| Field | Meaning |
| --- | --- |
| `recorded_utc`, `interval_ms`, `elapsed_ns` | UTC at the end of collection, requested refresh interval and measured time between CPU samples. |
| `cpu_percent`, `cores` | Overall utilization and logical processor percentages in Windows order. |
| `memory`, `disks` | RAM, SysMon virtual address space and per-volume capacity measurements. Sizes are bytes. |
| `network` | Interface LUID, name, cumulative byte counts and rates in bytes per second. |
| `gpus` | Adapter identity, memory limits and usage in bytes, busiest engine percentage and available temperature in °C. |
| `process_count`, `process_sort`, `processes` | Count before truncation, sorting criterion and at most `--top` ranked process records. A small terminal does not reduce this limit. |
| `alerts` | Optional list of [alert states and transitions](#resource-usage-alerts) for this interval. |
| `issues` | Collector errors or other reasons a sample could not be measured. A failed volume also has its own `error` field. |

The `*_at_ns` fields record the end of the corresponding collection step on a monotonic clock. Disks and process times carry individual measurement timestamps. Use these values for differences within a run and UTC for calendar time. Unavailable measurements are JSON `null`. A disabled collector has null data and no failure entry. An empty list means the collector ran and found no entries. Measured zeros remain numeric. Preserve 64-bit integers when importing raw counters.

The `samples` table exposes frequently queried values directly. The remaining data is in `sample_json`. For example, a SQLite reader can calculate the average CPU utilization of the last 60 intervals with this query.

```sql
SELECT AVG(cpu_percent) AS average_cpu, COUNT(cpu_percent) AS measured_intervals
FROM (SELECT cpu_percent FROM samples ORDER BY id DESC LIMIT 60);
```

### Storage and Blood concepts

- **Ownership.** The console borrows the completed `SystemSample`. Then `history_sample` takes it by `move` and transfers the vectors into a record. `Vec.truncate` keeps only the requested process ranks. Recording needs no second round of Windows queries.
- **Typed serialization.** `@derive(std.Json)` generates the encoder and decoder for the record and nested measurements. `Option` represents missing values. The SQL summary columns use `NULL` for missing CPU and RAM percentages. Replay validates each stored record and emits one at a time.
- **Native storage.** Blood 0.0.26 lists `bsqlite` and `sql.sqlite`. The [first-party database engine](https://github.com/anomalyco/blood/blob/v0.0.26/pkg/bsqlite/README.md#file-access-and-limits) documents an exclusive Windows writer lock until close. For live reads, SysMon binds [the Windows system SQLite library](https://learn.microsoft.com/en-us/dotnet/standard/data/sqlite/custom-versions) directly through `WindowsSqlite` and the SDK's `winsqlite3.lib`. The executable needs no downloaded database package. The [WAL journal](https://sqlite.org/wal.html) allows readers on the same computer while recording. Keep the `-wal` and `-shm` files with the database while open. Close all connections before moving the file.
- **Effects and lifetimes.** The pure conversion function needs no storage capability. The writer declares `needs { WindowsSqlite }`. [Bound parameters](https://sqlite.org/c3ref/bind_blob.html) keep data separate from SQL. SQLite copies borrowed strings on bind. The read path uses `std.Unsafe` to copy the [current column's bytes](https://sqlite.org/c3ref/column_blob.html) before advancing. A `linear` writer must be consumed exactly once. `defer` closes its prepared statements and database on normal or error returns. `errdefer` rolls back a failed transaction.
- **Consistency.** Each insert and removal of old rows share one transaction. SysMon only initializes an empty, unclaimed database and checks application ID `0x5359534D` and schema version 1 on reopen. Use a dedicated file and one writer. The retention calculation relies on consecutive IDs maintained by SysMon. Inspect the table read-only. A database failure ends the requested recording with exit code 1 and a diagnostic. Committed rows survive. The busy timeout is 250 ms. A slow disk can delay a refresh.

## GPU monitoring

Phase 3C adds one row per hardware graphics processor to each refresh. Read the row from left to right as adapter index and name, busiest engine utilization, temperature, **D** for dedicated memory and **S** for shared memory. Both memory pairs show **used / capacity** in GiB. A shared limit describes system RAM the GPU can use. Adding the shared limits across adapters would count the same memory more than once.

```text
GPU 0 Example Graphics  47.5%  52.3°C  D 2.25/8.00 S 0.18/12.00 GiB
GPU 1 Integrated GPU  0.0%  N/A  D 0.00/0.13 S 1.02/12.00 GiB
```

The second GPU has a valid idle measurement and no temperature reading. An unsupported field stays `N/A` even when the rest of the row works. To see full adapter names, the Windows locally unique identifier (LUID) and physical index, pipe the output. The display index follows enumeration order and may differ from Task Manager. Use the LUID and physical index to compare counters during the same boot.

```powershell
.\build\SysMon.exe --gpu on --interval-ms 1000 --count 5 |
    ForEach-Object { $_ -split '  \|  ' | Where-Object { $_ -like 'GPU *' } }
```

### Reading Windows graphics data

1. **Identify hardware.** [D3DKMTEnumAdapters](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3dkmthk/nf-d3dkmthk-d3dkmtenumadapters) returns adapter handles. [D3DKMTQueryAdapterInfo](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3dkmthk/nf-d3dkmthk-d3dkmtqueryadapterinfo) supplies driver flags, the name, memory segment sizes, physical count and optional sensor data. SysMon includes hardware renderers and skips software and compute-only devices. Matching both halves of the LUID and the physical index prevents unrelated counter instances from appearing as additional GPUs. The SDK enumeration structure has 16 slots. SysMon accepts 1–32 physical members per adapter. For linked GPUs it leaves per-member capacities unknown because the segment sizes apply to the entire adapter.
2. **Collect counters together.** One Performance Data Helper (PDH) query uses [English counter paths](https://learn.microsoft.com/en-us/windows/win32/api/pdh/nf-pdh-pdhaddenglishcounterw) and [wildcard arrays](https://learn.microsoft.com/en-us/windows/win32/api/pdh/nf-pdh-pdhgetrawcounterarrayw) for `\GPU Engine(*)\Utilization Percentage` and the `Dedicated Usage` and `Shared Usage` counters under `\GPU Adapter Memory(*)`. Memory usage is an instantaneous byte count. Dedicated capacity combines dedicated video and dedicated system memory. Availability depends on the graphics driver and access to performance counters.
3. **Calculate load.** For each matching process and engine instance, compute `100 × Δrunning / Δtimestamp` with the two raw 100 ns counters. The requested sleep interval never enters the calculation. Sum process contributions to the same hardware engine, cap at 100% and display the busiest engine per GPU, following [Microsoft's Task Manager explanation](https://devblogs.microsoft.com/directx/gpus-in-the-task-manager/). For example, two processes using 20% and 30% of one engine and a separate copy engine at 40% yield a GPU load of 50%. Parallel engines can run at the same time.
4. **Handle gaps.** New instances need two readings. Stale timestamps, decreasing counters and invalid PDH entries contribute no percentage. A GPU with no valid pair shows `N/A`. Only the previous snapshot is retained, so a missed collection breaks the interval. Activity by short-lived processes can be missed. A PDH failure leaves adapter details and valid sensors visible. Subsequent intervals retry.
5. **Check each sensor.** [D3DKMT_ADAPTER_PERFDATA](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3dkmthk/ns-d3dkmthk-_d3dkmt_adapter_perfdata) reports tenths of a degree Celsius when supported. SysMon treats zero and readings above 200°C as unavailable. It uses no vendor SDK or background utility. Use `--gpu off` to skip all GPU polling, including on laptops where querying a discrete adapter can affect power use.

On a short terminal, SysMon can fit zero-traffic network interfaces on one line to leave room for a process. If the system rows and one process still cannot fit, it prints scrolling frames. Piped output keeps all network counts and full GPU labels.

### Blood concepts in the GPU collector

- **Services and layout.** `extern service` declares the Windows functions. The `needs` clauses show which calls require those services and `std.Unsafe`. The manifest links `gdi32` and `pdh`. `@repr(C)` matches the SDK layout, including padding in the 48-byte x64 counter item. `adapter_field<T: std.Copy>` allocates a zeroed buffer sized for the requested record and copies the value out before freeing it.
- **Borrowing and lifetime.** `mut query` lends the collector exclusive access to a reusable query and its bounded buffer. PDH owns the layout inside that buffer. SysMon copies the UTF-16 names before the next read. `std.text.split_views` borrows slices while parsing each name. `defer` frees temporary allocations and [closes the query](https://learn.microsoft.com/en-us/windows/win32/api/pdh/nf-pdh-pdhclosequery) on scope exit. Each successful enumeration also pairs every returned handle with [D3DKMTCloseAdapter](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3dkmthk/nf-d3dkmthk-d3dkmtcloseadapter).
- **State and failures.** `move` transfers the current instance names into a `Map<str, GpuTime>` for the next interval. The calculation functions need no Windows service. `Result` carries an enumeration error, `GpuReport` distinguishes disabled, failed and ready, and `Option` keeps a missing temperature or byte count separate from a measured zero.
- **Testing.** A `std.Tape` property varies cumulative counter offsets, elapsed time and busy time to check the formula and the 0–100% bounds. Synthetic frames cover reordering, linked GPUs, new processes, counter resets, partial errors and short terminals without requiring a specific graphics card.

## Per-core CPU monitoring

The grid shows **logical processors**, the execution slots Windows schedules. On a processor with simultaneous multithreading, a physical core can have multiple entries. The numbers are zero-based Windows array positions. For example, `3=75.0%` means logical processor 3 was busy for three quarters of its measured interval. `Top LP` identifies the busiest valid entry in the compact display. The overall meter, average and peak still use the separate `GetSystemTimes` history.

### Where the readings come from

SysMon asks [NtQuerySystemInformation](https://learn.microsoft.com/en-us/windows/win32/api/winternl/nf-winternl-ntquerysysteminformation#systemprocessorperformanceinformation) for `SystemProcessorPerformanceInformation` once per sample. One call fills an array of idle, kernel and user times for all returned logical processors. The monitor reads these counters just after the system CPU counters. Each percentage uses the differences in its own cumulative times, so the calculation works even if a refresh runs late.

```text
total ticks = change in kernel time + change in user time
busy ticks  = total ticks - change in idle time
CPU %       = 100 × busy ticks / total ticks
```

Each logical processor can reach 100%. For example, if the kernel and user counters increase by 70 and 30 ticks and the idle counter increases by 75 ticks, the processor is 25% busy. A full interval with only idle time produces 0.0%. A missing sample, unchanged total ticks, backwards counts or invalid arithmetic produce `N/A`. A 1,000 ms interval gives more consistent results than very short intervals on this machine.

The first read establishes a baseline. An invalid record only affects its own slot. A failed query clears every baseline, and a changed processor count starts fresh for all positions. The current array must match the active count from [GetActiveProcessorCount](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-getactiveprocessorcount) across all groups. If the API returns a partial array or an unexpected layout, the logical CPU section reports the error and the other metrics keep updating. Multiple processor groups have not been tested on physical hardware.

### Blood and Windows interoperability

- **Typed effects.** The collector declares `needs { WindowsCores }`. Microsoft identifies this Windows API as internal and recommends resolving it at run time. SysMon looks up only the fixed `NtQuerySystemInformation` export in the already-loaded `ntdll.dll` with [GetModuleHandleW](https://learn.microsoft.com/en-us/windows/win32/api/libloaderapi/nf-libloaderapi-getmodulehandlew) and [GetProcAddress](https://learn.microsoft.com/en-us/windows/win32/api/libloaderapi/nf-libloaderapi-getprocaddress). Blood 0.0.26 requires `@indirect` in the manifest and an outer `provide { std.Unsafe }` for that service. A failed lookup returns an error before any indirect call. The borrowed module handle requires no release.
- **Ownership and borrowing.** The collector owns a reusable vector of 48-byte `@repr(C)` records verified against the x64 SDK. The `@ptr mut` parameter lends the buffer to Windows for one call. The sampler reads the previous and current vectors, then moves the current one into the baseline. This keeps one previous reading per logical processor without starting a worker thread for each one.
- **Errors and tests.** `Result` represents success or failure of the whole query. Each slot uses `Option` so an unavailable percentage stays distinct from a valid zero. The calculation reuses the same pure `cpu_percent` function as the overall meter. Generated tests check independent intervals on 1 to 128 logical processors, including very large initial counter values.

## How process monitoring works

SysMon first requests [SystemBasicProcessInformation](https://learn.microsoft.com/en-us/windows/win32/api/winternl/nf-winternl-ntquerysysteminformation#systembasicprocessinformation) with `NtQuerySystemInformation`. This smaller list supplies names and PIDs without collecting extra timing data. Microsoft documents it for Windows 11 build 26100.4770 and later. SysMon checks for support at runtime, makes up to four attempts if the buffer is too small and limits the buffer to 16 MiB. An unsupported class, query failure or malformed result triggers a complete Tool Help snapshot.

For this fallback, [CreateToolhelp32Snapshot](https://learn.microsoft.com/en-us/windows/win32/api/tlhelp32/nf-tlhelp32-createtoolhelp32snapshot) captures the process list. [Process32FirstW](https://learn.microsoft.com/en-us/windows/win32/api/tlhelp32/nf-tlhelp32-process32firstw) and [Process32NextW](https://learn.microsoft.com/en-us/windows/win32/api/tlhelp32/nf-tlhelp32-process32nextw) read the PID and executable name.

Both paths use the same per-process measurements. SysMon skips PID 0 because it represents idle time. It opens each other process with [limited query access](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-openprocess). Protected processes may deny access. SysMon keeps their names and PIDs in the list, shows `N/A` for missing measurements and makes no attempt to elevate privileges.

| Column | Meaning |
| --- | --- |
| PID and Name | Windows process ID and executable name. The live view shortens long names at Unicode character boundaries. Plain output retains the full escaped name. |
| CPU | Share of total logical processor capacity over this process's most recent interval. A process fully occupying one of eight logical processors uses about 12.5%. |
| RAM | Working set as a percentage of total physical RAM. If system memory data is missing, the working set and private bytes remain available. |
| WS MiB | Current working set, including shared resident pages. Summing working sets may count the same pages multiple times. |
| Private MiB | Private committed memory. Some committed pages can be outside the resident working set. Both memory columns come from [GetProcessMemoryInfo](https://learn.microsoft.com/en-us/windows/win32/api/psapi/nf-psapi-getprocessmemoryinfo) using [extended counters](https://learn.microsoft.com/en-us/windows/win32/api/psapi/ns-psapi-process_memory_counters_ex). |
| Status | `Active` or `Exited` from [GetExitCodeProcess](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getexitcodeprocess), `Denied` for access denial, or `Unknown` if status could not be read. A process can exit between enumeration and inspection. |

`Active` means Windows returned `STILL_ACTIVE`. It says nothing about application responsiveness, suspension or whether a thread is executing right now. Windows also documents an ambiguity if an application exits with code 259.

### CPU measurement and sorting

[GetProcessTimes](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getprocesstimes) supplies creation time and cumulative kernel and user times in 100 ns ticks. Each successful call gets a separate monotonic timestamp. SysMon matches the PID and creation time before subtracting counts. This prevents a replacement process from inheriting the last process's CPU usage when Windows recycles its PID.

```text
busy_ns     = (delta_kernel_ticks + delta_user_ticks) × 100
capacity_ns = elapsed_ns × active_logical_processors
CPU %       = 100 × busy_ns / capacity_ns
```

The denominator uses [GetActiveProcessorCount](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-getactiveprocessorcount) across all processor groups. On systems with multiple groups, the existing system CPU meter has a narrower scope. A new process, unavailable processor count, missing read, backwards counter, overflowing sum or nonpositive interval yields `N/A`. Short-interval accounting spikes are capped at 100%. A failed snapshot clears the baseline and leaves all four other collectors running.

`--sort cpu` ranks the unrounded CPU percentages, breaking ties by working set. `--sort memory` ranks resident bytes. Both put unavailable measurements after valid zeros and use ascending PID to settle remaining ties. The initial CPU view uses the working-set tie breaker until the second reading. The monitor tracks all readable processes even when only a few rows fit. The `N of M` heading gives the displayed count and the full snapshot count after excluding PID 0.

### Blood concepts in the process collector

- **Native records and effects.** Blood passes `mut` records with `@repr(C)` to Win32. The x64 SDK and tests agree on 568 bytes for [PROCESSENTRY32W](https://learn.microsoft.com/en-us/windows/win32/api/tlhelp32/ns-tlhelp32-processentry32w) and 80 bytes for the extended memory counters. `WindowsProcesses` and `std.sys.Clock` appear in the collector's `needs` clause.
- **Buffer safety.** The basic list uses 48-byte `@repr(C)` headers. The `@indirect` call uses the address of the fixed export in the loaded `ntdll.dll`. The decoder requires `std.Unsafe` for `std.ffi.Ptr`. It checks the available header bytes before each read, validates the PID and next offset, and checks alignment and bounds before copying a UTF-16 name. Owned strings survive the buffer release. No new package or C shim is required.
- **Ownership and cleanup.** Each successful open schedules [CloseHandle](https://learn.microsoft.com/en-us/windows/win32/api/handleapi/nf-handleapi-closehandle) with `defer`. The process handle closes before the next row, and `defer` also releases each temporary buffer or snapshot handle when its scope ends. `record_processes` consumes the vector with `move`, borrows the previous counters through `get_view`, and replaces the map with just this sample's valid timings. The renderer borrows the sorted rows.
- **Missing data and tests.** `Option` keeps a missing CPU percentage distinct from 0%. `ProcessReport` distinguishes disabled collection, a failed snapshot and a complete list with potentially partial rows. Sorting and percentage calculations are independent of Windows. Generated tests verify CPU bounds and the effect of doubling logical processor capacity.
- **Scheduling.** Process enumeration can overlap the network, disk and GPU reads. The process timestamp marks the end of enumeration before ranking. It can precede the GPU timestamp. Separate per-process timestamps account for differences in enumeration order and duration. Short-lived processes can fall entirely between snapshots. The `--top` setting limits the terminal, overview and recording. A positive value leaves all sampled rows available to the live explorer. Use `--top 0` to avoid enumeration.

## How network monitoring works

[GetIfTable2](https://learn.microsoft.com/en-us/windows/win32/api/netioapi/nf-netioapi-getiftable2) returns a [table](https://learn.microsoft.com/en-us/windows/win32/api/netioapi/ns-netioapi-mib_if_table2) of physical and logical interfaces. SysMon shows adapters that Windows reports as up, including hidden and virtual adapters. It excludes software loopback, packet filters and endpoint devices. On the test system, displaying packet filters would have repeated the same Ethernet traffic several times.

For each [interface row](https://learn.microsoft.com/en-us/windows/win32/api/netioapi/ns-netioapi-mib_if_row2), SysMon reads the UTF-16 alias, the local interface identifier (`InterfaceLuid`) and the 64-bit `InOctets` and `OutOctets` counters. If the alias is empty or malformed, the interface index supplies a fallback name. Terminal control characters are escaped. The live display shortens long names at character boundaries.

- **Received, sent and total** are the interface's cumulative Windows byte counters and their sum. They can include traffic from before SysMon started. In a pipe or file these fields use exact bytes. The live display uses binary units such as KiB (1,024 bytes) and MiB (1,048,576 bytes).
- **Download and upload** are average bytes per second over the last measured interval. Matching by LUID keeps rates associated with the same adapter when Windows changes row order or an alias changes.
- **Sum across interfaces** appears when multiple adapters are active. A packet can pass through a virtual adapter and a physical one. This sum counts both observations, so it cannot measure unique Internet usage. A sum that exceeds `u64` displays `N/A` and leaves the underlying counts visible.

```text
seconds  = (current_time_ns - previous_time_ns) / 1,000,000,000
download = (current_received - previous_received) / seconds
upload   = (current_sent - previous_sent) / seconds
```

For example, 524,288 new bytes over 250 ms give 2.00 MiB/s. Subtracting the 64-bit counters before converting to `f64` preserves small differences even above 2⁵³. If a refresh runs late, the denominator grows with the actual elapsed time.

A new or returning adapter starts with totals and `N/A` rates. The same applies if time fails to advance or either counter decreases. The next good pair restores rates. Unchanged counters over a positive interval produce `0.00 B/s`. A failed table read reports its Windows status and clears the previous counters. An empty table reports no active interfaces. CPU, memory, disk and process monitoring continue in both cases.

### Blood concepts in the network collector

- **Native interoperability and typed effects.** The manifest links `iphlpapi` and permits two additional symbols. `read_network` declares `needs { WindowsNetwork, std.Unsafe }` because Windows supplies a pointer to a variable-length allocation. On x64 the table begins with a four-byte count and four bytes of padding. The collector reads only that many typed rows. The SDK and Blood layout tests agree on an eight-byte alignment and a 1,352-byte stride. `Ptr.read_at` requires a `Copy` type, so the record retains `@derive(Copy)` despite the size advisory. This keeps the SDK fields together and avoids hand-coded offsets for individual counters.
- **Ownership and cleanup.** Once the table is acquired, `defer` schedules [FreeMibTable](https://learn.microsoft.com/en-us/windows/win32/api/netioapi/nf-netioapi-freemibtable) on scope exit. Only owned names and numeric values leave the collector. `record_network` consumes the adapter vector with `move` and borrows the previous map through `get_view`. Replacing the map each sample discards missing adapters and bounds memory to the current set.
- **Errors and timing.** `Result` carries the table or an error code. `Option<TransferRates>` separates a missing interval from an actual zero rate. The arithmetic runs without Windows, clock or output effects. The sampler gives the network table its own clock reading before collecting disks. A single loop keeps this phase free of worker threads.

## How disk monitoring works

Disk utilization measures **occupied storage capacity**. A value of 50% means half of the caller's capacity is used. This metric is independent of read/write throughput and disk active time.

1. [GetLogicalDrives](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getlogicaldrives) supplies a drive-letter mask on each refresh. [GetDriveTypeW](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getdrivetypew) selects fixed, removable and RAM drives. Network shares, optical media and volumes mounted only in directories are outside this view. Each letter is shown separately, with no aggregate that could double-count aliases.
2. [GetDiskFreeSpaceExW](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getdiskfreespaceexw) returns three unsigned 64-bit byte counts. SysMon pairs the capacity visible to the caller with the bytes available to that caller. When quotas apply, the volume-wide free count may exceed the caller's entire capacity.
3. [GetVolumeInformationW](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getvolumeinformationw) reads the volume label. If a label is missing or unreadable, the capacity stays visible. The live display shortens long names at Unicode character boundaries and may omit the meter to make room for large figures. Plain output preserves the full label with control characters escaped.

```text
used    = caller capacity − caller available
usage % = 100 × (used / caller capacity)
```

SysMon checks for zero capacity or inconsistent byte counts before doing arithmetic. A failed drive shows its Windows error code. Subsequent drives, CPU, RAM and network adapters continue reporting. During disk queries, [SetThreadErrorMode](https://learn.microsoft.com/en-us/windows/win32/api/errhandlingapi/nf-errhandlingapi-setthreaderrormode) suppresses critical-error dialogs for empty media slots on the sampling thread. SysMon saves and restores the thread's existing mode.

## How memory monitoring works

[GlobalMemoryStatusEx](https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/nf-sysinfoapi-globalmemorystatusex) fills one [MEMORYSTATUSEX](https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/ns-sysinfoapi-memorystatusex) per reading. Available RAM includes standby pages that Windows can reuse immediately.

| Display | Windows value or calculation |
| --- | --- |
| Physical total and available | `ullTotalPhys` and `ullAvailPhys`, in bytes |
| Used RAM | Total minus available, calculated as a 64-bit integer |
| RAM utilization | `100 × (used / total)` from unrounded byte counts. Windows' `dwMemoryLoad` is an approximate whole percentage. |
| SysMon virtual | `ullAvailVirtual` and `ullTotalVirtual` describe the calling process's user-mode address space. The large capacity is an address range, separate from physical RAM and the system commit limit. |

One GiB is 1,073,741,824 bytes. SysMon rejects a zero capacity or an available count above its corresponding total before subtraction or division. A failed Windows call captures `GetLastError` immediately. A successful next read restores memory output without a baseline.

## How CPU utilization works

Windows [GetSystemTimes](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getsystemtimes) supplies cumulative idle, kernel and user times in 100 ns ticks. Kernel time includes idle time. Subtract the earlier reading from the later one for each counter, then calculate

```text
total = delta_kernel + delta_user
busy  = total - delta_idle
CPU % = 100 × (busy / total)
```

For example, a kernel delta of 80 ticks, a user delta of 20 and an idle delta of 75 give 25% busy. The tick units cancel. The calculation uses actual counter deltas, so a late refresh does not require a guessed elapsed time or a division by the number of cores.

- **Scope.** On machines with up to 64 logical processors, Windows sums their times. Above 64, the API covers the calling thread's primary processor group. SysMon checks [the active group count](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-getactiveprocessorgroupcount) at startup and warns on stderr if multiple groups are active.
- **Missing readings.** When the API returns zero, the collector immediately obtains [the Windows error code](https://learn.microsoft.com/en-us/windows/win32/api/errhandlingapi/nf-errhandlingapi-getlasterror). The next successful read establishes a fresh baseline. The sampler rejects backwards counters, inconsistent idle time, a zero total or an overflowing sum. Invalid intervals consume a history slot and are excluded from the mean and peak.
- **Timing.** The loop timestamps CPU, logical processors, RAM, the network table, each drive, the GPU snapshot, the process snapshot and each successful process time read separately with Blood's monotonic clock. CPU utilization and network rates cover their own preceding intervals. Memory and disk readings describe their respective calls. The loop sleeps for the requested interval minus the time spent since the CPU read. If output takes longer than the requested interval, the loop takes one fresh reading and resumes from that time. The in-memory history is a count-based window. The average is the arithmetic mean of valid percentages, with equal weight per sample.

## Source and Blood concepts

All files share `namespace sysmon`. Sibling `*_tests.blood` files are omitted from normal builds.

| Source | Role | Tests |
| --- | --- | --- |
| [src/core/live.blood](src/core/live.blood) | Initialize shared sampling logic and coordinate live requests, recording and replies. | [Ordering, retention and failures](src/core/live_tests.blood) |
| [src/main.blood](src/main.blood) | Parse arguments with `@derive(cli.Command)`, validate bounds, wire the Windows services and run the loop. | [CLI and simulated time](src/main_tests.blood) |
| [src/ui/dashboard.blood](src/ui/dashboard.blood) | Open the window, handle messages, schedule samples and present each scene. | [Window controls](src/ui/dashboard_tests.blood) and [concurrent scheduling](src/ui/live_tests.blood) |
| [src/ui/dashboard_model.blood](src/ui/dashboard_model.blood) | Select device values, sum rates and bound the session history. | [Missing data, aggregation and eviction](src/ui/dashboard_tests.blood) |
| [src/ui/components.blood](src/ui/components.blood) and [panels](src/ui/panels.blood) | Draw cards, controls, alerts and a responsive process table. | [Headless view builds](src/ui/dashboard_tests.blood) |
| [src/ui/timeline.blood](src/ui/timeline.blood) | Select timestamp ranges, nearest points and held cursors. | [Ranges, navigation and clock resets](src/ui/timeline_tests.blood) |
| [src/core/profile.blood](src/core/profile.blood) | Maintain running statistics, sample timing and the JSON report. | [Clock, cadence, CPU, memory and output tests](src/core/profile_tests.blood) |
| [src/ui/profile.blood](src/ui/profile.blood) | Display live and replay timings in the dashboard. | [Layout, selection and allocation budget](src/ui/profile_tests.blood) |
| [src/benchmarks.blood](src/benchmarks.blood) | Benchmark GPU instance parsing and chart reduction. | [Benchmark commands](#blood-performance-techniques) |
| [src/ui/series.blood](src/ui/series.blood) | Compute exact statistics and reduce the number of plotted points. | [Extrema, scale bounds and missing values](src/ui/timeline_tests.blood) |
| [src/core/hardware.blood](src/core/hardware.blood) | Match devices to recorded sensors and alert keys. | [Reordering, missing sensors, units and identity properties](src/core/hardware_tests.blood) |
| [src/ui/hardware_model.blood](src/ui/hardware_model.blood) | Track device presence, selection, paging and graph scales. | [Eviction, inspection, replay pages and axis bounds](src/ui/hardware_tests.blood) |
| [src/ui/hardware.blood](src/ui/hardware.blood), [hardware_graphs.blood](src/ui/hardware_graphs.blood) and [hardware_labels.blood](src/ui/hardware_labels.blood) | Render the logical CPU grid, device selectors, preview charts, stats and focused graph. | [Wide and compact layouts and CLI validation](src/ui/hardware_tests.blood) |
| [src/ui/replay.blood](src/ui/replay.blood) | Load a read-only page and retrieve the snapshot at the cursor. | [Concurrent recording, paging, invalid data and CLI options](src/ui/replay_tests.blood) |
| [src/ui/charts.blood](src/ui/charts.blood) | Plot the selected resource and the interface rates with Blood canvas drawing commands. | [Geometry, gaps and canvas limits](src/ui/dashboard_tests.blood) |
| [src/platform/windows/cpu_windows.blood](src/platform/windows/cpu_windows.blood) | Declare the Windows ABI and convert each [FILETIME](https://learn.microsoft.com/en-us/windows/win32/api/minwinbase/ns-minwinbase-filetime) to a 64-bit tick count. | [Windows calls and word boundaries](src/platform/windows/cpu_windows_tests.blood) |
| [src/platform/windows/memory_windows.blood](src/platform/windows/memory_windows.blood) | Define the SDK structure and call `GlobalMemoryStatusEx`. | [Structure size, alignment and a live read](src/platform/windows/memory_windows_tests.blood) |
| [src/core/memory.blood](src/core/memory.blood) | Check capacities and calculate physical usage in bytes and percent. | [Boundary values and generated properties](src/core/memory_tests.blood) |
| [src/core/cpu.blood](src/core/cpu.blood) | Validate counters and calculate the percentage without OS calls or output. | [Examples and generated properties](src/core/cpu_tests.blood) |
| [src/platform/windows/disk_windows.blood](src/platform/windows/disk_windows.blood) | Discover local drive letters and query space and labels using UTF-16 paths. | [Drive types, errors and a live read](src/platform/windows/disk_windows_tests.blood) |
| [src/core/disk.blood](src/core/disk.blood) | Validate caller and volume counts and calculate capacity usage. | [Quotas, edge cases and generated properties](src/core/disk_tests.blood) |
| [src/ui/disk.blood](src/ui/disk.blood) | Format volume names, utilization, space and per-drive errors. | [Unicode labels, mixed results and changing drive counts](src/ui/disk_tests.blood) |
| [src/platform/windows/network_windows.blood](src/platform/windows/network_windows.blood) | Read and release the Windows interface table. | [Native layout, filtering, aliases and a live read](src/platform/windows/network_windows_tests.blood) |
| [src/core/network.blood](src/core/network.blood) | Match counters, calculate rates and sum interface traffic. | [Elapsed time, resets, reconnects and generated properties](src/core/network_tests.blood) |
| [src/ui/network.blood](src/ui/network.blood) | Format names, speeds, totals and errors. | [Units, overflow and changing interface counts](src/ui/network_tests.blood) |
| [src/platform/windows/process_list.blood](src/platform/windows/process_list.blood) | Request and validate the basic process list or choose Tool Help. | [Record bounds and fallback](src/platform/windows/process_list_tests.blood) |
| [src/platform/windows/processes_windows.blood](src/platform/windows/processes_windows.blood) | Enumerate processes, read times, memory and status, and release handles. | [Windows layouts and live process checks](src/platform/windows/processes_windows_tests.blood) |
| [src/core/processes.blood](src/core/processes.blood) | Match PIDs and creation times, compute CPU and RAM shares and sort readings. | [PID reuse, sorting, invalid data and CPU properties](src/core/processes_tests.blood) |
| [src/core/explorer.blood](src/core/explorer.blood) | Match queries, compare typed keys and identify process instances. | [Unicode, missing values and generated order checks](src/core/explorer_tests.blood) |
| [src/ui/explorer_model.blood](src/ui/explorer_model.blood) | Apply field edits, page through matches and follow one process. | [Selection, PID reuse, paging and replay](src/ui/explorer_tests.blood) |
| [src/ui/explorer.blood](src/ui/explorer.blood) and [src/ui/process_details.blood](src/ui/process_details.blood) | Draw filters, sortable rows, selected process details and CPU history. | [Layouts, time conversion and bounded history](src/ui/explorer_tests.blood) |
| [src/ui/processes.blood](src/ui/processes.blood) | Render aligned live rows and labeled plain output. | [Unicode names, resizing and failures](src/ui/processes_tests.blood) |
| [src/platform/windows/cores_windows.blood](src/platform/windows/cores_windows.blood) | Resolve the Windows API and validate one record per logical processor. | [SDK layout and live array](src/platform/windows/cores_windows_tests.blood) |
| [src/core/cores.blood](src/core/cores.blood) | Pair successive samples, handle changes in processor count and calculate percentages. | [Missing slots, count changes, recovery and generated properties](src/core/cores_tests.blood) |
| [src/ui/cores.blood](src/ui/cores.blood) | Format the grid, compact summary and plain output. | [Grid width, short terminals and failures](src/ui/cores_tests.blood) |
| [src/platform/windows/gpu_windows.blood](src/platform/windows/gpu_windows.blood) | Read adapter identity, memory capacities and optional temperature. | [SDK sizes, filtering and sensors](src/platform/windows/gpu_windows_tests.blood) |
| [src/platform/windows/gpu_counters.blood](src/platform/windows/gpu_counters.blood) | Query Windows GPU engine and memory counters and parse instance names. | [Queries, IDs and malformed names](src/platform/windows/gpu_counters_tests.blood) |
| [src/core/gpu.blood](src/core/gpu.blood) | Match engine snapshots, group by processor and engine, and pair memory readings. | [Load properties, concurrency and errors](src/core/gpu_tests.blood) |
| [src/ui/gpu.blood](src/ui/gpu.blood) | Render live and piped GPU readings. | [Labels, missing values and compact frames](src/ui/gpu_tests.blood) |
| [src/alert_options.blood](src/alert_options.blood) | Apply the preset, override thresholds and validate collector dependencies. | [CLI validation and SQLite replay](src/alert_options_tests.blood) |
| [src/core/alerts.blood](src/core/alerts.blood) | Evaluate each rule against its resource and maintain consecutive sample counts. | [Thresholds, recovery, identity and generated sequences](src/core/alerts_tests.blood) |
| [src/ui/alerts.blood](src/ui/alerts.blood) | Display active conditions and report changes to stderr in plain mode. | [Console width, rotation, stale rows and notification counts](src/ui/alerts_tests.blood) |
| [src/core/history.blood](src/core/history.blood) | Convert one frame to a timestamped, serializable record and limit saved process ranks. | [Round trips, partial samples and generation](src/core/history_tests.blood) |
| [src/platform/windows/sqlite_windows.blood](src/platform/windows/sqlite_windows.blood) | Bind Windows SQLite calls and copy text before the current row expires. | [Database tests](src/storage/history_store_tests.blood) |
| [src/storage/history_store.blood](src/storage/history_store.blood) | Own the database, insert and prune atomically, and stream the most recent samples. | [Reopening, rollback and read-only access](src/storage/history_store_tests.blood) |
| [src/core/sampler.blood](src/core/sampler.blood) | Coordinate all seven collectors, advance the baselines and summarize bounded CPU history. | [Gaps, eviction and scheduling](src/core/sampler_tests.blood) |
| [src/ui/console.blood](src/ui/console.blood) and [Windows console detection](src/platform/windows/console_windows.blood) | Render the meters, physical counts and process address space, or fall back to plain lines. | [Formatting and missing data](src/ui/console_tests.blood) |

**Ownership and borrowing.** The Windows memory collector owns a fresh buffer. `WindowsMemory.status(mut buffer)` borrows it exclusively for the duration of the call. The returned snapshot contains numbers, so it retains no reference to that buffer. The combined `SystemSample` moves as a single value. The sampler owns its CPU history, which `cpu_stats` borrows for reading.

**Typed effects and failure handling.** `needs` makes each function's dependencies visible. `main` supplies `WindowsCpu`, `WindowsCores`, `WindowsMemory`, `WindowsDisk`, `WindowsNetwork`, `WindowsProcesses`, `WindowsGpu`, `WindowsGpuCounters`, `WindowsConsole`, `WindowsSqlite`, `ui.WindowHost`, `std.tasks.PoolTasks` and `std.Unsafe` through `provide`. The math functions require no OS access. `MemoryReading` distinguishes a valid snapshot, a failed call with a Windows error code and invalid counts. CPU uses `Result` for OS errors and `Option` for invalid intervals. Output errors propagate with `fails { std.sys.IoError }` and `?`.

**Disk ownership and effects.** The collector borrows a NUL-terminated UTF-16 root, such as `C:\`, for each Win32 call. The `@ptr` annotation passes the slice as a pointer without an extra length argument. Windows fills three distinct `mut u64` outputs. The owning `Vec<DiskVolume>` moves into the combined sample. The renderer borrows that list. A discovery error is represented by `Result`, while `DiskReading` separates valid capacity, an individual API failure and inconsistent measurements. Labels use `Option<str>` independently of capacity.

**Native interoperability.** The [manifest](package.blood) lists 37 Win32 symbols, 15 SQLite symbols and the `@indirect` capability. Blood's [FFI](https://github.com/anomalyco/blood/blob/v0.0.26/docs/guide/ffi.md) passes a mutable `@repr(C)` structure as a pointer. `MemoryStatusEx` contains two `u32` and seven `u64` fields in SDK order. Even the unused commit and reserved fields are needed for correct offsets and buffer size. `std.mem.size_of<MemoryStatusEx>()` supplies `dwLength`. Tests verify a size of 64 bytes and alignment of 8 on x64.

**Console output.** [GetStdHandle](https://learn.microsoft.com/en-us/windows/console/getstdhandle) and [GetConsoleMode](https://learn.microsoft.com/en-us/windows/console/getconsolemode) check for existing cursor-control support without altering terminal settings. [The interoperability test](src/platform/windows/interop_tests.blood) compares `GetCurrentProcessId` with Blood's PID wrapper.

**Testing.** `std.Tape` generates counter components and byte counts. Properties check GPU load under changing timer offsets, CPU bounds and reconstructed busy time, RAM and disk bounds, quota handling and exact conservation of bytes. The network property verifies nonnegative rates and checks that doubling the elapsed time halves both rates for the same counter deltas. `Clock.Test` simulates refresh intervals and separate acquisition times. `Stdio.Capture` checks the terminal and plain-text formats, including partial failures. Run `blood guide testing`, `blood guide effects` and `blood guide ffi` for the pinned compiler's rules.

## Live validation

### Responsiveness checks

The live window continued responding while the sampler was busy. On a Windows 11 x64 desktop with 24 logical processors and roughly 372 processes, the median of the three 95th-percentile message round trips fell from 6.24 ms to 0.36 ms. The worker also used more memory and slightly more CPU.

| Metric | [Phase 5A](https://github.com/Athulanisoya/SysMon/commit/e8418bcff0348a57525fa0952f7fdbef2bb4d72997e5a726d607a624ead079bd) | Phase 5B |
| --- | ---: | ---: |
| Window message response, p95 | 6.24 ms | 0.36 ms |
| First submitted frame from entry to `main` | 347.5 ms | 181.4 ms |
| First collection complete | 353.4 ms | 302.3 ms |
| Mean collection duration | 5.48 ms | 3.77 ms |
| Mean interval at a 100 ms target | 103.65 ms | 101.81 ms |
| Mean read overlap | — | 1.90 ms |
| Mean delivery time | — | 3.32 ms |
| CPU share of machine | 0.665% | 0.724% |
| Peak sampled working set | 139.8 MiB | 143.0 MiB |

**Method.** The final comparison used `--gui --profile --count 35 -i 100 --history FILE` with a fresh database per run in the order 5A, 5B, 5B, 5A, 5A, 5B. All 210 rows were present, in order, with the expected elapsed times. Neither version missed a whole period during these runs. The table reports medians of per-run measurements. CPU share uses process CPU time divided by launch-to-exit time and processor count. A PowerShell harness sent `WM_NULL` with a 600 ms timeout and slept 12 ms between probes. The p95 calculation covers seconds 1 to 3.45 after launch. It tests message handling. Physical input and display latency are outside this measurement. Busy periods during startup can still take longer. The longest first-second probe in Phase 5B took 30.4 ms. These short local measurements depend on Windows scheduling, drivers, storage and other applications.

**Blocked writer.** During a separate 12-sample run per version a second SQLite connection held a write lock on each test database for about 215 ms. The slowest window probe during contention took 198.2 ms in Phase 5A and 0.82 ms in Phase 5B. Both recorded all 12 samples and reported one missed period. Moving the write to a worker kept the window responsive even though the next sample was late.

**Lifecycle.** The window closed during counter startup and during a 60-second idle interval without waiting for a sample. The dashboard completed six samples restricted to one logical processor. An invalid recording path returned exit code 1 with a history diagnostic. Another live recording captured 17 samples while the interval changed from 250 to 500 to 1,000 ms. Hardware, Process Explorer, alert transitions and disabled collectors were checked. Replay opened a Phase 5A recording without starting live collectors or changing the database hash.

### Performance checks

In the Phase 4D to 5A comparison on one Windows 11 x64 machine with 24 logical processors and about 370 processes, switching the process list API reduced the time spent sampling processes by 72%. Overall collection took 62% less time. Startup and peak resident memory did not improve.

| Metric | [Phase 4D](https://github.com/Athulanisoya/SysMon/commit/fc4e149d7e2f2681a5b6280a9e70914f320e6e276ff06e5c3833e8087f946acf) | Phase 5A |
| --- | ---: | ---: |
| Process stage per sample | 11.69 ms | 3.26 ms |
| Collection per sample | 13.66 ms | 5.21 ms |
| SysMon CPU time per run | 828 ms | 625 ms |
| CPU share of machine | 0.834% | 0.629% |
| Mean interval at a 100 ms target | 108.11 ms | 106.92 ms |
| 95th percentile interval | 110.76 ms | 110.14 ms |
| Peak sampled working set | 140.80 MiB | 141.21 MiB |
| Peak sampled private bytes | 170.72 MiB | 166.98 MiB |
| Launch to first detected window | 391 ms | 404 ms |
| Launch to exit | 4.142 s | 4.233 s |

**Method.** Both Windows x64 builds used Blood 0.0.26 with profiling disabled. The six runs used the order 4D, 5A, 5A, 4D, 4D, 5A with `--gui --count 35 -i 100 --history FILE` and a fresh file each time. All six runs recorded 35 samples. The table gives the median of each set of three results. Exclude the first row for steady sampling. This method is specific to the consecutive reads in Phases 4D and 5A. For those builds, average the differences from `gpu_at_ns` and `cpu_at_ns` to `processes_at_ns` for the process and collection rows respectively. This common collection span starts just after the CPU read. The built-in `collect` timer starts just before it. Compute intervals between CPU timestamps. Poll the main window handle and memory about every 10 ms and divide process CPU time by wall time and processor count. A detected window can precede a finished frame. These short tests reflect one desktop workload and are sensitive to scheduling, driver state and other apps.

**Responsiveness.** In two separate runs per build with `--gui -i 100 -n 46`, a PowerShell harness sent `WM_NULL` to the test window with `SendMessageTimeoutW`, waiting 12 ms between probes. From 1 to 4.35 seconds after launch, the 95th percentile round trip was 21.1–22.4 ms in Phase 4D and 3.8–6.7 ms in Phase 5A. The longest first-second response was 35.4 ms and 23.3 ms respectively. No probe reached the 600 ms timeout. This measures the UI thread's ability to respond to messages. A visible frame also depends on rendering and the display.

**Phase 5A startup tradeoff.** An early-window experiment blocked input for over 200 ms during GPU initialization. Phase 5A warmed the counters before opening the window because the GPU service was then unavailable on workers. Phase 5B moved the complete query lifetime into the [live worker](#concurrent-collection).

**Benchmarks and compatibility.** With the [benchmark command](#blood-performance-techniques), the median iteration took 137 ns to parse two GPU counter names and 19.8 µs to reduce a 3,600-point hardware series. Both Windows enumeration paths were exercised on Windows 11, including a forced Tool Help fallback. Windows 10 was not tested directly.

**End-to-end profiling.** A live dashboard run wrote 20 SQLite rows for 20 profiled samples while switching to Hardware and resizing the window. Process Explorer submitted six frames for five samples. Replaying a Phase 4D recording timed two reads, collected zero live samples and left the database hash unchanged. The CLI emitted six ordinary sample lines and a separate profile. JSON export returned all six recorded rows.

### Hardware checks

On Windows 11 x64 at 150% display scaling, a 28-sample recording contained 24 logical processors, two graphics adapters, three local drives and six interfaces. Choosing a CPU cell changed both the main graph and the preview page. Replay showed 38.1 °C for one GPU and no temperature on the other. A drive with 507.70 GiB available had distinct fitted scale limits of 507.69 and 507.71 GiB. The selected interface's 19.15 KiB/s download peak matched the JSON export at 10:51:17.255 UTC. The file hash stayed the same across replay.

### Process Explorer checks

On Windows 11 x64 at 150% display scaling, a live run with `--top 2` exposed 345 processes in the explorer while recording two rows. Checks included mixed-case search, the **Denied** filter in a narrow window, working-set sorting and the selected CPU graph. In another run with `--top 3`, all 59 saved snapshots retained exactly three CPU-ranked rows after changing the explorer order. In read-only replay, stepping forward moved the selected process from first to second while its details stayed attached to the same PID and start time. The database file hash was unchanged.

### Real-time graphs and replay checks

On Windows 11 at 150% display scaling, the live dashboard saved 55 samples. Two SQLite reads during a held selection showed that the CPU sampling clock advanced by 972 ms. In a replay of a separate recording, the selected CPU value and first process ID matched the corresponding JSON export.

A generated 3,720-row test database included a 99% CPU peak and 200 missing CPU readings. The newest page showed 3,400 valid values out of 3,600, a visible gap and the 99% peak. Selecting **Peak** moved both cursors to the injected spike at 18:40:00 UTC. **Older** showed the remaining 120 rows. Back on the newest page, **1 min** included 61 one-second samples with both endpoints. The database file hash was identical before and after replay.

### Native dashboard checks

The Windows 11 x64 build opened a native window at 150% display scaling. Selecting Memory switched the graph and narrowing the window changed the card grid to two columns. A session with SQLite enabled recorded 39 distinct samples. The first 33 used 150 ms and CPU ranking. After using both controls, the next six used 500 ms and memory ranking. Escape and the title-bar close action both returned exit code 0.

To exercise live alerts and SQLite retention, use a new database path in the following example. The low memory threshold intentionally triggers an alert on a typical machine.

```powershell
.\build\SysMon.exe --gui -i 100 -n 68 --gpu off --cores off --top 0 --alert-memory 1 --history .\build\window-test.db --history-limit 64
$rows = @(.\build\SysMon.exe --history .\build\window-test.db --history-last 100 | ConvertFrom-Json)
$rows.Count
$rows[-1].alerts
```

The window closed after 68 intervals. The newest 64 records remained with the disabled collectors absent and the RAM alert active. Reopening the database with all collectors and `--top 500` recorded 345 processes on the first sample. The first alert appeared on sample three. A separate CLI run with `--count 3` produced three plain output rows.

### Resource alert checks

On Windows 11 x64, SysMon recorded 40 intervals with all ten rules enabled. An independent calculation compared 1,800 per-resource decisions with the CPU, logical processor, memory, disk, GPU and network measurements stored in SQLite. The comparisons matched. Across all rules, 31 raises, 13 recoveries and one unavailable reading produced 45 timestamped notifications. The 669 ongoing alert rows stayed out of stderr. All 40 samples replayed exactly. These counts describe one workload.

The generated alert test checks 1,024 sequences of 64 readings with different thresholds, required streak lengths and gaps. Deterministic tests cover PID reuse, reordered GPUs, simultaneous devices, network units, display limits and replay of older samples.

### History checks

On Windows 11 x64, two 60-frame recordings at a requested 100 ms interval took 7.2 and 7.5 seconds including startup. A separate SQLite 3.49.1 reader checked the live database four times. SysMon also read the last four records while the writer was active. With a retention limit of 12, the final IDs were 49 through 60. All 12 replayed JSON records matched the SQLite rows, and `PRAGMA integrity_check` returned `ok`.

Reopening with a limit of four and writing two more samples retained IDs 59 through 62. Those new rows had null GPU, core and process data when those collectors were switched off. A competing write lock produced a diagnostic without appending a row. SysMon refused an unrelated database and left its bytes unchanged. An interrupted test writer left seven committed records. SysMon reopened the file and appended an eighth, preserving the previous seven. Blood tests also force a deletion failure to verify rollback of the matching insert.

### GPU checks

On a Windows 11 x64 system with integrated and discrete graphics, SysMon reported two hardware GPUs. In four one-second intervals, an independent Windows `PerformanceCounterCategory` reader sampled `GPU Engine` and `GPU Adapter Memory`. It matched instances by LUID and physical index and used `CounterSample.Calculate` for each engine/process pair. All 16 memory comparisons matched at the displayed precision. Across eight load comparisons the maximum difference was 4.0 percentage points. The sampling windows started and ended at slightly different times. The discrete sensor read 52.9°C and a subsequent NVIDIA utility reading was 52.91°C. The integrated GPU returned no usable temperature.

At a requested 100 ms interval, 60 combined frames took 6.80 seconds including startup. Both GPUs returned utilization and memory data on every frame. After warm-up the process handle count stayed at 100 and private memory measured 7.71 MiB at frames 4 and 58. A further 12 frames with `--gpu off` retained the other metrics. In a restricted session PDH returned `PDH_NO_DATA`. The monitor continued showing names, capacities, available temperature and other system readings. These observations describe one machine and workload.

### Logical processor checks

On a Windows 11 x64 machine with 24 logical processors, 12 one-second frames produced 288 valid entries. The mean absolute difference between the per-frame logical processor average and the overall CPU meter was 0.09 percentage points. Comparing each slot to the corresponding Windows `Processor` performance counter over the last 11 frames gave 264 comparisons with a mean absolute difference of 0.54 percentage points. The two collectors sample at slightly different times.

At the minimum 100 ms interval, the same machine completed 100 combined frames in 10.12 seconds. Of 2,400 logical processor slots, 2,390 had valid readings and 10 showed `N/A`. All ten gaps recovered. These results describe one workload.

To compare logical processor 0 on an English-language Windows installation, run the commands below. The first interval includes application startup. Compare the following intervals for closer timing.

```powershell
$counter = [System.Diagnostics.PerformanceCounter]::new('Processor', '% Processor Time', '0', $true)
try {
    [void]$counter.NextValue()
    .\build\SysMon.exe --cores all --top 0 -i 1000 -n 5 | ForEach-Object {
        $windows = $counter.NextValue()
        if ($_ -match 'Logical CPUs  0=([^\s]+)') {
            'LP 0    SysMon {0}    Windows {1:F1}%' -f $Matches[1], $windows
        }
    }
} finally {
    $counter.Dispose()
}
```

### Process checks

On Windows 11 x64, a 40-sample run at 250 ms verified CPU order for 14,082 process rows. For 7,202 rows with readable memory, the displayed RAM percentage agreed with the working set divided by Windows' physical memory total within the display rounding tolerance. Restricted rows remained visible. While the monitor was running, 39 checks of its own Windows process showed 64 open handles throughout. The mean reported CPU usage was 0.32% against 0.29% calculated from Windows processor time. Mean absolute differences were 0.014 MiB for working set and 0.033 MiB for private memory. The two measurements were taken at slightly different times.

A separate 30-sample run at 100 ms verified working-set order across 10,350 rows and matched the PowerShell host's identity and active status in every sample. These figures describe one machine and workload.

To compare the largest readable working sets, run these commands in PowerShell. Compare matching PIDs because processes can start, exit or change rank between calls.

```powershell
.\build\SysMon.exe --sort memory --top 5 --count 1 | ForEach-Object { $_ }
Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 5 Id, ProcessName,
    @{Name='WS MiB'; Expression={[math]::Round($_.WorkingSet64 / 1MB, 1)}},
    @{Name='Private MiB'; Expression={[math]::Round($_.PrivateMemorySize64 / 1MB, 1)}}
```

PowerShell's `CPU` field is cumulative processor time in seconds. To compare a percentage, subtract successive `TotalProcessorTime` readings for the same process, then divide by elapsed seconds and logical processor count and multiply by 100.

### Network, disk, memory and CPU checks

The Phase 2D Windows x64 build completed 100 combined readings in 11.0 seconds including startup at a requested 100 ms interval. The six adapters matched the active list from `Get-NetAdapter -IncludeHidden`. All 600 interface totals and 100 combined totals matched the exact byte counts. For the two visible adapters, all 200 pairs of counters fell between the `Get-NetAdapterStatistics` readings taken immediately before and after the run. For 124 nonzero rate observations, dividing transferred bytes by displayed rates gave a mean interval of 100.47 ms. Rounding affects this estimate. Adapter resets and reconnects were exercised with deterministic test inputs.

To compare local counters, take a Windows reading on each side of a short run. Compare the same adapter by name. Hidden interfaces may be missing from the statistics command.

```powershell
Get-NetAdapter -IncludeHidden | Where-Object Status -eq 'Up' | Select-Object Name, ifIndex
Get-NetAdapterStatistics | Select-Object Name, ReceivedBytes, SentBytes
.\build\SysMon.exe -i 250 -n 4 | ForEach-Object { $_ }
Get-NetAdapterStatistics | Select-Object Name, ReceivedBytes, SentBytes
```

The earlier Phase 2C build completed 100 combined readings in 10.1 seconds at a requested 100 ms interval. On the test machine's single fixed drive, the label and displayed total agreed with `Win32_LogicalDisk`. Available space differed from `DriveInfo.AvailableFreeSpace` by 1.17 MiB on average and 1.25 MiB at most. The displayed values are rounded to 0.01 GiB and measurements occur at slightly different times. Multiple drives, drive removal and quotas were exercised with test data.

Compare the system drive against Windows in PowerShell.

```powershell
$drive = [System.IO.DriveInfo]::new($env:SystemDrive)
.\build\SysMon.exe -n 3 | ForEach-Object {
    $available = $drive.AvailableFreeSpace
    $total = $drive.TotalSize
    $_
    'Windows {0} {1}  {2:P1} used  {3:F2}/{4:F2} GiB  Avail {5:F2} GiB' -f (
        $drive.Name, $drive.VolumeLabel, (1 - $available / $total),
        (($total - $available) / 1GB), ($total / 1GB), ($available / 1GB)
    )
}
```

To check physical RAM on Windows with English performance counter names, compare each displayed `Avail` value with the last column.

```powershell
$os = Get-CimInstance -ClassName Win32_OperatingSystem -Property TotalVisibleMemorySize
'Windows total {0:F2} GiB' -f ($os.TotalVisibleMemorySize / 1MB)
$ram = [System.Diagnostics.PerformanceCounter]::new('Memory', 'Available Bytes', '', $true)
try {
    .\build\SysMon.exe -n 5 | ForEach-Object {
        '{0}    Windows available {1:F2} GiB' -f $_, ($ram.RawValue / 1GB)
    }
} finally {
    $ram.Dispose()
}
```

To compare against Windows' aggregate processor-time counter on an English-language system, use the following PowerShell check. Localized installations may use different performance counter names. The two reads occur at slightly different times. Exact equality is not expected.

```powershell
$counter = [System.Diagnostics.PerformanceCounter]::new('Processor', '% Processor Time', '_Total', $true)
try {
    [void]$counter.NextValue()
    .\build\SysMon.exe -i 5000 -n 3 | ForEach-Object {
        $windows = $counter.NextValue()
        '{0}    Windows {1:F2}%' -f $_, $windows
    }
} finally {
    $counter.Dispose()
}
```

To exercise the history past capacity, run `.\build\SysMon.exe -i 100 -n 100`. During validation a separate calculation over the most recent 60 displayed CPU values matched each peak and mean within display precision. The eviction test checks the same rule with deterministic input.

Inspect the native file with LLVM.

```powershell
llvm-readobj --file-headers --coff-imports .\build\SysMon.exe |
    Select-String 'Machine:|Subsystem:|KERNEL32.dll|GetSystemTimes|GlobalMemoryStatusEx|GetLastError|GetActiveProcessorGroupCount|GetConsoleMode|GetStdHandle|GetLogicalDrives|GetDiskFreeSpaceExW|GetDriveTypeW|GetVolumeInformationW|ThreadErrorMode|IPHLPAPI.dll|GetIfTable2|FreeMibTable|CreateToolhelp32Snapshot|Process32FirstW|Process32NextW|OpenProcess|GetProcessTimes|K32GetProcessMemoryInfo|GetExitCodeProcess|GetActiveProcessorCount|CloseHandle|GetConsoleScreenBufferInfo|GetModuleHandleW|GetProcAddress|D3DKMT|LocalAlloc|LocalFree|Pdh|sqlite3'
```

The verified executable reports AMD64 and the Windows console subsystem. The imports include the runtime lookup functions. The native processor query is resolved at startup when enabled. This build covers overall CPU, logical processors, memory, GPUs, disk capacity, network traffic and processes. SQLite history and resource alerts are optional. The same executable opens the native dashboard with `--gui`.

## Requirements

Blood is pre-alpha. Its [Windows guide](https://github.com/anomalyco/blood/blob/v0.0.26/docs/windows-bootstrap.md) describes native Windows support as experimental. The manifest pins [Blood 0.0.26](https://github.com/anomalyco/blood/releases/tag/v0.0.26), the version verified during Phase 1.

| Component | Requirement | Verified here |
| --- | --- | --- |
| Host | 64-bit Windows 10 or 11, x86-64-v3 for the [prebuilt toolchain](https://github.com/anomalyco/blood/blob/v0.0.26/skills/blood/SKILL.md#install) | Windows 11 25H2, build 26200, x64 with AVX2 |
| Compiler | Blood 0.0.26 and its matching precompiled standard library | `blood 0.0.26 (#2be6ca2d, store vintage #33f2e756)` |
| [LLVM](https://github.com/llvm/llvm-project/releases) | Clang 16 or newer and `lld-link.exe` | Both 23.1.7 |
| [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022) | Desktop development with C++, x64 MSVC tools, Windows 10 or 11 SDK | Build Tools 2022, MSVC 14.44.35207, SDK 10.0.26100.0 |
| Shell | PowerShell 7 for these commands | 7.7.0 |

The SDK supplies the Windows and UCRT import libraries. Blood uses LLVM and the MSVC toolchain to produce a native console executable. The built file imports `KERNEL32.dll`, `IPHLPAPI.dll`, `GDI32.dll`, `pdh.dll`, `winsqlite3.dll`, `d3d12.dll`, `dxgi.dll`, `DWrite.dll`, `dcomp.dll`, Windows runtime libraries and `VCRUNTIME140.dll`. If a destination machine lacks the latter, install Microsoft's [x64 Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist). The executable was tested on this Windows 11 machine. Windows 10 and older CPUs remain untested.

### Install on a fresh machine

Install LLVM and the Build Tools components above. Include LLVM's `bin` directory in PATH. The [official PowerShell installer](https://github.com/anomalyco/blood/blob/v0.0.26/tools/install/install.ps1) verifies the Windows archive's SHA-256 and installs the matching standard library. Download and inspect the pinned script first.

```powershell
$installer = Join-Path $env:TEMP 'blood-install-0.0.26.ps1'
Invoke-WebRequest -Uri 'https://raw.githubusercontent.com/anomalyco/blood/v0.0.26/tools/install/install.ps1' -OutFile $installer
Get-Content -LiteralPath $installer
```

After review, use the same versioned directory as this development machine.

```powershell
pwsh -File $installer -Version 0.0.26 -InstallRoot "$env:LOCALAPPDATA\Programs\Blood-0.0.26"
```

Open a new terminal and verify `Get-Command blood, clang, lld-link` and `blood --version`. The existing install was reused for Phase 1. The fresh installation procedure comes from upstream. On Windows, install a missing pinned version manually. Keep `bin` and `share\blood\std-store` together under the same install root.

### Recreate the starting scaffold

Only use these commands in **an empty directory** to reproduce the original template. This checkout is already initialized.

```powershell
blood new . --name sysmon
blood test --engine native
blood run
```

The original template prints `hello from sysmon`. This project uses the manifest and complete `src` tree linked above in place of the generated root `main.blood`. The generated [.gitattributes](.gitattributes), [.gitignore](.gitignore), and [AGENTS.md](AGENTS.md) remain in the project.

## Later phases

Exercise longer recordings, hot-plug events and repeated database failures under load. Measure replay page latency separately on large archives.
