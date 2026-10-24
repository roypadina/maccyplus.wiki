# Permissions

## Accessibility

**Needed for:** pasting automatically into the frontmost app.

On first launch, grant it when prompted: System Settings → Privacy & Security → **Accessibility** → turn on **MaccyPlus**. Without it, selecting an item copies it but does not paste.

## Apple Events to Finder

**Needed for:** the **Reveal in Finder** action when it opens a folder. macOS shows a one-time "MaccyPlus wants to control Finder" prompt. Allow it in System Settings → Privacy & Security → Automation if you dismissed it.

## Files

MaccyPlus is sandboxed with a read-only filesystem exception. A file opened with the **Open file** action may be read-only in the receiving app.

## Notifications and Keychain

**Needed for:** the **Send to ntfy** action. It shows a notification after each send (macOS asks once), and the first send with a password may ask to let MaccyPlus read its own Keychain item.

## Network

The **Send to ntfy** action talks only to the server you set in the rule.

No other permissions are requested.
