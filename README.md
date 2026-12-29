# SysMon for Windows

**Phase 2C · Live CPU, memory and disk monitoring**

SysMon samples CPU time, physical RAM and local disk capacity once per second by default. It also reports the virtual address space available to SysMon itself. The program uses Blood and Windows APIs directly, with no external packages, native shims, worker threads or data files.

## Run the monitor

From the project root in PowerShell, run the built executable. Press **Ctrl+C** to stop.

```powershell
.\build\SysMon.exe
```

On a Windows terminal with virtual terminal processing enabled, memory and disk figures appear immediately. CPU utilization needs two reads, so its first percentage appears after one interval. Each detected volume has a separate row. Use at least 80 columns for in-place refresh.

```text
SysMon  |  PID 30760  |  250 ms  |  CPU window 60  |  Ctrl+C to stop
CPU  [#-------------------]  3.0%    Avg  3.0%    Peak  3.0%
RAM  [############--------]  61.2%   Used 14.34/23.43 GiB   Avail 9.10 GiB
SysMon virtual  131067.918 GiB available / 131072.000 GiB total
Disk C: System [####----]  49.5%  Used 234.83/474.53 GiB  Avail 239.70 GiB
```

This example uses a 250 ms interval and an illustrative volume label. CPU average and peak cover the last 60 intervals. RAM and disk figures show used / total and available space. Each value is rounded independently, so displayed parts can differ from the displayed total by 0.01 GiB.

| Option | Meaning |
| --- | --- |
| `-i`, `--interval-ms` | Milliseconds between samples, from 100 to 60000 inclusive. Default 1000. |
| `-n`, `--count` | Stop after a positive number of intervals. Omit for continuous monitoring. The baseline is excluded. Missing intervals count toward the limit. |
| `-h`, `--help` | Show all options and exit. |

```powershell
.\build\SysMon.exe --interval-ms 250 --count 8
.\build\SysMon.exe -i 1000 -n 5 | ForEach-Object { $_ }
```

Pipes, files and consoles without virtual terminal support receive one combined line per interval without cursor controls. Exit code 0 means completion or a closed output pipe, 1 means an output failure, and 2 means a usage error. If a collector fails, its fields show `N/A` with a reason. The other collector keeps reporting, and SysMon retries on the next interval.

Ctrl+C uses the Windows console's interrupt handling. An isolated console test confirmed exit with status `0xC000013A`. A host that passes a literal control character as input may leave the monitor running. Use `--count` for automated runs.

## Build and verify

Use PowerShell 7 beside [package.blood](package.blood). If a terminal predates the tools' installation on the development machine, reopen it or update PATH for this session.

```powershell
$env:Path = "$env:LOCALAPPDATA\Programs\Blood-0.0.26\bin;$env:ProgramFiles\LLVM\bin;$env:Path"
```

The following commands stop on the first failed build step. Expect 40 tests per suite, 1,024 generated cases each for CPU, RAM and disk percentages, a successful check, zero lint findings and three combined readings.

```powershell
New-Item -ItemType Directory -Force -Path .\build | Out-Null
blood test --engine native &&
    blood test --engine native --release &&
    blood test --engine vm --seeds 1024 -k 'percentage is bounded' &&
    blood check &&
    blood lint &&
    blood build sysmon.main --target x86_64-pc-windows-msvc -o .\build\SysMon.exe &&
    .\build\SysMon.exe --count 3
```

For a quick iteration, run `blood test` and `blood run -- --interval-ms 250 --count 6`. Use `blood test --list` to see the individual tests.

## How disk monitoring works

Disk utilization measures **occupied storage capacity**. A value of 50% means half of the caller's capacity is used. This metric is independent of read/write throughput and disk active time.

1. [GetLogicalDrives](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getlogicaldrives) supplies a drive-letter mask on each refresh. [GetDriveTypeW](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getdrivetypew) selects fixed, removable and RAM drives. Network shares, optical media and volumes mounted only in directories are outside this view. Each letter is shown separately, with no aggregate that could double-count aliases.
2. [GetDiskFreeSpaceExW](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getdiskfreespaceexw) returns three unsigned 64-bit byte counts. SysMon pairs the capacity visible to the caller with the bytes available to that caller. When quotas apply, the volume-wide free count may exceed the caller's entire capacity.
3. [GetVolumeInformationW](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getvolumeinformationw) reads the volume label. If a label is missing or unreadable, the capacity stays visible. The live display shortens long names at Unicode character boundaries and may omit the meter to make room for large figures. Plain output preserves the full label with control characters escaped.

```text
used    = caller capacity − caller available
usage % = 100 × (used / caller capacity)
```

SysMon checks for zero capacity or inconsistent byte counts before doing arithmetic. A failed drive shows its Windows error code. Subsequent drives, CPU and RAM continue reporting. During disk queries, [SetThreadErrorMode](https://learn.microsoft.com/en-us/windows/win32/api/errhandlingapi/nf-errhandlingapi-setthreaderrormode) suppresses critical-error dialogs for empty media slots on the sampling thread. SysMon saves and restores the thread's existing mode.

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
- **Timing.** The loop timestamps CPU, RAM and each drive separately with Blood's monotonic clock. CPU describes the preceding interval, while memory and disk readings describe their respective calls. The loop sleeps for the requested interval minus the time spent since the CPU read. If output takes longer than the requested interval, the loop takes one fresh reading and resumes from that time. The in-memory history is a count-based window. The average is the arithmetic mean of valid percentages, with equal weight per sample.

## Source and Blood concepts

All files share `namespace sysmon`. Sibling `*_tests.blood` files are omitted from normal builds.

| Source | Role | Tests |
| --- | --- | --- |
| [src/main.blood](src/main.blood) | Parse arguments with `@derive(cli.Command)`, validate bounds, wire the Windows services and run the loop. | [CLI and simulated time](src/main_tests.blood) |
| [src/platform/windows/cpu_windows.blood](src/platform/windows/cpu_windows.blood) | Declare the Windows ABI and convert each [FILETIME](https://learn.microsoft.com/en-us/windows/win32/api/minwinbase/ns-minwinbase-filetime) to a 64-bit tick count. | [Windows calls and word boundaries](src/platform/windows/cpu_windows_tests.blood) |
| [src/platform/windows/memory_windows.blood](src/platform/windows/memory_windows.blood) | Define the SDK structure and call `GlobalMemoryStatusEx`. | [Structure size, alignment and a live read](src/platform/windows/memory_windows_tests.blood) |
| [src/core/memory.blood](src/core/memory.blood) | Check capacities and calculate physical usage in bytes and percent. | [Boundary values and generated properties](src/core/memory_tests.blood) |
| [src/core/cpu.blood](src/core/cpu.blood) | Validate counters and calculate the percentage without OS calls or output. | [Examples and generated properties](src/core/cpu_tests.blood) |
| [src/platform/windows/disk_windows.blood](src/platform/windows/disk_windows.blood) | Discover local drive letters and query space and labels using UTF-16 paths. | [Drive types, errors and a live read](src/platform/windows/disk_windows_tests.blood) |
| [src/core/disk.blood](src/core/disk.blood) | Validate caller and volume counts and calculate capacity usage. | [Quotas, edge cases and generated properties](src/core/disk_tests.blood) |
| [src/ui/disk.blood](src/ui/disk.blood) | Format volume names, utilization, space and per-drive errors. | [Unicode labels, mixed results and changing drive counts](src/ui/disk_tests.blood) |
| [src/core/sampler.blood](src/core/sampler.blood) | Timestamp CPU, RAM and each volume, advance the CPU baseline and summarize its bounded history. | [Gaps, eviction and scheduling](src/core/sampler_tests.blood) |
| [src/ui/console.blood](src/ui/console.blood) and [Windows console detection](src/platform/windows/console_windows.blood) | Render the meters, physical counts and process address space, or fall back to plain lines. | [Formatting and missing data](src/ui/console_tests.blood) |

**Ownership and borrowing.** The Windows memory collector owns a fresh buffer. `WindowsMemory.status(mut buffer)` borrows it exclusively for the duration of the call. The returned snapshot contains numbers, so it retains no reference to that buffer. The combined `SystemSample` moves as a single value. The sampler owns its CPU history, which `cpu_stats` borrows for reading.

**Typed effects and failure handling.** `needs` makes each function's dependencies visible. `main` supplies `WindowsCpu`, `WindowsMemory`, `WindowsDisk` and `WindowsConsole` through `provide`. The math functions require no OS access. `MemoryReading` distinguishes a valid snapshot, a failed call with a Windows error code and invalid counts. CPU uses `Result` for OS errors and `Option` for invalid intervals. Output errors propagate with `fails { std.sys.IoError }` and `?`.

**Disk ownership and effects.** The collector borrows a NUL-terminated UTF-16 root, such as `C:\`, for each Win32 call. The `@ptr` annotation passes the slice as a pointer without an extra length argument. Windows fills three distinct `mut u64` outputs. The owning `Vec<DiskVolume>` moves into the combined sample. The renderer borrows that list. A discovery error is represented by `Result`, while `DiskReading` separates valid capacity, an individual API failure and inconsistent measurements. Labels use `Option<str>` independently of capacity.

**Native interoperability.** The [manifest](package.blood) lists 13 Win32 symbols. Blood's [FFI](https://github.com/anomalyco/blood/blob/v0.0.26/docs/guide/ffi.md) passes a mutable `@repr(C)` structure as a pointer. `MemoryStatusEx` contains two `u32` and seven `u64` fields in SDK order. Even the unused commit and reserved fields are needed for correct offsets and buffer size. `std.mem.size_of<MemoryStatusEx>()` supplies `dwLength`. Tests verify a size of 64 bytes and alignment of 8 on x64.

**Console output.** [GetStdHandle](https://learn.microsoft.com/en-us/windows/console/getstdhandle) and [GetConsoleMode](https://learn.microsoft.com/en-us/windows/console/getconsolemode) check for existing cursor-control support without altering terminal settings. [The interoperability test](src/platform/windows/interop_tests.blood) compares `GetCurrentProcessId` with Blood's PID wrapper.

**Testing.** `std.Tape` generates counter components and byte counts. Properties check CPU bounds and reconstructed busy time, RAM and disk bounds, quota handling and exact conservation of bytes. `Clock.Test` simulates refresh intervals and separate acquisition times. `Stdio.Capture` checks the terminal and plain-text formats, including partial failures. Run `blood guide testing`, `blood guide effects` and `blood guide ffi` for the pinned compiler's rules.

## Live validation

The x64 build completed 100 combined readings in 10.1 seconds at a requested 100 ms interval. On the test machine's single fixed drive, the label and displayed total agreed with `Win32_LogicalDisk`. Available space differed from `DriveInfo.AvailableFreeSpace` by 1.17 MiB on average and 1.25 MiB at most. The displayed values are rounded to 0.01 GiB and measurements occur at slightly different times. Multiple drives, drive removal and quotas were exercised with test data.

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
    Select-String 'Machine:|Subsystem:|KERNEL32.dll|GetSystemTimes|GlobalMemoryStatusEx|GetLastError|GetActiveProcessorGroupCount|GetConsoleMode|GetStdHandle|GetLogicalDrives|GetDiskFreeSpaceExW|GetDriveTypeW|GetVolumeInformationW|ThreadErrorMode'
```

The verified executable reports AMD64 and the Windows console subsystem. This build covers aggregate CPU, memory and disk capacity. Per-core sampling, network monitoring, persistent storage and the GUI remain outside this phase.

## Requirements

Blood is pre-alpha. Its [Windows guide](https://github.com/anomalyco/blood/blob/v0.0.26/docs/windows-bootstrap.md) describes native Windows support as experimental. The manifest pins [Blood 0.0.26](https://github.com/anomalyco/blood/releases/tag/v0.0.26), the version verified during Phase 1.

| Component | Requirement | Verified here |
| --- | --- | --- |
| Host | 64-bit Windows 10 or 11, x86-64-v3 for the [prebuilt toolchain](https://github.com/anomalyco/blood/blob/v0.0.26/skills/blood/SKILL.md#install) | Windows 11 25H2, build 26200, x64 with AVX2 |
| Compiler | Blood 0.0.26 and its matching precompiled standard library | `blood 0.0.26 (#2be6ca2d, store vintage #33f2e756)` |
| [LLVM](https://github.com/llvm/llvm-project/releases) | Clang 16 or newer and `lld-link.exe` | Both 23.1.7 |
| [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022) | Desktop development with C++, x64 MSVC tools, Windows 10 or 11 SDK | Build Tools 2022, MSVC 14.44.35207, SDK 10.0.26100.0 |
| Shell | PowerShell 7 for these commands | 7.7.0 |

The SDK supplies the Windows and UCRT import libraries. Blood uses LLVM and the MSVC toolchain to produce a native console executable. The built file imports `KERNEL32.dll`, Windows runtime libraries and `VCRUNTIME140.dll`. If a destination machine lacks the latter, install Microsoft's [x64 Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist). The executable was tested on this Windows 11 machine. Windows 10 and older CPUs remain untested.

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

The compiler's `blood guide packages` lists `ui`, `ui.app`, `bsqlite` and `sql.sqlite`. The [UI manifest](https://github.com/anomalyco/blood/blob/v0.0.26/pkg/ui/package.blood) includes a Windows C host. [bsqlite](https://github.com/anomalyco/blood/blob/v0.0.26/pkg/bsqlite/README.md) implements SQLite file access in Blood and documents Windows locking limits. Neither has been built or tested here. All collectors currently share one sampling loop. A slow device can delay a refresh. If this becomes a problem, evaluate scoped background tasks and preserve each collector’s timestamps.
