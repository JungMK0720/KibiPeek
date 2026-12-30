# Measuring KibiPeek

Status — **protocol only**. No native build has been measured. The HTML mockup is outside this protocol.

## Test setup

1. Use a Windows 11 x64 machine with 16 GiB of RAM and at most 64 logical processors for the reference run. Record OS build, CPU, logical processor count, RAM, display scale, monitor count, power mode, compiler, flags and exact Git revision. Measure the x64 Release executable outside a debugger.
2. Use a separate observer on the same machine. Collect counters once per second, matching the executable by PID and process creation time. Stop and invalidate the run if that process exits. Never include observer time in the app's CPU time. Record any child processes. A release candidate must have none.
3. Start with an empty native window built with the same toolchain, then the sampler, then the full build. Report each baseline independently. Apply release gates to absolute values from the full build. Keep the display on and the session unlocked. Never force a working-set trim.
4. Warm each short run for 60 seconds and sample for another 10 minutes. Repeat the reference run three times from a fresh process. Report **all** results. Every repetition must pass. Repeat on a laptop on battery and at 200% scale as separate compatibility runs. Keep the default interval at one second.

## Counters and formulas

| Metric | Collection method |
| --- | --- |
| Private bytes | [PROCESS_MEMORY_COUNTERS_EX.PrivateUsage](https://learn.microsoft.com/en-us/windows/win32/api/psapi/ns-psapi-process_memory_counters_ex). Measures committed private memory. |
| Working set | WorkingSetSize from the same record. Resident shared pages can also appear in other processes. |
| Mean CPU | 100 × change in process kernel plus user seconds / (elapsed monotonic seconds × logical processors). Use [GetProcessTimes](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getprocesstimes) and the same time unit for both deltas. |
| GUI objects | Use [GetGuiResources](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getguiresources) for GDI and USER counts. Record open handle and thread counts alongside them. |
| Process scans | Count entries to the process snapshot function in a separate instrumented run. Check that the function never runs in compact or tray-only mode. |

One MiB is 1,048,576 bytes. Sort valid samples and take the value at 1-based rank ceil(0.95 × N) for p95. Include sample count, gaps and peak values. Rerun if more than 1% of expected observations are missing. Missing entries are never zero. Record peak private bytes during panel transitions with a separate 100 ms observer, labelled as a sampled peak.

## Release gates

| Scenario | Procedure | Pass criteria |
| --- | --- | --- |
| Compact, then tray only | Run the short protocol in each mode, with no panel openings. | Each mode has p95 private bytes ≤ 4 MiB, p95 working set ≤ 10 MiB, mean CPU ≤ 0.10% and zero scans. |
| Detail churn | Warm with three open/close cycles. Open for 3 s, close for 3 s, repeat 100 times. Wait for quiescence for 30 s. | Exactly 100 new scans if each one can finish. Peak private bytes ≤ 12 MiB. No surviving snapshot thread or extra GUI handles. Repeat with slow scans to check cancellation and coalescing. |
| Eight hours | Warm with three cycles, leave compact mode visible. Compare medians for the first and last 5 minutes. | Private bytes increase ≤ 0.5 MiB. GDI and USER counts finish at the warmed baseline. Investigate any sustained rise in handle count. |
| Busy desktop | Run a repeatable local build. Open and close details. Repeat with synthetic low-memory input in the test harness. | UI remains usable. Counters do not freeze during scans. Pressure enters and clears at the specified thresholds. Do not deliberately exhaust the host. |
| Resume and recovery | Lock/unlock, suspend/resume, change scale, disconnect a monitor and simulate shell restart in a test session. | No catch-up burst, duplicate icon or fake zero. CPU warms up again. The next valid sample resumes the chart after a gap. |

For correctness, inject known cumulative counters before comparing live readings. Match observation intervals and definitions. Windows tools can use different CPU metrics. Test a flat line, a single spike, invalid deltas, a missing tick, high memory pressure, a reset and a sample exactly 60 seconds old.

## Report template

Copy for each configuration. Keep raw process names, hostnames, paths and usernames out of public reports.

| Revision / machine / mode | Valid samples | Private p95 / peak MiB | WS p95 MiB | Mean CPU | Scans | GDI / USER delta | Result |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Pending | — | — | — | — | — | — | — |

If a gate fails, attach reproduction steps and a comparison with the empty-window and sampler baselines. Publish measurements without adjusting the target after the run.
