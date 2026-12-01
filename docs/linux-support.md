# Linux support (work in progress)

Measured 2026-12-01 on Ubuntu 26.04 (x64) with LabVIEW 2026 Q3 Community 64-bit
(`/usr/local/natinst/LabVIEW-2026-64`), .NET SDK 8.0.428, Python 3.14 + Pillow 12.

## What works

- **The server builds and starts.** `dotnet build src/LabVIEWMCP/LabVIEWMCP.csproj` gives 0 warnings
  and 0 errors. Running the apphost `bin/<config>/net8.0/LabVIEWMCP` answers `initialize` and lists
  all 131 tools. The plugin's `platform-guard.sh` hook is what refuses Linux, not the server.
- **pylabview runs on the system interpreter.** The bundle's `python.exe` is a Windows build. On
  Linux and macOS, `PyLabview.Locate` takes `python3` from `PATH` (or `LABVIEWMCP_PYTHON`) and
  runs the same `app/` folder. `PyLabview.ApplyEnvironment` sets `PYTHONPATH=<bundle>/app` and
  `PYTHONNOUSERSITE=1`, which is what `python314._pth` pins on Windows.
- **LabVIEW is found.** `LabViewLocator.DiscoverLinux` reads `/usr/local/natinst/LabVIEW-<year>[-64]/labview`.
  The release comes from the folder name and the bitness from the ELF header. `resolve.py` does
  the same for the composer's `--labview-root` fallback and `labview_identity`.
- **`lvai_generate_vi` writes a correct VI.** An AIXML with a numeric control, `Greater?`,
  `Select` and a string indicator was composed in 2.4 s (`ok: true`, 5 032 bytes). A real
  LabVIEW 2026 then loaded it: no errors, and all 6 wires as authored (checked through VI
  Scripting, not through this server).

## What does not work yet

Every step that needs a **running** LabVIEW goes over ActiveX (`Infra/LabViewCom.cs`), which Linux
does not have:

- the post-generation steps `tidyConstants`, `cleanUpPanel`, `cleanUpDiagram` (layout reads the
  diagram live), `icon`, executability (`lvai_exec_state`), and diagram size
- running VIs (`lvai_run_vi_and_read_values`, `lvai_running_vi`), rendering, and opening panels
- NI's gRPC service, which is not installed on Linux (no `lvai` add-on)

`lvai_generate_vi` reports each of these as not done, and the VI itself is still written. A
possible route for a live engine on Linux is a LabVIEW-side TCP bridge that runs VI Scripting (see
https://github.com/KazimMammadli/labview-mcp-linux). Starting it with `labview -unattended`
avoids the "Run When Opened" prompt.

Also seen:

- `labviewContext.ini` reports `<install>/LabVIEW.ini`. On Linux the settings are in
  `~/natinst/.config/LabVIEW-<year>/labview.conf`.
- Running-instance matching (`Process.GetProcessesByName("LabVIEW")`) misses the Linux process
  `labviewcommunity`.

## Tests on Linux

`dotnet test tests/LabVIEWMCP.Tests --filter "Category!=Interactive"`:

| | Passed | Failed |
|---|---|---|
| `main` at e0cdeca | 4 273 | 457 |
| this branch | 4 497 | 238 |

No test that passes on `main` fails on this branch. The 238 that still fail also fail on `main`
under Linux: Windows paths, backslashes and `Program Files` in fixtures. The pre-push hook needs
PowerShell and an all-green suite, so it cannot pass on Linux until those are addressed.
