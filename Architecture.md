# Architecture

WinIMsg has a Windows WinUI application, a platform-neutral core library, and an upstream `imsg` bridge running on the user's Mac.

## Windows application

`WinIMsg.App` owns the user interface, Windows notifications, tray behavior, startup integration, settings, and the optional localhost web companion.

## Core library

`WinIMsg.Core` provides SSH process execution, JSON-RPC transport, `imsg` data models, capability checks, attachment transfer, settings persistence, DPAPI-protected secrets, and the SQLite cache.

## Mac bridge

WinIMsg connects to the selected Mac over SSH and launches `imsg rpc`. The upstream source is pinned as the `imsg/` Git submodule.

## Local data

Settings, logs, cached messages, downloaded attachments, and support bundles are stored under `%LOCALAPPDATA%\WinIMsg`. The project operates no hosted relay or telemetry service.

## Web companion

The optional web companion is served by the Windows application on `127.0.0.1` and requires a per-install bearer token. It does not connect directly to SSH or the Mac.

## Testing

Core tests cover transport, command construction, cache behavior, and data contracts. Application tests cover message workflows, attachments, synchronization, view models, diagnostics, and packaging metadata.
