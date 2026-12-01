# Setup Manual

> Japanese version: [SETUP.md](SETUP.md)

Steps for someone installing this for the first time, from **install → start → connection check**. For how to use the tools, see [USAGE.en.md](USAGE.en.md).

> This is a development and verification tool. It is not a plugin to keep installed in the QGIS you use for everyday GIS work; install it only in a development / verification QGIS and profile, when you verify ([SECURITY.en.md](../SECURITY.en.md)).
> Environment verified on a real machine: Windows 11 / QGIS 3.44.13 / Claude Desktop, Claude Code, and Codex desktop (step 2 on Windows was checked with Python 3.10.2, step 2 on Linux with Python 3.12.3). Other QGIS versions and macOS are **untested** ([VERIFY.md](VERIFY.md), in Japanese).

## 0. Conventions of this document (read this first)

### 0-1. Which folder you run commands in

Commands run **in the folder you run them from (where you are now)**. If the place is wrong, a relative path such as `.\.venv\Scripts\python.exe` will not be found, and you get "The term '...' is not recognized as the name of a cmdlet, function, script file, or operable program".

- As a rule, the commands in this document **start by fixing the location with `Set-Location` (in Bash, `cd`) on the first line.** Copy each block from the top and run it as-is.
- You can check where you are with `Get-Location` (in Bash, `pwd`). The `...` in the PowerShell prompt `PS C:\Users\...>` is also where you are.
- `.\` means "the folder you are in now", and `$HOME` means "your home folder (`C:\Users\<user name>`)".
- When you open a new PowerShell, the location returns to your home. In a different window, always start again from `Set-Location`.

### 0-2. Two kinds of folders

| Which folder | Location in this document | How it is decided |
|---|---|---|
| The repository clone (source, `.venv`, `dist`, etc.) | Windows: `C:\Users\<user name>\Documents\qgis-dev-probe` (= `$HOME\Documents\qgis-dev-probe`)<br>Linux / macOS: `$HOME/qgis-dev-probe` | **You decide.** This document is written assuming the locations above. If you put it somewhere else, read `$HOME\Documents\qgis-dev-probe` in the document as that place |
| Connection information (`endpoint.json`) | `C:\Users\<user name>\.qgis_dev_probe` | **Fixed.** The plugin creates it automatically, directly under the user's home. It is a different place from the clone destination |

`git clone` creates a `qgis-dev-probe` folder under the folder you run it in. If a folder with the same name already exists, it fails.

### 0-3. What you need

| Component | Where it goes | How to get it |
|---|---|---|
| QGIS plugin `qgis_dev_probe` | QGIS | The official plugin repository (step 1). For development, a ZIP is also fine |
| MCP server `qgis-dev-probe-mcp` | The PC that runs the AI client | Clone this repository and `pip install -e .` |

```
AI client ─stdio→ qgis-dev-probe-mcp (Python) ─localhost→ the qgis_dev_probe plugin inside QGIS
```

Run QGIS and the AI client on the **same PC, as the same OS user** (so they can share the connection information file).

## 1. Before you start

Run the following in PowerShell 7 (the location does not matter).

```powershell
git --version
gh --version
py -3 --version        # must show Python 3.10 or later
python --version       # must show a version. If it shows only "Python", it is the Microsoft Store alias (see the note below)
```

- QGIS 3.44. The `metadata.txt` also sets qgisMinimumVersion to 3.44. Other versions are untested.
- Python 3.10 or later (for the MCP server. Separate from the Python built into QGIS).
- **Windows note:** if `python` points to `...\WindowsApps\python.exe`, it is the Microsoft Store prompt (app execution alias), not the real thing. This document uses `py -3`. If `py -3 --version` does not work either, install Python from python.org.
- `mcp>=2.3,<3` (installed by `pip install -e .`. Incompatible with the v1 series' `FastMCP`).
- Supported clients: anything that can launch an MCP server over stdio (Claude Desktop, Claude Code, Codex desktop). Which AI in which form can be used is summarized at the top of [CLIENTS.en.md](CLIENTS.en.md). **The browser versions and smartphone apps of Claude / ChatGPT are out of scope.**
- The repository is public, so `git clone` needs no GitHub authentication.

## 2. Step 1: Install the QGIS plugin

Normally, install it from the QGIS official plugin repository (no ZIP needed).

1. In QGIS: Plugins → Manage and Install Plugins → on the "All" tab, search for `QGIS Dev Probe` and press "Install Plugin" (from 0.1.3 on it is not an experimental plugin, so the "Show also experimental plugins" setting is not needed. If you install 0.1.2 or earlier, enable that setting).
2. Under "Installed", check that `QGIS Dev Probe（開発用・AI実機検証ブリッジ）` is checked (the name in the plugin manager list includes "Bridge", while the menu name in step 3 does not; both are the correct forms).

To install from a ZIP (for development / alternative): build the ZIP from the source (below), or download `qgis_dev_probe-<version>.zip` from [Releases](https://github.com/yo-1/qgis-dev-probe/releases). The Releases version can lag behind the official repository. If you cannot get it in the browser, you can also fetch it by command (this creates a `release-check` folder under `Downloads` and saves it there).

```powershell
# PowerShell 7 / the location does not matter (the destination is an absolute path)
New-Item -ItemType Directory -Force "$HOME\Downloads\release-check" | Out-Null
gh release download v0.1.0 --repo yo-1/qgis-dev-probe --pattern "*.zip" --dir "$HOME\Downloads\release-check" --clobber
Get-ChildItem "$HOME\Downloads\release-check" | Select-Object Name, Length
```

If you use a ZIP, specify it in the plugin manager's "Install from ZIP". After installing, check under "Installed" as with the official repository.

To build the ZIP from source (for developers; run after cloning the repository in step 2):

```powershell
# PowerShell 7
Set-Location $HOME\Documents\qgis-dev-probe
Get-Location                                              # must be ...\Documents\qgis-dev-probe
.\.venv\Scripts\python.exe scripts/package_plugin.py      # creates dist\qgis_dev_probe-<version>.zip
```

```bash
# Bash (Linux / macOS)
cd "$HOME/qgis-dev-probe"
pwd                                                       # must be .../qgis-dev-probe
./.venv/bin/python scripts/package_plugin.py              # creates dist/qgis_dev_probe-<version>.zip
```

## 3. Step 2: Install the MCP server

Windows (PowerShell 7). **Run from the top, in order, as-is.**

```powershell
# PowerShell 7
Set-Location $HOME\Documents                 # the parent folder of the clone destination. The qgis-dev-probe folder is created under this
git clone https://github.com/yo-1/qgis-dev-probe.git
Set-Location $HOME\Documents\qgis-dev-probe
Get-Location                                 # must be C:\Users\<user name>\Documents\qgis-dev-probe

py -3 -m venv .venv                          # python is the Store alias, so use py -3
Test-Path .\.venv\Scripts\python.exe         # must be True. If False, stop here and see Troubleshooting
.\.venv\Scripts\python.exe -m pip install --upgrade pip   # update only the pip inside the virtual environment (with an old pip, the next line fails)
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\python.exe -c "import qgis_dev_probe_mcp as m; print(m.__version__)"   # shows the installed version (e.g. 0.1.2)
```

Linux / macOS (Bash). Verified on a real machine on Linux (Ubuntu 24.04 / Python 3.12.3).

```bash
# Bash
cd "$HOME"                                   # the parent folder of the clone destination. The qgis-dev-probe folder is created under this
git clone https://github.com/yo-1/qgis-dev-probe.git
cd "$HOME/qgis-dev-probe"
pwd                                          # must be .../qgis-dev-probe

python3 -m venv .venv
./.venv/bin/python -m pip install --upgrade pip
./.venv/bin/python -m pip install -e .
./.venv/bin/python -c "import qgis_dev_probe_mcp as m; print(m.__version__)"   # shows the installed version (e.g. 0.1.2)
```

- Signs of success: `Successfully installed ... qgis-dev-probe-<version>`, and the version number shown at the end matches. **If you see `Defaulting to user installation`, it was installed outside the virtual environment** (the `.venv` was not created). See Troubleshooting.
- If `git clone` fails with `could not read Username`, complete the GitHub authentication in "Before you start" and run it again. If it says `destination path ... already exists`, a folder with the same name already exists.
- Do not activate the virtual environment; call `.venv`'s `python.exe` directly. Since you do not use `Activate.ps1`, the PowerShell execution policy does not affect you.
- The path of the virtual environment's Python is used when registering with the client (step 4). You can show the absolute path with the next command.

```powershell
# PowerShell 7
(Resolve-Path "$HOME\Documents\qgis-dev-probe\.venv\Scripts\python.exe").Path
```

## 4. Step 3: Start the server (QGIS side)

1. QGIS menu: Plugins → `QGIS Dev Probe（開発用・AI実機検証）` → `QGIS Dev Probe 設定...`
2. Press "Start server" in the dialog.
3. Success is when the state becomes `RUNNING  127.0.0.1:<port>`.
4. Switch the mode to `interactive` only when you use the operation tools (input, clicks, Processing runs, etc.). Normally keep it `readonly`.

- The default is **stopped**. Restarting QGIS does not start the server automatically.
- If you do not want to press it manually at every startup, set the environment variable `QGIS_DEV_PROBE_AUTOSTART=1` before starting QGIS.
- The connection information (port and token) is written to `C:\Users\<user name>\.qgis_dev_probe\endpoint.json` (on Linux / macOS, `~/.qgis_dev_probe/endpoint.json`). This is a different place from the clone folder. **Do not show the token to anyone.**

## 5. Step 4: Register the MCP server in the client

Details and examples are in [CLIENTS.en.md](CLIENTS.en.md). Only the essentials are shown here. For registration, use the **absolute path** shown in step 2.

**Claude Desktop** — add it to `mcpServers` in `claude_desktop_config.json`, then **quit Claude Desktop completely** and start it again. Inside JSON, double each `\` as `\\`.

```json
{
  "mcpServers": {
    "qgis-dev-probe": {
      "command": "C:\\Users\\<user name>\\Documents\\qgis-dev-probe\\.venv\\Scripts\\python.exe",
      "args": ["-m", "qgis_dev_probe_mcp.server"]
    }
  }
}
```

**Claude Code**

```powershell
# PowerShell 7
Set-Location $HOME\Documents\qgis-dev-probe      # claude mcp add registers only for the folder you run it in (see CLIENTS.en.md)
claude mcp add qgis-dev-probe -- "$HOME\Documents\qgis-dev-probe\.venv\Scripts\python.exe" -m qgis_dev_probe_mcp.server
claude mcp list     # registration succeeded if qgis-dev-probe is Connected
```

**Codex (the ChatGPT desktop app)** — the screen procedure, with screenshots, is in [CLIENTS.en.md](CLIENTS.en.md) (verified on a real machine up to `ping` / `get_info`. The CLI and IDE extension are untested).

## 6. Step 5: Check the connection

Ask the client as follows.

1. "Run `ping` of qgis-dev-probe" (if the server is not started on the QGIS side, you get `[not_running]`) → if the plugin version, mode, and QGIS PID are returned, the connection succeeded.
2. "Run `smoke_test` with `run_recipe`" → if you have set the recipe folder below, this checks the whole flow up to getting the QGIS version and running Processing (creating a grid on a temporary layer). It does not change the project.

### The recipe folder (optional)

To use `run_recipe`, specify a folder containing recipes (`.py`) in the "Recipe dir" of the QGIS Dev Probe dialog. The bundled examples are the repository's `recipes_example` (`C:\Users\<user name>\Documents\qgis-dev-probe\recipes_example`). Recipes are classed as exec, being equivalent to running arbitrary code, and like `execute_code` they require enabling "Allow code execution" in the dialog (it turns off again on restart).

- It can be set **only while the server is stopped**. Press "Stop server" once, enter the folder, and press "Start server" again.
- Specify **only folders you trust**. A recipe runs Python as-is.

## 7. Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| `The term '.\.venv\Scripts\python.exe' is not recognized as the name of a cmdlet, function, script file, or operable program` | **You are in a different folder** (`.\` is the folder you are in now; you are running where there is no `.venv`). Or the `.venv` has not been created | Check the location with `Get-Location` and move with `Set-Location $HOME\Documents\qgis-dev-probe`. If `Test-Path .\.venv\Scripts\python.exe` is `False`, see "`python -m venv` shows only `Python`" below |
| Returns `[not_running]` | The server is not started, or there is no `endpoint.json` | Do step 3. After restarting QGIS, start it again each time |
| `[auth_failed]` | A stale token. QGIS was restarted, or it is running as a different user or a different home | Call again without going through the client (it re-reads `endpoint.json` every time). If that does not solve it, check that QGIS and the client are the same OS user. If the homes differ, set `QGIS_DEV_PROBE_HOME` on both |
| `[policy_denied]` | The mode is `readonly`, or `execute_code` is not allowed | Switch the mode to `interactive` in the dialog. Allow `execute_code` by the procedure in [USAGE.en.md](USAGE.en.md) |
| The tools do not increase / stay old | The MCP server process is still running old code | Quit the client completely and restart it |
| `claude mcp list` does not become Connected | The Python path is wrong, or `pip install -e .` was run in a different environment | Check that you are using the absolute path shown in step 2. Check that `-c "import qgis_dev_probe_mcp"` passes with the registered Python |
| A Claude Code call returns `Login expired` | Claude Code's login has expired (unrelated to this tool) | Run `/login` in Claude Code |
| `pip install -e .` fails with `File "setup.py" or "setup.cfg" not found ... editable mode currently requires a setuptools-based build` | The virtual environment's `pip` is old (below 21.3). The pip bundled with Python 3.10.2's `venv` is 21.2.4 and cannot install a `pyproject.toml`-only project as editable (confirmed on a real Windows machine) | Run `.\.venv\Scripts\python.exe -m pip install --upgrade pip`, then `pip install -e .` again |
| `python -m venv .venv` shows only `Python`. The `.venv` is not created | `python` is the Microsoft Store alias, not a real Python | This applies if `Get-Command python` is under `WindowsApps`. If `py -3 --version` works, use `py -3 -m venv .venv`. If not, install Python 3.10 or later from python.org or similar. Do not run `pip install -e .` until the `.venv` exists (if `pip` shows `Defaulting to user installation`, it is installing outside the virtual environment) |
| `git clone` returns `destination path ... already exists and is not an empty directory` | A folder with the same name exists at that place | Clone under a different name (`git clone <URL> <folder name>`), or use the existing folder (after checking its contents) |
| The plugin does not appear in the list | Old versions (0.1.2 and earlier) were experimental plugins and hidden. From 0.1.3 on, it is often a stale list or a typo in the search term | For 0.1.2 and earlier, show experimental plugins in the settings. For 0.1.3 and later, reopen the plugin manager to refresh the list and review the search term |
| The plugin becomes disabled after a restart | A missing required item in `metadata.txt`, etc. (an actual case with a plugin this tool was verifying) | Check the error in QGIS's startup log (Log Messages → Plugins) |
| It times out | The main thread is blocked (long processing, waiting on a modal, etc.) | Specify `timeout_s` for long processing. If `details.started` is false, it timed out before the processing began |

The list of error codes is in [PROTOCOL.md](PROTOCOL.md) (in Japanese).

## 8. Updating and removing

Update in the following order.

```powershell
# PowerShell 7 / updating the MCP server
Set-Location $HOME\Documents\qgis-dev-probe
git pull --ff-only
.\.venv\Scripts\python.exe -m pip install -e .
```

- **Updating the plugin:** install the new ZIP the same way as in step 1 (overwrite). Then restart QGIS.
- **Updating the MCP server:** run the commands above and **restart the client completely**.
- **Removing:** uninstall in QGIS's plugin manager, and remove the registration with `claude mcp remove qgis-dev-probe` (for Claude Code) or by deleting the relevant entry in the configuration file. Delete the `.qgis_dev_probe` folder and the clone folder manually if you no longer need them (check their contents before deleting).
