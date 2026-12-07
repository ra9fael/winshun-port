# ra9fael.port — WinShun port usage plugin

`port 8080` identifies the processes using a port and lets you terminate one after confirmation. `port java` works in the other direction and lists every port held by a process. The plugin uses the structured Windows `iphlpapi` and process APIs; it does not parse `netstat` text, use the network, or persist data.

Chinese documentation: [README.md](README.md)

## Demo

![Port usage query and process actions](https://github.com/user-attachments/assets/c862a1a5-371c-46f4-b989-33caaaf98629)

## Installation and requirements

- Windows 10/11.
- WinShun 0.22.0 or newer.
- This is a community native package (`port.exe`); the plugin library marks it as `unreviewed-native`.
- The first enable requires confirmation for `processes`, `clipboard:write`, and `elevated`.
- The plugin starts lazily when `port` or 端口 is entered for the first time.

## Usage

Enter `port` in the WinShun search box:

| Input | Effect |
|---|---|
| `port` / 端口 | List all listening endpoints: TCP `LISTEN` and bound UDP, sorted by port |
| `port 8080` | Find TCP/UDP and IPv4/IPv6 entries for local port 8080 |
| `port :8080` | Same as `port 8080`, with the colon form accepted |
| `port java` | Case-insensitive substring match on process names and list that process's ports |

Empty queries show at most `maxRows` rows. When “Show established connections” is enabled, a port query also includes `ESTABLISHED` connections whose remote port matches.

![Port query results](docs/assets/result-rows.svg)

### Row shortcuts

- `Enter`: terminate the selected process.
- `Ctrl+Enter`: terminate the selected process and its child processes.
- `Shift+Enter`: read and copy the command line.

Terminating a process is destructive. The first `Enter` or `Ctrl+Enter` only arms the row and renders it as a red confirmation row; the same shortcut a second time executes the action. Changing the query or losing the process clears the armed state.

### Action menu

Open the context menu to:

- Copy the PID, executable path, a `netstat`-style row, or the parent process chain.
- Open the executable's containing folder.
- Reveal the executable in Explorer.
- Terminate the process as administrator through UAC.

System-owned listeners such as PID 4 do not expose the ordinary terminate action; they only offer the administrator path. Terminating a process affects every port held by that process. The row's “same process owns N ports” text is a reminder of this.

![Action menu](docs/assets/actions-menu.svg)

![Two-step confirmation](docs/assets/confirm-row.svg)

## Reading the results

- The title shows the protocol, local address, and port, for example `TCP 127.0.0.1:8080`; IPv6 uses the `[::]:8080` form.
- Established connections show the local endpoint and the remote endpoint.
- The subtitle contains the process name, PID, state, path, and number of ports held by the process. The path is omitted when Windows denies access.
- The marker color distinguishes TCP, UDP, and system-owned entries.
- A TCP entry without a remote endpoint is treated as a listener. Some of these bound sockets are hidden by `netstat` and still appear here.

## Settings

| Setting | Default | Meaning |
|---|---:|---|
| `showEstablished` | On | Include `ESTABLISHED` connections matched by remote port |
| `showSystem` | On | Show system-owned listeners such as PID 4 that have no visible process information |
| `maxRows` | 30 | Maximum rows for an empty query, from 10 to 200 |

## Permissions and data

- `processes`: enumerate processes and network endpoints, and terminate a process after an explicit user action.
- `clipboard:write`: copy command lines, PIDs, paths, rows, and parent chains.
- `elevated`: use the host's administrator permission for the “terminate as administrator” action.

The plugin does not request `ui` or `network`, does not parse shell network commands, and does not write to the data directory. Opening folders and revealing files use the host's open effects.

When ordinary termination fails, the plugin suggests the administrator action. System processes and processes owned by another user may only be terminable through UAC. If the executable path cannot be read, the plugin omits it instead of inventing a path and keeps the rest of the result.

## Building

CMake, Ninja, and a C++17 compiler are required:

```powershell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build -C Release
```

The `port.exe` artifact is placed in the repository root beside `plugin.json`. The plugin is pure Win32 + CRT and has no Qt dependency.

## Documentation and verification

- [User guide](docs/guide.md): installation, query syntax, actions, and FAQ.
- [Developer documentation](docs/develop.md): architecture, protocol, data sources, known issues, and extension guide.
- [Feature specification](docs/spec.md)
- [Test specification](docs/tests.md)
- [Release and installation](docs/release.md)

Current version: **v0.1.2**. Protocol round-trips, cross-checks against the system socket tables, and unit tests are complete; use [docs/tests.md](docs/tests.md) for the remaining manual verification before release.

## License

MIT — see [LICENSE](LICENSE).
