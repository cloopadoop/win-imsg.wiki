# Mac Setup and Advanced Features

WinIMsg runs `imsg` through macOS Remote Login. Permissions granted to Terminal do not automatically apply to commands launched through SSH.

## Required permissions

In macOS System Settings > Privacy & Security, grant the Remote Login, OpenSSH, or `sshd-keygen-wrapper` entry the permissions needed by the features you use:

- Full Disk Access for message history and attachments.
- Automation access to Messages for sending.
- Contacts access for contact names.
- Automation or Accessibility access to FaceTime and System Events for FaceTime-link creation.

Restart Remote Login or reboot the Mac after changing Full Disk Access.

## Verify the bridge

Run these commands on the Mac:

```sh
imsg --version
imsg status --json
```

Chat list, history, live receive, text send, notifications, and supported attachments work through the standard bridge when the reported capabilities are available.

## Advanced actions

Tapbacks, edit, unsend, typing indicators, read state, rich sends, and group actions may require the advanced `imsg` bridge and different macOS security settings. Follow the upstream `imsg` documentation for your installed version. WinIMsg enables each action only when `imsg status --json` reports the corresponding capability.

Disabling System Integrity Protection reduces macOS security. If you choose to do so for advanced bridge support, restore it from Recovery with `csrutil enable` when those features are no longer needed.
