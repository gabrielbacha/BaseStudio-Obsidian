# BaseStudio

Professional database editing for Obsidian Bases. Local-first, with its own database format.

View and edit databases and to-do lists in native Obsidian tabs. Use Table, Cards, List, Outline, Board, Timeline, Calendar, Mind Map, Detail, Form, Chart and Compare for databases. To-do lists have List, Board, Table, Calendar and Timeline displays.

## Free and Pro

BaseStudio is free to use with limits. **Payment is required for full access**: a one-time BaseStudio Pro license removes the limits in this plugin and in the BaseStudio desktop app.

- **Free:** Bases with more than 30 records remain readable but cannot be edited; advanced views show only the first 10 records. These limits are checked against the app's code. See the [current Free and Pro limits](https://basestudio.dev/docs/reference/pro/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_pro).
- **Pro:** no limits. Enter the license key in Obsidian's Settings → BaseStudio → BaseStudio Pro. One payment, no subscription, with a 14-day refund. See the [terms of sale](https://basestudio.dev/docs/reference/terms/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_terms).

BaseStudio brings the desktop application's interface to native Obsidian tabs. A `.base` file selects Markdown records in your vault. A `.basestudio` database holds its tables, records, history, trash and attachments inside the database, with pending edits in adjacent `.bschanges` files. Light, System and Dark appearance settings are local to each vault and independent of Obsidian's theme.

## Requirements and installation

- Obsidian 1.11.5 or newer on desktop (macOS, Windows, Linux) or mobile (iOS/iPadOS 17.4+ and Android). Phones use a dedicated touch layout.
- The separate BaseStudio desktop app is optional for editing. The plugin opens `.base` and `.basestudio` files, creates databases and to-do lists, imports files and adds tables in the current vault on desktop and mobile. Use **Search commands** for creation, imports and new tables. The plugin has no controls yet to export a database, save a copy of it, or rename, duplicate or delete a table; use the desktop app for these. See the [plugin guide](https://basestudio.dev/docs/start/obsidian-plugin/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_obsidian_plugin) for available controls.

When the directory listing is approved, install **BaseStudio** through Settings → Community plugins. Until then, install it with BRAT, which also updates it: install **BRAT** from Community plugins, run **BRAT: Add a beta plugin for testing**, paste `https://github.com/gabrielbacha/BaseStudio-Obsidian`, then enable BaseStudio. For manual installation, download `main.js`, `manifest.json` and `styles.css` from the same release into `<vault>/.obsidian/plugins/basestudio/`, then enable BaseStudio. A ZIP containing those three files is also provided. When updating, disable the plugin first and retain `data.json` and any recovery files.

## Using BaseStudio

Open a `.base` or `.basestudio` file from Obsidian's file explorer. Use view tabs and the toolbar to configure columns, filters, sorting and grouping. Edit cells or open a record to edit its Markdown body. Autosave, undo and draft recovery help retain edits; conflicts are reported rather than overwriting newer changes from another editor.

Choose BaseStudio's theme, interface size and where records open in Obsidian's Settings → BaseStudio, or in BaseStudio's toolbar menu → Settings. Assign shortcuts in Obsidian's Hotkeys settings. Use **Open in Obsidian Bases** when you want Obsidian's original view. When BaseStudio opens `.base` files, the empty file that Obsidian's own **New base** command makes opens as a new Base, and BaseStudio writes it only with your first edit.

Wiki image embeds support relative paths and names containing spaces. To show table thumbnails, set the relevant column type to **Image**. Note bodies keep one formatted Markdown editor; **Markdown source** explicitly switches to raw markup.

BaseStudio adds configuration to `.base` files while keeping Markdown records readable outside the plugin. Database records can be read through BaseStudio, its command line or MCP server, or exported to Markdown. Make a vault backup before trying the beta on important records.

Keep `.bschanges` files beside their database: they can hold edits not yet folded into it. For Obsidian Sync, enable **Sync all other types** on every device. Unsupported older file formats require the development `basestudio-upgrade` tool; opening them does not convert them.

When you first enable BaseStudio, it asks whether to open `.base` files in BaseStudio. Until you choose BaseStudio, `.base` files open in Obsidian's Bases core plugin. When you choose it, BaseStudio opens `.base` files in BaseStudio tabs and draws `.base` files embedded in notes (`![[Projects.base]]`) with its own embedded view. Change this at any time with **Open .base files in BaseStudio** in BaseStudio's plugin settings. **Open in Obsidian Bases** opens one Base in Obsidian's own view while BaseStudio opens the others. `.basestudio` databases always open in BaseStudio.

## Privacy and file access

BaseStudio does not require an account and includes no analytics or telemetry. Record queries and edits run locally. Remote images explicitly referenced in your notes can contact their image hosts; turn off **Load remote images** in BaseStudio's plugin settings to stop these requests. Opening a web link sends it to your default browser. No note content is uploaded anywhere.

**License checks (network use).** When you enter a BaseStudio Pro license key, and then about every 14 days, the plugin contacts Polar's license key API (`api.polar.sh`), the payment provider that issues the keys. It sends only the license key, a device label such as "Obsidian on macOS", the activation id of this device, and the ids of the BaseStudio Pro license in Polar. Removing the license from a device releases its activation. Without a key, the plugin makes no license requests. See the [privacy policy](https://basestudio.dev/docs/reference/privacy/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_privacy).

**Upgrade link.** The Upgrade to Pro and Buy Pro buttons open the store's checkout page in your browser. The link names where in BaseStudio you chose it (the record limit, the view limit or the license settings) and the app (Obsidian or Obsidian mobile), so the store's order shows which prompt led to the purchase. It holds nothing about you, your notes or your device.

BaseStudio reads and edits records and attachments in the current vault through Obsidian's APIs. CSV import, file pickers and drag-and-drop read the external files you explicitly select; imported attachments are copied into the vault, and a selected file that is already in the vault with identical contents is linked in place. CSV export saves a file through the host's download flow, or through the system share sheet or the vault on mobile. Attachments open in Obsidian; a file type that Obsidian cannot show is passed to the system's default app by Obsidian.

The plugin writes and reads these files and stores outside your records:

- **Property types.** When you rename a property, BaseStudio gives its Obsidian property type to the new name. It tells Obsidian, which keeps property types in the vault's `.obsidian/types.json` (your vault's configuration folder), and it writes that file with the same types.
- **Obsidian settings.** It reads the vault's `.obsidian/app.json` to follow Obsidian's excluded-files, automatic link-update and deleted-files settings. It does not change that file.
- **Database changes.** Each writer stores pending database edits in `.bschanges` files beside the database until those changes are folded into it. Your vault synchronization service owns their synchronization.
- **Plugin data.** Preferences, unsaved-draft recovery and pending trash operations are kept in the plugin's `data.json`. On desktop, a recovery journal of unsaved edits is kept in the plugin's `recovery-journal` folder. While BaseStudio saves a database, it keeps a copy of the whole database in the plugin's `database-recovery` folder. If a save stops part way, BaseStudio restores the database from that copy when it opens the database again. The copy of each "Open in Obsidian" edit is tracked in the plugin's `edit-copies` folder.
- **Local storage.** Per-vault interface state (for example panel sizes, the tabs to reopen and the tabs you keep in Obsidian Bases), a device identity for recovery, and a journal of unsaved edits are kept in Obsidian's local storage on this device. The BaseStudio Pro license of this device is kept there once for all vaults. None of this is synchronized.
- **Clipboard.** Copy actions write text to the system clipboard. If the clipboard is unavailable, the text is shown for you to copy.

## Source and licensing

The source repository is private. The public repository contains the built distribution and user documentation. The Obsidian Community directory GitHub App is intended to receive read access to the private source for scanning and build verification; listing approval is pending.

BaseStudio is proprietary software; its license is in [LICENSE](LICENSE). Third-party components retain their own licenses, including React, CodeMirror language packages, Radix UI, Floating UI, dnd-kit, TanStack Router, Motion, Lucide, markdown-it, YAML and Zod. Complete bundled dependency notices are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Production bundles use standard identifier, syntax and whitespace minification and dead-code elimination. Source maps and original source files are not distributed. Downloadable JavaScript is inspectable; minification is not encryption.

Internal JavaScript private members are also compressed. Public integrations and saved-file formats keep their existing names and behavior.

## Support

Write to support@basestudio.dev, with your Obsidian version and a minimal example. Avoid attaching private vault contents. See [Get help](https://basestudio.dev/docs/reference/support/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_support).

## Screenshots

Synthetic demonstration records.

![BaseStudio projects table](images/projects-table.png)

![BaseStudio projects board](images/projects-board.png)

![BaseStudio projects roadmap](images/projects-roadmap.png)

![BaseStudio project record](images/project-record.png)

![BaseStudio todos calendar](images/todos-calendar.png)
