# BaseStudio

**A spreadsheet-style editor for Obsidian Bases.** Select a block of cells, paste rows from a spreadsheet, fill down and link records between Bases. Each record stays a Markdown note in your vault.

BaseStudio opens the `.base` files you already have, in an Obsidian tab. It does not convert them, and Obsidian's own Bases view still opens them.

**[Install in Obsidian](https://obsidian.md/plugins?id=basestudio)** · [Try the demo in your browser](https://basestudio.dev/demo/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_demo) · [Documentation](https://basestudio.dev/docs/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_docs) · [Free and Pro](#free-and-pro)

![The Projects Base in an Obsidian tab: a table grouped by status and owner, with coloured status pills, links to the Team Base and a role looked up from it](images/table.png)

The pictures on this page show the made-up records of BaseStudio's own templates.

## Edit many records at once

![A table with a block of sixteen cells selected across four rows and four columns, and the fill handle at its corner](images/editing.png)

- **Select a range** with Shift and a click or an arrow key, across rows and columns.
- **Fill down or right** with ⌘D and ⌘R (Ctrl+D and Ctrl+R), or drag the fill handle at the corner of the selection.
- **Copy and paste cells** to and from a spreadsheet. One paste can change up to 1,000 records.
- **Each column type has its own editor:** a date picker, options with colours, a link picker, a rating, a slider, a currency.
- **Group, sort and filter**, freeze columns, order rows by hand and add a summary under a column.
- **Undo** any edit. Each Base has its own undo history, and you can go back to any step in it.

Tables are tested with 10,000 records. See [the table view](https://basestudio.dev/docs/views/table/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_table).

## Your records stay notes

![The Projects table in one pane and the note of the selected record in Obsidian's editor beside it, with the same values as its properties](images/note.png)

- **A record is a note.** Its columns are the note's properties, and its text is the note's body. Obsidian's search, links, graph and sync work on it as on any note.
- **The `.base` file stays a valid Base.** BaseStudio reads and writes Obsidian's own keys: filters, formulas, properties, views, sorting, grouping and summaries. Its own settings go in one more key, which Obsidian ignores.
- **You can go back.** **Open in Obsidian Bases** shows a Base in Obsidian's view. One setting returns all of them.
- **A newer change is not overwritten.** If a record changed somewhere else while you edited it, BaseStudio tells you.
- **Embeds work.** `![[Projects.base]]` in a note shows the Base in BaseStudio, and `![[Projects.base#Board]]` shows one view of it.

See [how the plugin works in Obsidian](https://basestudio.dev/docs/start/obsidian-plugin/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_obsidian_plugin) and [the `.base` file](https://basestudio.dev/docs/reference/base-file/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_base_file).

## 12 views of the same records

Table, Cards, List, Outline, Board, Timeline, Calendar, Mind Map, Detail, Form, Chart and Compare. A view that Obsidian does not have shows as a table in Obsidian's own Bases view.

|                                                         Board                                                         |                                                                    Timeline                                                                    |
| :-------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------------------------: |
| ![A board of tasks in columns by status, with priority, assignee, due date and labels on each card](images/board.png) |        ![A timeline of projects as bars by month, with their durations and a dependency arrow between two of them](images/timeline.png)        |
|                                                     **Calendar**                                                      |                                                                   **Cards**                                                                    |
|                        ![A month calendar with tasks on their due dates](images/calendar.png)                         |                            ![Cards of laptops, each with a photo, a brand, a price and a verdict](images/cards.png)                            |
|                                                       **Chart**                                                       |                                                                   **Detail**                                                                   |
|           ![A stacked bar chart of estimated hours for each person, split by task status](images/chart.png)           | ![One record as a page: its name, status, owner, priority, dates, progress and budget in boxes, beside the list of records](images/detail.png) |

See [all the views](https://basestudio.dev/docs/guides/views/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_views).

## To-do lists

![A to-do list grouped by category and subcategory, with a status and a next step for each task](images/todo.png)

A Base can be a to-do list in place of a database. A to-do list has lists such as Inbox, Today, Upcoming and Waiting, and tasks with a next step, subtasks, dates and repeats. Show it as a List, Board, Table, Calendar or Timeline. **Turn into a to-do list** copies an existing Base into one. See [to-do lists](https://basestudio.dev/docs/views/tasks/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_tasks).

## Links between Bases, and databases in one file

- **Link two Bases**, then add a lookup or a rollup: the owner's role beside each project, or the open tasks of each project. BaseStudio writes them as Obsidian formulas, so Obsidian shows the same values. See [relations](https://basestudio.dev/docs/guides/relations/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_relations).
- **A `.basestudio` file is a database in one file**, for records that do not need to be notes: a spreadsheet you import, or a few thousand rows that would fill your vault with notes. It holds its tables, records, history, trash and attachments. See [database files](https://basestudio.dev/docs/guides/databases/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_databases).
- **Import** a CSV file, or an export from Notion, Airtable or Coda. The import keeps column types, links between tables and page text, and shows a preview first. See [import from other apps](https://basestudio.dev/docs/guides/import-from-other-apps/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_import).

## On your phone, in dark mode and outside Obsidian

| On a phone                                                                                                           | Dark theme                                                |
| -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| ![A record on a phone: its name, status, owner, priority, dates and progress, one under the other](images/phone.png) | ![A board of projects in the dark theme](images/dark.png) |

- **Phones have their own layout** in Obsidian for iPhone and Android: a list of records, a full-screen record and menus that open as sheets. A tablet gets the desktop layout with larger controls. See [BaseStudio on mobile](https://basestudio.dev/docs/guides/mobile/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_mobile).
- **Light, Dark or System theme**, set for each vault and separate from Obsidian's theme, and an interface size.
- **The [BaseStudio desktop app](https://basestudio.dev/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_desktop_app)** opens the same `.base` and `.basestudio` files without Obsidian, on Mac (Apple Silicon), Windows and Linux. On Mac and Linux it has a command line and an MCP server, so an AI agent can change records through the app's own checks, and your Undo reverses what it did. One Pro license covers the plugin and the app.

## Compared with Obsidian's own Bases

|                                                                                 | Obsidian Bases               | BaseStudio                                        |
| ------------------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------- |
| Table, cards and list                                                           | Yes                          | Yes                                               |
| Kanban board                                                                    | Yes, since Obsidian 1.14     | Yes                                               |
| Timeline, calendar, chart, compare, form and mind map                           | No                           | Yes                                               |
| A page for one record (Detail)                                                  | No                           | Yes                                               |
| Fill down and right, frozen columns, row order by hand, changes to many records | No                           | Yes                                               |
| Column types with coloured options, ratings and currencies                      | No                           | Yes                                               |
| Lookups and rollups                                                             | With formulas that you write | Built in, saved as Obsidian formulas              |
| Conditional formatting and record templates                                     | No                           | Yes                                               |
| A saved undo history for each Base                                              | No                           | Yes                                               |
| Databases in one file                                                           | No                           | Yes                                               |
| Price                                                                           | Included in Obsidian         | Free up to 50 records in a Base, then one payment |

This table compares BaseStudio with Obsidian's core plugin, not with the community plugins that add views to it. [The full comparison](https://basestudio.dev/docs/compare/obsidian-bases/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_compare) has every row, with its sources and the dates they were checked.

## Free and Pro

You can use BaseStudio for free, with limits. **Payment is required for full access**: you pay once for BaseStudio Pro, and it removes the limits in this plugin and in the BaseStudio desktop app.

|                                                              | Free                                                                                                                        | Pro                                                    |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| Features                                                     | All of the plugin's features                                                                                                | All of the plugin's features                           |
| Editing                                                      | Bases with up to 50 records. A Base with more than 50 records is read-only: you can still read it and move records to Trash | No limit                                               |
| Board, Timeline, Calendar, Chart, Compare, Form and Mind Map | The first 20 records                                                                                                        | Every record                                           |
| Price                                                        | Free, with no time limit                                                                                                    | $39 once during the launch offer, then $49 once        |
| Devices                                                      | No license needed                                                                                                           | 5 at the same time, in Obsidian and in the desktop app |

- **Try Pro free for 14 days**, without an account or a card. After the trial the free limits come back, and you keep every record.
- **There is no subscription.** You pay once, every update is included, and there is a 14-day refund if you ask for it.
- Enter your license key in Obsidian's Settings → BaseStudio → Pro.

See [what is free](https://basestudio.dev/docs/reference/pro/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_pro) and the [terms of sale](https://basestudio.dev/docs/reference/terms/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_terms).

## What BaseStudio is not

- **It is for one person.** It has no sharing, comments or permissions.
- **The source is closed.** The file formats are open: Markdown notes, the `.base` file and SQLite. See [read your data without BaseStudio](https://basestudio.dev/docs/guides/read-your-data-without-basestudio/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_read_your_data).
- **It keeps its own look.** Obsidian themes do not change it.
- **A few database tools are only in the desktop app:** export a database, save a copy of it, and rename, duplicate or delete a table.
- **It is in beta.** Back up your vault before you use it on important records.

## Install

You need Obsidian 1.11.5 or newer on Mac, Windows, Linux or Android, or on an iPhone or iPad with iOS or iPadOS 17.4 or newer.

1. In Obsidian, open Settings → Community plugins → Browse and search for **BaseStudio**. Or open [BaseStudio in Obsidian's directory](https://obsidian.md/plugins?id=basestudio).
2. Install it and enable it.
3. Open a `.base` file. The first time, BaseStudio asks whether it should open your `.base` files. Until you say yes, they open in Obsidian's own Bases plugin.

No Base yet? Run **BaseStudio: New Base** from the command palette and choose a template: a to-do list, a project tracker, a shopping list or a purchase comparison.

To install it by hand, download `main.js`, `manifest.json` and `styles.css` from the same release into `<vault>/.obsidian/plugins/basestudio/`, then enable BaseStudio. To update it by hand, disable the plugin first, and keep `data.json` and any recovery files.

You don't need the desktop app to edit. The plugin opens `.base` and `.basestudio` files, creates databases and to-do lists, imports files and adds tables. Use **Search commands** to create, import or add a table. The [plugin guide](https://basestudio.dev/docs/start/obsidian-plugin/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_obsidian_plugin_guide) lists what works in Obsidian, and the [changelog](https://basestudio.dev/docs/reference/changelog/?utm_source=obsidian_community&utm_medium=referral&utm_campaign=obsidian_assets&utm_content=basestudio_readme_changelog) lists what each version changed.

## Where your data is

- **A `.base` file** shows Markdown notes from your vault, and each note is a record. BaseStudio saves its settings for the Base in this file. You can read the notes without BaseStudio.
- **A `.basestudio` file** is a database. It holds its tables, records, history, trash and attachments. You can read its records in BaseStudio or with its command line or MCP server, or export them to Markdown.
- **`.bschanges` files** hold edits that BaseStudio has not added to the database yet. Keep them beside their database. If you use Obsidian Sync, turn on **Sync all other types** on every device.

If you open a file from an older version, BaseStudio offers to convert a copy and keeps the original.

## Using BaseStudio

**Open a file.** Select a `.base` or `.basestudio` file in Obsidian's file explorer. A file you make with Obsidian's **New base** command opens in BaseStudio too, and BaseStudio writes to it only when you make your first edit. You can change which app opens your `.base` files at any time with **Open .base files in BaseStudio** in the plugin's settings. To see one Base in Obsidian's own view, use **Open in Obsidian Bases**. `.basestudio` files always open in BaseStudio.

**Edit.** Edit a cell, or open a record to edit its note. Use the toolbar to choose columns, filter, sort and group. BaseStudio saves as you work.

**Write notes.** The note editor shows your Markdown formatted. Select **Markdown source** to see the raw text.

**Show images.** To show pictures in a table, set the column's type to **Image**. Embedded images can use relative paths and names with spaces.

**Change settings.** Choose the theme, the interface size and where records open in Obsidian's Settings → BaseStudio, or in BaseStudio's toolbar menu → Settings. Set shortcuts in Obsidian's Hotkeys settings: the plugin adds commands and no hotkeys of its own.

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
