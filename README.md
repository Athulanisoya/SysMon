# SysMon for Windows

**Phase 2A · Live CPU utilization**  
SysMon samples Windows CPU time once per second by default. The console shows current utilization and the mean and peak for the latest 60 intervals. The program is written in Blood and uses Kernel32 directly. There are no external packages, native shims, worker threads or data files.

## Run the monitor

From the project root in PowerShell, run the built executable. Press **Ctrl+C** to stop.

```powershell
.\build\SysMon.exe
```

The first call establishes a baseline. The first percentage appears after one interval. A terminal refreshes one line in place. Here is one reading from a live run at 250 ms.

```text
SysMon  |  PID 42412  |  250 ms  |  Last 60 intervals  |  Ctrl+C to stop
CPU  [#-------------------]  3.6%    Avg  3.1%    Peak  3.6%
```

| Option | Meaning |
| --- | --- |
| `-i`, `--interval-ms` | Milliseconds between samples, from 100 to 60000 inclusive. Default 1000. |
| `-n`, `--count` | Stop after a positive number of intervals. Omit for continuous monitoring. The baseline is excluded. Missing intervals count toward the limit. |
| `-h`, `--help` | Show all options and exit. |

```powershell
.\build\SysMon.exe --interval-ms 250 --count 8
.\build\SysMon.exe -i 1000 -n 5 | ForEach-Object { $_ }
```

Pipes and files receive a separate text line per interval, without screen controls. Exit code 0 means completion or a closed output pipe, 1 means an output failure, and 2 means a usage error. A failed measurement produces `N/A` and sampling continues.

Ctrl+C uses the Windows console's interrupt handling. An isolated console test confirmed exit with status `0xC000013A`. A host that passes a literal control character as input may leave the monitor running. Use `--count` for automated runs.

## Build and verify

Use PowerShell 7 beside [package.blood](package.blood). If a terminal predates the tools' installation on the development machine, reopen it or update PATH for this session.

```powershell
$env:Path = "$env:LOCALAPPDATA\Programs\Blood-0.0.26\bin;$env:ProgramFiles\LLVM\bin;$env:Path"
```

The following commands stop on the first failed build step. Expect 19 passing tests, 1,024 generated cases in the additional property run, a successful check, zero lint findings and three live CPU readings.

```powershell
New-Item -ItemType Directory -Force -Path .\build | Out-Null
blood test --engine native &&
    blood test --engine vm --seeds 1024 -k 'CPU percentage is bounded' &&
    blood check &&
    blood lint &&
    blood build sysmon.main --target x86_64-pc-windows-msvc -o .\build\SysMon.exe &&
    .\build\SysMon.exe --count 3
```

For a quick iteration, run `blood test` and `blood run -- --interval-ms 250 --count 6`. Use `blood test --list` to see the individual tests.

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
- **Timing.** A single loop timestamps the end of each read with Blood's monotonic clock and sleeps for the interval remaining after processing and output. If output takes longer than the requested interval, the loop takes one fresh reading and resumes from that time. The in-memory history is a count-based window. The average is the arithmetic mean of valid percentages, with equal weight per sample.

## Source and Blood concepts

All files share `namespace sysmon`. Sibling `*_tests.blood` files are omitted from normal builds.

| Source | Role | Tests |
| --- | --- | --- |
| [src/main.blood](src/main.blood) | Parse arguments with `@derive(cli.Command)`, validate bounds, wire the Windows service and run the loop. | [CLI and simulated time](src/main_tests.blood) |
| [src/platform/windows/cpu_windows.blood](src/platform/windows/cpu_windows.blood) | Declare the Windows ABI and convert each [FILETIME](https://learn.microsoft.com/en-us/windows/win32/api/minwinbase/ns-minwinbase-filetime) to a 64-bit tick count. | [Windows calls and word boundaries](src/platform/windows/cpu_windows_tests.blood) |
| [src/core/cpu.blood](src/core/cpu.blood) | Validate counters and calculate the percentage without OS calls or output. | [Examples and generated properties](src/core/cpu_tests.blood) |
| [src/core/sampler.blood](src/core/sampler.blood) | Advance the baseline, record timestamped samples in a bounded deque and summarize the window. | [Gaps, eviction and scheduling](src/core/sampler_tests.blood) |
| [src/ui/console.blood](src/ui/console.blood) | Render a terminal meter or line-oriented output with one decimal place. | [Formatting and missing data](src/ui/console_tests.blood) |

**Ownership and borrowing.** The sampler owns its deque. `record_cpu(mut sampler, ...)` borrows it exclusively while adding a sample. `cpu_stats` reads the history through a shared borrow. Small values such as `CpuTimes` are explicitly copyable. No history buffer is cloned for display.

**Typed effects and failure handling.** `needs` identifies the services a function uses. `main` supplies `WindowsCpu` through `provide`. The manifest grants standard I/O, clock and environment capabilities and explicitly names four Win32 imports. The collector returns `Result<CpuTimes, u32>` so a Windows error stays local to the sample. The math returns `Option<f64>` so a missing value cannot be mistaken for 0%. Output uses `fails { std.sys.IoError }` and `?`.

**Native interoperability.** Blood's [FFI](https://github.com/anomalyco/blood/blob/v0.0.26/docs/guide/ffi.md) maps each mutable `@repr(C)` argument to a distinct output pointer. Two ordered `u32` fields match the SDK's low and high DWORDs without an unaligned pointer cast. The Win32 BOOL return uses `i32`. The fourth import, `GetCurrentProcessId`, is also checked by the [Phase 1 interoperability test](src/platform/windows/interop_tests.blood).

**Testing.** `std.Tape` generates idle, busy-kernel and user components. A property checks the percentage bounds and reconstructs the known busy time from the result. `Clock.Test` advances without sleeping. `Stdio.Capture` checks both rendering modes. A native smoke test queries the real Windows counters. Run `blood guide testing`, `blood guide effects` and `blood guide ffi` to inspect the pinned compiler's rules.

## Live validation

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

On the development machine, eight one-second comparisons differed by 1.54 percentage points on average. Three five-second comparisons differed by 0.25 points on average. These are observations from short runs. The monitor's working set was about 4.7 MiB after seven one-second samples.

To exercise the history past capacity, run `.\build\SysMon.exe -i 100 -n 100`. During verification, 100 lines arrived in 10.1 seconds without gaps. A separate calculation over the most recent 60 printed values matched each peak and mean within display precision. The eviction test covers the same rule with deterministic input.

Inspect the native file with LLVM.

```powershell
llvm-readobj --file-headers --coff-imports .\build\SysMon.exe |
    Select-String 'Machine:|Subsystem:|KERNEL32.dll|GetSystemTimes|GetLastError|GetActiveProcessorGroupCount'
```

The verified executable reports AMD64 and the Windows console subsystem. This phase covers aggregate CPU only. Per-core sampling, persistent storage, memory monitoring and the GUI remain outside this build.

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

The compiler's `blood guide packages` lists `ui`, `ui.app`, `bsqlite` and `sql.sqlite`. The [UI manifest](https://github.com/anomalyco/blood/blob/v0.0.26/pkg/ui/package.blood) includes a Windows C host. [bsqlite](https://github.com/anomalyco/blood/blob/v0.0.26/pkg/bsqlite/README.md) implements SQLite file access in Blood and documents Windows locking limits. Neither has been built or tested here. A single CPU query needs no concurrent workers. Future independent collectors should retain separate sample timestamps.
