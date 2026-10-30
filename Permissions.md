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

The **Send to ntfy** action talks only to the server you set in the rule.

No other permissions are requested.
