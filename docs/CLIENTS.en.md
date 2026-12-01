# Client Configuration

> Japanese version: [CLIENTS.md](CLIENTS.md)

Common: the MCP server is `python -m qgis_dev_probe_mcp.server` (after `pip install -e .`, `qgis-dev-probe-mcp` also works).
The connection destination is obtained automatically from `endpoint.json`, so **no token is needed in the client configuration**. Run QGIS as the same OS user (if the home differs, set `QGIS_DEV_PROBE_HOME` on both sides).

> Claude Desktop, Claude Code, and Codex (inside the ChatGPT desktop app) have been confirmed to connect on a real machine. The confirmed scope is written in each section. The Codex CLI and IDE extension are **untested**.

## Which AI, in which form, can use it (read this first)

There is one main principle: **the AI client must be able to launch a local command (a stdio MCP server) on the same PC as QGIS.** This tool's connection destination is only that PC's localhost, so no AI can reach it from a form that runs in a browser or in the cloud.

### Claude

| Form | Usable? | Where to configure |
|---|---|---|
| Claude Desktop (desktop app) | **Usable** (verified on a real machine) | `claude_desktop_config.json`, opened from the app's "Settings → Developer → Edit Config" (below) |
| Claude Code (desktop app and CLI) | **Usable** (verified on a real machine) | Register with the `claude mcp add` command (below). The setting is saved in the user-side configuration file |
| Claude in the browser (claude.ai) | **Not usable** | Custom connectors are for remote (HTTPS) MCP servers only, and cannot connect to your PC's localhost |
| Claude smartphone app | **Not usable** | Same as above. A smartphone can be an "entry point for operating the PC remotely", but the actual connection is the client on the PC side |

- Neither in the desktop app nor in the browser version does **the chat itself (the conversation with the AI) have any MCP settings**. The answer to the question "does it work with AI, or does it have to be Code?" is this: what matters is not the kind of conversation, but **a client that can launch the MCP server locally** — that is the Desktop app and Code.
- Location of the Claude Desktop configuration file: on Windows, `%APPDATA%\Claude\claude_desktop_config.json`; on macOS, `~/Library/Application Support/Claude/claude_desktop_config.json`. From the screen, open it via "Settings → Developer → Edit Config". After editing, **quit the app completely** and start it again (just closing the window can leave it resident).
- Claude Code registration is per-folder (local) by default. Add `-s user` to use it in any folder.

### GPT

| Form | Usable? | Where to configure |
|---|---|---|
| **Codex** inside the ChatGPT desktop app | **Usable** (verified on a real machine) | The app's "Settings → Integrations → Plugins → MCP tab → Add" (procedure A below), or the configuration file `config.toml` (B below) |
| Codex CLI / IDE extension | The configuration file is shared (below). Registration with this tool itself is untested | `C:\Users\<user name>\.codex\config.toml` (on macOS / Linux, `~/.codex/config.toml`) |
| ChatGPT's regular chat (Chat) | **Not usable** | Connectors are for remote MCP servers only, and cannot launch local commands |
| ChatGPT's Work (work mode) | **Not usable** | The execution environment is on the cloud side, so it cannot reach this PC's QGIS |

- On the GPT side, what you use is **neither Chat nor Work, but Codex**. Codex is not a "chat extra"; it is an agent that resides on the PC as a desktop environment. Its prerequisites are therefore also on the PC side (the agent environment in the app settings is "Windows native", and the PC is running and signed in while you work).
- The Codex configuration is **shared as the same `config.toml`** by the desktop app, the CLI, and the IDE extension. Registering from the screen or writing the file has the same effect.

### About operating from a smartphone or away from home

The browser version and the smartphone app themselves cannot connect to this tool, but if you **operate the client on the PC remotely**, you can use it from away from home. For example, the Codex desktop has a way of directing the agent on the PC from a smartphone app. In that case, the actual connection is still the client on the PC, and the localhost connection stays closed inside the PC. This also differs from operating while watching the desktop through screen sharing (Chrome Remote Desktop, etc.): on the PC side the AI performs the operations, and the person gives instructions and confirmations from their hand. For details and cautions, see "Notes on use" in the README and SECURITY.en.md.

### Common prerequisites

Whichever client you use, the following four must all be in place.

1. QGIS and the AI client are running on the **same PC, as the same OS user** (to share the connection information file `endpoint.json`)
2. Step 2 of [SETUP.en.md](SETUP.en.md) is done (the Python virtual environment containing the MCP server. Write the **absolute path** of its `python.exe` in the client configuration)
3. QGIS is running and the Dev Probe server is "RUNNING"
4. After changing a client's settings, **restart the client completely** (the MCP server is loaded when the client starts)

## Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "qgis-dev-probe": {
      "command": "C:\\path\\to\\repo\\.venv\\Scripts\\python.exe",
      "args": ["-m", "qgis_dev_probe_mcp.server"]
    }
  }
}
```

## Claude Code

```powershell
claude mcp add qgis-dev-probe -- C:\path\to\repo\.venv\Scripts\python.exe -m qgis_dev_probe_mcp.server
```
(`claude mcp add` registers for the folder you run it in (local). Add `-s user` to use it in any folder. Check the syntax with `claude mcp add --help`.)

Verified: with Claude Code v2.1.310, `claude mcp list` showed Connected, and tool calls succeeded. If a call returns `Login expired`, run `/login` in Claude Code (unrelated to this tool).

## Codex (OpenAI)

Codex **shares the same configuration file (`C:\Users\<user name>\.codex\config.toml`)** across the ChatGPT desktop app, the Codex CLI, and the IDE extension (as stated in the official documentation. We infer that what you register from the screen is written to this file, but the file's contents are unconfirmed). You may register from any entry point.

### A. Registering from the ChatGPT desktop app (verified on a real machine)

Environment verified: Windows 11, the ChatGPT desktop app (the agent environment in settings set to "Windows native"), QGIS 3.44.13, qgis-dev-probe 0.1.0. Screen names are as of 2026-10-24 and may change with app updates.

**What you need beforehand**

- Step 2 of [SETUP.en.md](SETUP.en.md) is done (the `.venv` exists and you know the **absolute path** of `python.exe`).
- Command to check the absolute path (PowerShell 7):

```powershell
Set-Location $HOME
(Resolve-Path "$HOME\Documents\qgis-dev-probe\.venv\Scripts\python.exe").Path
```

**Procedure**

1. Open the app's "Settings" and choose "Plugins" under "Integrations" in the left menu. The "MCP servers" item found in the official documentation was not found on this screen. "Connections" (an item under Coding) is a setting for operating this PC from another device such as a smartphone, and is **unrelated to MCP**.
2. Open the "MCP" tab at the top, press "Add" at the top right, and choose "Add an MCP server" at the very bottom.

![Add menu](images/codex-1-add-menu.png)

3. On the "Connect to a custom MCP" screen, enter the following and press "Save".

| Item | Value to enter |
|---|---|
| Name | `qgis-dev-probe` |
| Type | `STDIO` (leave as is) |
| Startup command | The absolute path of `python.exe` you checked under "What you need beforehand" |
| Argument 1 | `-m` |
| Argument 2 | `qgis_dev_probe_mcp.server` |
| Environment variables, environment variable passthrough, working directory | Leave empty |

- For the arguments, add fields with "+ Add argument" and enter **one per field**. Do not put `-m qgis_dev_probe_mcp.server` together in one field. If you save with an argument field left empty, only `python.exe` starts and it cannot connect.
- Do not enter a token. The connection destination is obtained automatically from `endpoint.json`.

![Input example](images/codex-2-form.png)

4. When saved, `qgis-dev-probe` is added to "Servers" on the "MCP" tab, and the switch on the right turns blue (enabled). **Registration is complete** at this point, but whether it connects to QGIS is checked in the connection check below.

![List after registration](images/codex-3-registered.png)

**Connection check**

Prerequisite: QGIS is running and the QGIS Dev Probe dialog state is "RUNNING" (step 3 of [SETUP.en.md](SETUP.en.md)).

Send the following sentence in the Codex input field. If asked for permission to run, allow it (these two only read the state of QGIS and change nothing).

```
Run ping and get_info of qgis-dev-probe, and show me the results as they are.
```

On success, `ping` returns `"pong": true`, and `get_info`'s `profile_dir` shows the profile name of the connected QGIS.

![Codex execution result](images/codex-4-result.png)

**Scope confirmed, and scope not confirmed**

| Item | State |
|---|---|
| Registration (the screen procedure above) and calling `ping` / `get_info` | Confirmed (2026-10-24). Claude and Codex could connect to the same QGIS (same `pid`) at the same time |
| First execution time | Took about 22 seconds. Whether this was waiting for the MCP server to start or processing on the Codex side is **unknown** |
| Whether a `screenshot` image is displayed on the Codex screen | **Unconfirmed** |
| Operation in `interactive` mode, and timeouts of `run_algorithm` (long processing) | **Unconfirmed** |
| Connection from the Codex CLI (`codex mcp add`) and the IDE extension | **Unconfirmed** |
| What is actually written to the configuration file `config.toml` | **Unconfirmed** ("B" below is an example assembled from the official documentation) |

**When it does not work**

| Symptom | What to check |
|---|---|
| `qgis-dev-probe` is in the list but calls error | QGIS is not running, or the dialog is "Stopped". Start it and press "Start server" |
| "Failed to start", "Timeout" | Whether the arguments are split into two fields, and whether the `python.exe` path is correct. If startup is slow, extend `startup_timeout_sec` below (the official default is 10 seconds) |
| `[not_running]` | The server is stopped. Step 3 of SETUP.en.md |

### B. Writing the configuration file directly / registering via CLI (**untested**)

This is an example assembled from the official documentation. Take a backup before editing the configuration file.

```powershell
# PowerShell 7 (nothing happens if the file does not exist)
Set-Location $HOME
Copy-Item $HOME\.codex\config.toml $HOME\.codex\config.toml.bak -ErrorAction SilentlyContinue
```

```toml
[mcp_servers.qgis-dev-probe]
command = "C:\\Users\\<user name>\\Documents\\qgis-dev-probe\\.venv\\Scripts\\python.exe"
args = ["-m", "qgis_dev_probe_mcp.server"]
startup_timeout_sec = 30
```

- Inside a TOML string, double each `\` as `\\`.
- Add `startup_timeout_sec` (default 10 seconds) only when startup is slow and fails.
- For the CLI: `codex mcp add qgis-dev-probe -- <absolute path of python.exe> -m qgis_dev_probe_mcp.server` (the format may differ by version, so check `codex mcp --help` first).
- To undo, restore the backup: `Copy-Item $HOME\.codex\config.toml.bak $HOME\.codex\config.toml -Force`

### Safety notes

- The Codex settings screen has a "full access" option that can run commands on the PC without approval. This is a **different setting** from the qgis-dev-probe mode (default `readonly`). If you keep the probe in `readonly`, the state of QGIS cannot be changed through the probe, but Codex's own authority cannot be restricted by the probe.
- The screenshots above show the user name and paths used for verification. Read them as your own environment's values.

## Feature differences and constraints

| Item | Claude Desktop / Code / Codex | ChatGPT Web / app |
|---|---|---|
| Usable? | Can launch locally over stdio | **No** (remote HTTPS only. This tool is localhost-only by design and is not designed to be published) |
| Display of `screenshot` images | May differ by client (**unconfirmed**). The file path is always returned as text as well | - |
| Long `run_algorithm` | Depends on the client's tool-call timeout (**unconfirmed**). Specify `timeout_s` | - |
