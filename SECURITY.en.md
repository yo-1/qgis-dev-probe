# Security Policy

> Japanese version: [SECURITY.md](SECURITY.md)

This project is a **development and verification tool**. It is not a plugin to keep installed in the QGIS you use for everyday GIS work; install it in a development / verification QGIS when you verify a plugin. It also creates an entry point for operating QGIS from outside, so it is not intended to be installed into a QGIS in a shared environment.

## Design guarantees and limits

- The socket binds to `127.0.0.1` only (any other address is rejected, even if configured).
- Every request requires a token (generated at each startup). The token is stored in `~/.qgis_dev_probe/endpoint.json` (0600 on POSIX).
- The default is `readonly` (observation only). GUI operations and Processing runs become available only after switching to `interactive`.
- `execute_code` is disabled by default, and its permission is not persisted (restarting QGIS turns it off again).
- The mode switch and the `execute_code` permission checkbox cannot be operated through the probe's own tools (`set_widget` / `click_widget`) either. Changes are limited to manual operation in the settings dialog (observing the state is possible); only a human hand can open the permission.
- **Position of the interactive mode**: in `interactive` mode, GUI operations and Processing runs are possible, so depending on the combination (opening the Python console, running processes that write files, and so on) it can come close to executing arbitrary code. Treat the switch to `interactive` as a decision that is effectively close to allowing code execution. The `execute_code` permission checkbox is a safeguard against misoperation and unintended execution; it is not the final boundary when an interactive client seriously intends to run code. The final boundary is the choice of mode and "who can operate that client".
- **About remote operation**: this plugin itself does not accept connections from outside. However, in a setup where an AI client on the same PC has a remote-operation feature (such as directing an agent on the PC from a smartphone app), QGIS can in effect be operated over the network. In that case, too, the effective boundary is "who can operate that client", so management of the client's account and devices is a prerequisite.
- **Limits**: another process running as the same OS user can operate it if it can read the token file. In addition, in a setup where an AI client can be operated remotely, anyone who can access that client's account (someone using a signed-in smartphone or the web version) can in effect operate QGIS. In other words, what matters is not the trustworthiness of the device itself, but the scope of "who can operate QGIS". Do not set this up on a shared PC used by unspecified people. Leaving a device signed in to the client's account where someone else can use it (a shared tablet, a public PC left signed in, and so on) also widens the set of people who can operate it. Also, do not use it in an environment where workplace rules or similar do not allow tools of this kind.
- **Limits**: `run_recipe` runs the Python in the configured folder as-is. Specify only folders you trust.

## Reporting a vulnerability

If the repository is public, enable GitHub's Private vulnerability reporting, and report there rather than in an Issue.

## Handling of the Bandit exception (B102)

The two `exec()` uses — `execute_code` (`qgis_side/handlers.py`) and recipe execution (`core/recipes.py`) — are placed intentionally, as core functions of this tool. The plugin's bundled `.bandit` skips B102, and the CI gate (`scripts/check_bandit_gate.py`) enforces "the permission is limited to these two files, one occurrence each" by exact matching on path elements (the same judgment for both Windows and Linux path forms). This exception was formally adopted by the project owner in the pre-submission audit for v0.1.4 on 2026-11-18. The raw report without skips is also kept as a CI artifact.
