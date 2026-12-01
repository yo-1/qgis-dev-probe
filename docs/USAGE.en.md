# User Guide

> Japanese version: [USAGE.md](USAGE.md)

How to use the tool day to day, in an environment that has already been set up ([SETUP.en.md](SETUP.en.md)). The MCP server definition (`src/qgis_dev_probe_mcp/server.py`) is authoritative for tool arguments.

> This is a development and verification tool. The scope verified on a real machine is in [VERIFY.md](VERIFY.md) (in Japanese).

## 1. Basic flow

1. In QGIS, press "Start server" (the state becomes `RUNNING`).
2. In the client, run `ping` and confirm you are connected.
3. Observe (`list_windows` → `dump_widgets` → `screenshot` → `read_log`).
4. Only when you need to operate, switch the mode to `interactive` on the QGIS side.
5. When finished, return the mode to `readonly` and press "Stop server".

## 2. Modes and permissions

| Class | What you can do | Condition |
|---|---|---|
| observe | Read-only (windows, widgets, layers, logs, plugin list, etc.) | Always (`readonly`) |
| act | Input, clicks, running menu items, adding and removing layers, Processing runs, plugin reload, recipe execution | Mode `interactive` |
| exec | `execute_code` (running arbitrary Python) | `interactive` + the permission checkbox for this session |

Calls that do not meet the condition are rejected with `policy_denied`.

### How to allow `execute_code`

1. Switch the mode to `interactive`.
2. Check "Allow execute_code" in the dialog.
3. Uncheck it when you are done.

- This permission is **not saved**. Restarting QGIS turns it off again.
- It runs arbitrary Python as-is. Even for checks that only read, first consider whether the observe tools are enough.

### Restricting the operation targets (Window allowlist)

If you enter objectNames or titles, comma-separated, in the dialog's "Window allowlist", the operation tools are limited to those windows. Blank means no restriction. It can be edited only while the server is stopped.

## 3. Tool list

| Tool | Class | Purpose |
|---|---|---|
| `ping` | observe | Connection check (plugin version, mode, QGIS PID) |
| `get_info` | observe | QGIS / Python / Qt versions, profile, project, output destination |
| `list_windows` | observe | List of top-level windows (objectName, title, class, whether modal) |
| `dump_widgets` | observe | List of widgets inside a window |
| `list_actions` | observe | List of QActions in menus and toolbars |
| `screenshot` | observe | Image of the QGIS main window, a window, or a widget |
| `list_layers` / `inspect_layer` | observe | Layer list / fields, geometry, sample features, etc. |
| `list_algorithms` / `get_algorithm_params` | observe | Search Processing algorithms / parameter definitions |
| `list_plugins` | observe | Installed plugins, their versions, and whether they are enabled |
| `read_log` | observe | QGIS message log (since the probe started) |
| `list_recipes` | observe | List of recipes |
| `set_widget` | act | Put a value into a widget |
| `click_widget` | act | Press a button, checkbox, etc. |
| `trigger_action` | act | Run a QAction such as a menu item |
| `close_window` | act | Close a window |
| `add_layer` / `remove_layer` | act | Add a local layer / remove it from the project |
| `run_algorithm` | act | Run Processing synchronously (the QGIS window freezes while it runs) |
| `reload_plugin` | act | Reload another plugin (`qgis_dev_probe` itself is not allowed) |
| `run_recipe` | exec | Run a recipe (equivalent to running arbitrary code, so classed as exec) |
| `execute_code` | exec | Run arbitrary Python |
| `wait` | (MCP side only) | Wait for the given number of seconds (max 60) |

## 4. Tips

### Open the screen and check

`click_widget` and `trigger_action` are **deferred**: the response returns before the result appears. Opening a modal dialog does not block the response. Check one step at a time, in this order:

`trigger_action` → `wait` (1–2 seconds) → `list_windows` → `dump_widgets` → `screenshot` → `close_window`

Concrete examples are in [SCENARIOS.md](SCENARIOS.md) (in Japanese).

### Prefer objectName when specifying widgets

`set_widget` and `click_widget` prefer specification by objectName; the display text is a fallback. Widgets without a name cannot be targeted. Give the UI of the plugin under verification an `objectName` ([DESIGN.md](DESIGN.md), in Japanese).

### Notes on `set_widget`

- Disabled, hidden, or read-only widgets are refused.
- A combo box can be selected by display name or by internal value. A non-existent item produces an error listing the candidates.
- A value that is only digits (such as `4`) also goes into a text input.
- If you changed values in a settings dialog to check them, always close it with "Cancel" at the end (do not save).

### Do not save or write out changes

Pressing an OK button can involve saving or writing. If the target under verification writes to a GeoPackage or similar, set the output destination to a disposable file in advance, and get the user's permission before pressing it.

### Long processing

`run_algorithm` and `run_recipe` accept `timeout_s` (default 600 seconds). The QGIS window freezes while they run.

## 5. Recipes (reusing verification procedures)

A recipe is a Python file with `def run(ctx, args)`. Procedures specific to the plugin under verification are kept in that plugin's repository.

```python
"""The first line is the description shown in list_recipes."""


def run(ctx, args):
    info = ctx.call("get_info")          # call another tool
    ctx.log(f"QGIS {info['qgis_version']}")
    return {"ok": True}                    # return a JSON-able value
```

- `ctx` has `iface`, `project`, `call(tool, **kwargs)`, and `log(msg)`.
- Execution is **synchronous**. Procedures that open a screen and wait for the result (deferred execution) do not belong in a recipe; the client advances them one step at a time.
- The source is re-read on every run, so edits take effect immediately.
- File names may contain only alphanumerics, `_`, and `-`. The folder is specified in the dialog's "Recipe dir" (only while stopped).
- Specify **only folders you trust**.

Bundled examples (`recipes_example`):

| Recipe | Purpose |
|---|---|
| `smoke_test` | Connection check (get versions, create a grid) |
| `check_plugin_entrypoints` | Whether the plugin is enabled and has an entry point (menu item) |
| `check_plugin_metadata` | Check the required items of the plugin's `metadata.txt`. Run after replacing the ZIP, before restarting |
| `check_dialog_widgets` | Whether an open dialog has the required objectNames and they are enabled |
| `reload_and_check` | Reload the plugin and return the warnings and above that appeared in the QGIS log meanwhile |
| `example_open_layer_and_buffer` | Example: add a vector layer and run `native:buffer` |

## 6. When you have updated the plugin under verification

1. If you replaced the ZIP, run `check_plugin_metadata` before restarting.
2. If you changed only code, reload with `reload_plugin` (no need to restart QGIS).
3. Right after a reload, the number of QActions has not settled. Wait 2 seconds, then check with `list_actions`.

## 7. When you are done

- Return the mode to `readonly` and uncheck `execute_code`.
- Press "Stop server".
- Check with `list_windows` that no dialog is left open.

## 8. Known limitations

- Untested: Codex, other QGIS versions, other OSes, other HiDPI environments ([VERIFY.md](VERIFY.md), in Japanese).
- How `screenshot` images are displayed may differ by client. The file path is also returned as text.
- `run_algorithm` runs synchronously; the QGIS window freezes while it runs. Asynchronous Processing is out of scope.
- Simultaneous control of multiple QGIS instances and remote connections are out of scope.
