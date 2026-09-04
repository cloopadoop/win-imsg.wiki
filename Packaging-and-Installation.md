# Packaging and Installation

## Create a release build

```cmd
windows\publish-win.cmd x64 Release
```

The script creates a self-contained application folder and `windows\artifacts\win-imsg-Release-x64.zip`. Its log is written to `windows\logs\publish-win-x64.log`.

## Signing

Set `WINIMSG_SIGN_CERT_SHA1` to an installed Authenticode certificate thumbprint before publishing:

```cmd
set WINIMSG_SIGN_CERT_SHA1=<certificate-thumbprint>
windows\publish-win.cmd x64 Release
```

Keep certificate passwords, hardware-token PINs, and signing credentials outside the repository.

## Install

Extract the release archive, then run:

```cmd
windows\install-published-win.cmd "<publish-folder>" --launch
```

WinIMsg is installed under `%LOCALAPPDATA%\Programs\WinIMsg` and registered in the Start menu.

## Update

Install the newer published folder over the existing installation. Settings, cache, logs, and downloaded attachments are preserved.

## Uninstall

```cmd
windows\uninstall-win.cmd
```

App data is preserved by default. To remove it as well:

```cmd
windows\uninstall-win.cmd --purge-data
```
