Errors a missing or wrong prerequisite gives, and their fixes. For errors from `mw_check.py` itself, see [Static checks](Static-Checks).

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `mw_check.py` starts.** The Python is older than 3.9. Install a newer one.
- **`No such file or directory` for `mw_check.py`.** Give the full path to the script inside the plugin folder, or `cd` to that folder first.

## Node

- **`'node' is not recognized`** or **`node: command not found`**. Node is missing or not on the PATH. See [Install Node.js](Install-Node), then open a new terminal.
- **`npm ci` warns `EBADENGINE` and asks for node `>=24`.** The Node is older than 24. Install the current LTS ([Install Node.js](Install-Node)).

## The dedicated server (BDS)

- **`bds_run.py` says the server is missing.** Nothing is downloaded without your yes. Run it with `--download` once you accept the Minecraft EULA; see [Live server tests](Live-Server-Tests#getting-bds-once-with-your-yes).
- **No server build for macOS.** Mojang ships it for Windows and Linux x64 only. Use a Linux VM or container.
