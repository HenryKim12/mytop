# mytop — Custom Linux Process Monitor

A `top`/`htop` clone for educational deep-dives into OS primitives, manual memory management, and modern C++ systems programming.

## Build

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Debug -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
cmake --build build -j$(nproc)
./build/mytop
```

`CMAKE_EXPORT_COMPILE_COMMANDS=ON` is required — it keeps `clangd` in sync with the build tree.

## Tech Stack

| Layer | Choice |
|---|---|
| Language | C++20 |
| Build | CMake with `FetchContent` |
| TUI | FTXUI (fetched at configure time) |

## Architecture

Strict separation of concerns — UI and system parsing must never bleed into each other.

```
src/
  proc/        # /proc parsing: stat, meminfo, per-pid files
  sys/         # syscall wrappers: kill(), sysinfo()
  ui/          # FTXUI components only — no parsing logic here
  main.cpp     # wires everything together
```

## Key Data Sources

| File | Purpose |
|---|---|
| `/proc/[pid]/stat` | CPU times, state (R/S/D/Z/T), ppid, priority |
| `/proc/stat` | System-wide CPU ticks for delta calculation |
| `/proc/meminfo` | Total/free/available RAM |
| `/proc/[pid]/status` | Human-readable uid, threads, VmRSS |
| `/proc/[pid]/cmdline` | Full command line (null-delimited) |

## Coding Rules

- **Parsing:** Use `std::string_view` over `std::string` wherever possible to avoid heap allocations on hot `/proc` read paths.
- **Directory traversal:** Use `<filesystem>` (`std::filesystem::directory_iterator`) to enumerate `/proc` PIDs.
- **Signals:** Call `kill(pid, sig)` directly — do not wrap it in a library abstraction.
- **Smart pointers:** Use `std::unique_ptr`/`std::shared_ptr`; no raw `new`/`delete`.
- **File I/O:** Prefer reading into a stack-allocated `char` buffer and parsing in-place over constructing `std::string` from file contents. Minimize context switches per refresh cycle.
- **No comments explaining what code does** — identifiers should be self-documenting. Only comment non-obvious invariants or kernel quirks (e.g., jiffies conversion, zombie state handling).

## CPU % Calculation

```
delta_cpu  = (utime2 + stime2) - (utime1 + stime1)   // process ticks
delta_total = total_cpu_ticks2 - total_cpu_ticks1      // from /proc/stat cpu line
cpu% = (delta_cpu / delta_total) * num_cpus * 100
```

Snapshot `/proc/stat` and per-pid stat on each refresh interval; diff against the previous snapshot.

## Signal Handling

Send signals via `kill(pid, SIGTERM)` or `kill(pid, SIGKILL)`. Check `errno` for `ESRCH` (no such process) and `EPERM` (permission denied) and surface them in the UI status bar.

## Performance Constraints

The monitor itself must have negligible overhead:
- Re-use file descriptor reads where possible (open once per refresh, not once per field).
- Avoid `std::regex` on hot paths — use manual parsing with `std::string_view::find` and index arithmetic.
- Target < 0.1% CPU usage at a 1-second refresh interval on a typical workload.

## FTXUI Integration

FTXUI is pulled in via `FetchContent` at configure time — no system install needed. UI components live exclusively in `src/ui/`. The refresh loop drives FTXUI's `ScreenInteractive` with a fixed interval renderer; process data is passed as a plain struct, not shared state.
