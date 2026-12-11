# Permissions

## Accessibility

**Needed for:** pasting automatically into the frontmost app.

Grant it from the **Welcome** window (**Allow Accessibility…**), or when you first paste, or by hand: System Settings → Privacy & Security → **Accessibility** → turn on **MaccyPlus**. Since 2.10.0 MaccyPlus no longer asks at every launch. Without it, selecting an item copies it but does not paste.

## Apple Events to Finder

**Needed for:** the **Reveal in Finder** action when it opens a folder. macOS shows a one-time "MaccyPlus wants to control Finder" prompt. Allow it in System Settings → Privacy & Security → Automation if you dismissed it.

## Files

MaccyPlus is sandboxed with a read-only filesystem exception. A file opened with the **Open file** action may be read-only in the receiving app.

## Notifications and Keychain

**Needed for:** the **Send to ntfy** action. It shows a notification after each send (macOS asks once). Since 2.9.1, passwords are saved through macOS's `security` tool, so updates read them without a Keychain prompt. A password saved by 2.9.0 may ask once ("security wants to use…"): enter your login password and click **Always Allow**.

## Network

MaccyPlus talks to the network only for:

- the **Send to ntfy** action: only the server you set in the rule;
- the update check: it downloads the release feed from GitHub;
- the plugin marketplace, when you install a plugin;
- one anonymous usage report a day, which you can turn off in Settings › General › Share anonymous usage data;
- a bug report or feature request, when you send one from the app.

What the usage report and the bug report hold is listed in the [README's Privacy section](https://github.com/roypadina/maccyplus#privacy). Your clipboard history is never sent.

No other permissions are requested.
