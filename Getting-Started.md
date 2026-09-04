# Getting Started

## Requirements

- Windows 10 version 2004 or newer, or Windows 11.
- A Mac signed into Messages and reachable from Windows over SSH.
- Upstream [`imsg`](https://github.com/openclaw/imsg) installed on the Mac.
- Full Disk Access and Automation permissions for the Mac Remote Login/OpenSSH process.

## Build

From the repository root:

```cmd
git submodule update --init --recursive
windows\build-win.cmd
```

The build script runs the core tests and builds the WinUI application for x64. Its log is written to `windows\logs\build-win.log`.

## Configure

1. Open WinIMsg settings.
2. Add a Mac profile with its SSH address, user, port, and `imsg` path.
3. Run the connection checks.
4. Connect and confirm that chats load.

WinIMsg tries configured target addresses in order. It uses the first address that passes the SSH and `imsg` probes.

## Diagnostics

Settings > Diagnostics provides connection checks and a redacted support-bundle export. Inspect every support bundle before sharing it.
