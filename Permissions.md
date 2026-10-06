# Permissions

## Accessibility

**Needed for:** pasting automatically into the frontmost app.

On first launch, grant it when prompted: System Settings → Privacy & Security → **Accessibility** → turn on **MaccyPlus**. Without it, selecting an item copies it but does not paste.

## Apple Events to Finder

**Needed for:** the **Reveal in Finder** action when it opens a folder. macOS shows a one-time "MaccyPlus wants to control Finder" prompt. Allow it in System Settings → Privacy & Security → Automation if you dismissed it.

## Files

MaccyPlus is sandboxed with a read-only filesystem exception. A file opened with the **Open file** action may be read-only in the receiving app.

No other permissions are requested.
