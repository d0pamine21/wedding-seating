# Wedding Seating

A single-file web app for sorting wedding guests into tables.

**Use it online:** https://d0pamine21.github.io/wedding-seating/ — or download `seating.html` and open it in a browser. Nothing to install.

Your guest list never leaves your computer: it is read and saved only in your own browser.

## Features

- **Import** a guest list from Excel, CSV, or rows pasted from a spreadsheet. Name, group/tag, party size and table columns are detected automatically (Vietnamese headers like *Tên khách*, *Nhóm*, *Số khách*, *Bàn* included).
- **Tables**: set the number of tables, seats per table and tables per row; rename a table or change one table's size.
- **Tags**: a party can have any number of tags. Add them in the guest dialog, drag a tag onto a guest or a table, or tag many guests at once.
- **Drag and drop**: move a guest to a table, drop onto another guest to swap them, or drag a table's title to swap table positions.
- **Pinning** 📌: click the pin on a guest to keep them in place when auto-sorting.
- **Auto-sort**:
  - seats people who share tags together;
  - never leaves someone without anyone from their group;
  - splits a group over at most 2 side-by-side tables (larger groups use the fewest tables possible, all touching);
  - places tables with similar groups near each other.
- **Seat unseated** places new guests without moving anyone already seated.
- Undo/redo, autosave in the browser, project backup file, Excel export and print.

Reading `.xlsx` files uses [SheetJS](https://sheetjs.com) from a CDN, so it needs an internet connection; CSV and pasted rows work offline.
