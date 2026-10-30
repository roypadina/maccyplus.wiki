# Actions and Rules

An **action rule** has **conditions** (when it applies) and ordered **actions** (what it does). A rule can run from the popup's right-click menu, from the global default-action shortcut, from a per-action shortcut, or automatically the moment a matching value is copied. With an item selected in the popup, **⌥⌘1** to **⌥⌘9** run the nth matching action. Edit rules in **Preferences → Actions**, or from the [command line](Command-line).

## Conditions

Kind (URL, email, phone, file path, color hex, image, text), path type (file or folder), regex, contains-text, source app, **soft-wrapped** (looks like a wrapped terminal command) and **from a terminal** (the copy came from a configured terminal app). A rule matches when **all** or **any** of its conditions hold. Rules are matched top to bottom, so order matters.

## Builtin action providers

| Provider | What it does |
|---|---|
| `openURL` | Opens the value as a URL. |
| `openInApp` | Opens the value in a chosen app (by bundle id). |
| `webSearch` | Opens a search URL. The template uses a `{query}` placeholder, e.g. `https://www.google.com/search?q={query}`. |
| `runShortcut` | Runs a macOS Shortcut by name. |
| `revealInFinder` | Folder path opens that folder; file path opens the containing folder with the file selected. Accepts `/abs`, `~/rel`, `file://` URLs and copied Finder items. |
| `openFile` | Opens the copied path with its default app; a folder opens in Finder. Same path forms as reveal. |
| `ntfy` | Sends the clip to an [ntfy](https://ntfy.sh) topic (since 2.9.0). Text as the message; copied files and images as attachments. See below. |
| `transform` | Rewrites the text: `trim`, `uppercase`, `lowercase`, `stripFormatting`, `unwrap`, `fixKeyboardLayout` (EN and HE, direction auto-detected). |

`revealInFinder` and `openFile` pair with the **file path** kind condition. Put such a rule above any "kind = text" rule so the global default-action shortcut prefers it. MaccyPlus is sandboxed with a read-only filesystem exception, so a file opened this way may be read-only in the receiving app.

## Send to ntfy

The **Send to ntfy** action (`builtin.ntfy`) publishes the clip to an ntfy topic, so it reaches your phone or any ntfy client.

| Field | |
|---|---|
| Server | Empty = `https://ntfy.sh`. Your own server works too; `https://` is added if missing. |
| Topic | Required. |
| Title | Optional. |
| Tags | Optional, comma-separated. Emoji names (`warning`, `tada`, `computer`) show as emoji. |
| Username / Password | For protected topics. Username empty + an access token (`tk_…`) in Password = token login. |

The password is stored in your Keychain; the rule keeps only a `keychain:<id>` reference, so it never appears in the settings file or in `rules list`. Copied files go as attachments, one message per file; a copied image goes as a PNG. ntfy.sh accepts attachments up to 15 MB; a self-hosted server needs attachments enabled. A notification says whether the send worked; a failure also beeps.

Tip: give the action a per-action shortcut. It then sends whatever you copied last, whatever its kind.

## Unwrap soft-wrapped terminal commands

Terminals wrap long commands across visual lines, and copying brings the line breaks along. The `unwrap` transform removes the wrap breaks and leaves one ready-to-paste command. The built-in **"Unwrap terminal command"** rule does it automatically when a copy comes from a terminal app and shows a fixed-width wrap signature. Genuine multi-line scripts are left untouched.

## Terminal apps

The "from a terminal" condition matches copies whose source app is in a configurable list (Terminal.app, iTerm2, Warp, kitty, Alacritty, WezTerm, Ghostty and VS Code by default). Edit it in Preferences → Actions → "Terminal apps…" or with `terminals list|add|remove|reset`.

## Per-action shortcuts

Any single action can carry its own global shortcut, recorded in the rule editor. It runs **only that action** on the current clipboard, unconditionally, independent of rule matching and of the global default-action shortcut. Spec format is `+`-joined, e.g. `cmd+shift+u`.
