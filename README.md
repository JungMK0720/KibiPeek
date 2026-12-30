# KibiPeek

A tiny, glanceable CPU and RAM monitor for Windows. Keep two numbers in sight while a build or render runs. Click once to see the last minute, available memory and the biggest processes.

**Design stage · Windows 11 x64 · MIT**

The native app has no release yet. All readings shown here are illustrative.

[한국어 기획안](docs/PLAN.ko.md) · [Performance protocol](docs/BENCHMARK.md) · [Interactive mockup](docs/preview.html) · [Implementation backlog](https://github.com/JungMK0720/KibiPeek/issues)

![Two examples of KibiPeek. The compact strip shows CPU 72% and RAM 94%. The expanded view shows 0.96 GiB available, the last minute and a process snapshot.](docs/preview.svg)

## Two views, one click apart

- **Keep an eye on the machine.** A movable, pinnable strip shows system CPU and physical memory use. A tray-only option keeps the desktop clear.
- **Catch a spike.** Inspect a rolling minute of CPU and memory, including peaks. History stays in a fixed memory buffer.
- **Find the cause.** Opening the detail panel takes a single process snapshot. Refresh to rank working sets again. The closed panel does no process enumeration.

## Try the design

Download the [repository ZIP](https://github.com/JungMK0720/KibiPeek/archive/refs/heads/main.zip), extract it and open `docs/preview.html` locally. Switch between idle, build and memory pressure. Select the strip to expand it, then press Escape to collapse it. The mockup uses synthetic values and makes no network requests. Its HTML and JavaScript are for design review only.

## Performance contract

The planned app uses C++20 and Win32, one native executable, a one-second default sample period and no background service. No account, network calls, telemetry or process control. The [measurement protocol](docs/BENCHMARK.md) defines the release gates.

| Compact mode, x64 Release | Target | Measured |
| --- | ---: | --- |
| Private bytes, p95 | ≤ 4 MiB | Pending |
| Working set, p95 | ≤ 10 MiB | Pending |
| Mean CPU, whole machine | ≤ 0.10% | Pending |
| Process scans with details closed | 0 | Pending |

## Contributing

Start with [the implementation sequence](docs/PLAN.ko.md#delivery) or an [open issue](https://github.com/JungMK0720/KibiPeek/issues). For performance work, include the build revision, OS, hardware, power mode, sampling interval and before/after measurements. Use synthetic process names in shared screenshots. Please keep unrelated changes in separate pull requests.

[MIT license](LICENSE)
