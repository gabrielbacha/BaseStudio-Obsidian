# BaseStudio

A database editor for Obsidian Bases. Your data stays in files in your vault.

BaseStudio opens Bases in Obsidian tabs, as databases or as to-do lists.

- **Databases** have 12 views: Table, Cards, List, Outline, Board, Timeline, Calendar, Mind Map, Detail, Form, Chart and Compare.
- **To-do lists** can show as a List, Board, Table, Calendar or Timeline.

## Free and Pro

You can use BaseStudio for free, with limits. **Payment is required for full access**: you pay once for BaseStudio Pro, and it removes the limits in this plugin and in the BaseStudio desktop app.

- **Free:** you can edit Bases with up to 50 records. If a Base has more than 50 records, you can still read it and move records to Trash. Board, Timeline, Calendar, Chart, Compare, Form and Mind Map show only the first 20 records. See [what is free](https://basestudio.dev/docs/reference/pro/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_pro).
- **Pro:** no limits. You can try it free for 14 days, without an account or a card. You pay once, there is no subscription, and there is a 14-day refund. Enter your license key in Obsidian's Settings → BaseStudio → Pro. See the [terms of sale](https://basestudio.dev/docs/reference/terms/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_terms).

## Install

You need Obsidian 1.11.5 or newer on Mac, Windows, Linux or Android, or on an iPhone or iPad with iOS or iPadOS 17.4 or newer. Phones have their own touch layout.

Open Settings → Community plugins → Browse, search for **BaseStudio**, install it and enable it.

To install it by hand, download `main.js`, `manifest.json` and `styles.css` from the same release into `<vault>/.obsidian/plugins/basestudio/`, then enable BaseStudio. To update it by hand, disable the plugin first, and keep `data.json` and any recovery files.

You don't need the desktop app to edit. The plugin opens `.base` and `.basestudio` files, creates databases and to-do lists, imports files and adds tables. Use **Search commands** to create, import or add a table. You do need the desktop app to export a database, save a copy of it, or rename, duplicate or delete a table. The [plugin guide](https://basestudio.dev/docs/start/obsidian-plugin/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_obsidian_plugin) lists what works in Obsidian.

## Where your data is

- **A `.base` file** shows Markdown notes from your vault, and each note is a record. BaseStudio saves its settings for the Base in this file. You can read the notes without BaseStudio.
- **A `.basestudio` file** is a database. It holds its tables, records, history, trash and attachments. You can read its records in BaseStudio or with its command line or MCP server, or export them to Markdown.
- **`.bschanges` files** hold edits that BaseStudio has not added to the database yet. Keep them beside their database. If you use Obsidian Sync, turn on **Sync all other types** on every device.

BaseStudio is in beta. Back up your vault before you use it on important records. If you open a file from an older version, BaseStudio offers to convert a copy and keeps the original.

## Using BaseStudio

**Open a file.** Select a `.base` or `.basestudio` file in Obsidian's file explorer. The first time, BaseStudio asks whether it should open your `.base` files. Until you say yes, they open in Obsidian's own Bases plugin.

If you say yes, BaseStudio also draws the `.base` files embedded in your notes (`![[Projects.base]]`). A file you make with Obsidian's **New base** command opens in BaseStudio too, and BaseStudio writes to it only when you make your first edit. You can change your answer at any time with **Open .base files in BaseStudio** in the plugin's settings. To see one Base in Obsidian's own view, use **Open in Obsidian Bases**. `.basestudio` files always open in BaseStudio.

**Edit.** Edit a cell, or open a record to edit its note. Use the toolbar to choose columns, filter, sort and group. BaseStudio saves as you work, and you can undo. If the same record was changed somewhere else, BaseStudio tells you and does not overwrite the newer change.

**Write notes.** The note editor shows your Markdown formatted. Select **Markdown source** to see the raw text.

**Show images.** To show pictures in a table, set the column's type to **Image**. Embedded images can use relative paths and names with spaces.

**Change settings.** Choose the theme, the interface size and where records open in Obsidian's Settings → BaseStudio, or in BaseStudio's toolbar menu → Settings. Each vault keeps its own Light, System or Dark theme, separate from Obsidian's. Set shortcuts in Obsidian's Hotkeys settings.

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

The source code is private. This repository has the built plugin and its documentation. Obsidian's GitHub App can read the private source, to scan it and to check the build.

BaseStudio is proprietary software; its license is in [LICENSE](LICENSE). Third-party components retain their own licenses, including React, CodeMirror language packages, Radix UI, Floating UI, dnd-kit, TanStack Router, Motion, Lucide, markdown-it, YAML and Zod. Complete bundled dependency notices are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

The plugin's code is minified: names are shortened, including those of private members, and spaces and unused code are removed. The release has no source maps or original source files. The code is not encrypted, so you can read the JavaScript you download.

## Support

Write to support@basestudio.dev. Tell us your Obsidian version and send a small example that shows the problem. Don't send private notes. See [Get help](https://basestudio.dev/docs/reference/support/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_support).

## Screenshots

Synthetic demonstration records.

![BaseStudio projects table](images/projects-table.png)

![BaseStudio projects board](images/projects-board.png)

![BaseStudio projects roadmap](images/projects-roadmap.png)

![BaseStudio project record](images/project-record.png)

![BaseStudio todos calendar](images/todos-calendar.png)
