# Ferdium Web Companion

WinIMsg can serve a local, token-protected web interface for Ferdium.

## Enable

1. Start WinIMsg.
2. Open Settings > General.
3. Enable **Web companion**.
4. Copy the complete companion URL, including its token.

## Add to Ferdium

1. Copy `ferdium-recipe\win-imsg` to `%APPDATA%\Ferdium\recipes\dev\win-imsg`.
2. Restart Ferdium.
3. Add the **iMessage (WinIMsg)** service.
4. Set its custom server URL to the companion URL from WinIMsg.

The companion listens only on `127.0.0.1`. Treat its access token as sensitive and do not forward the service to another device.
