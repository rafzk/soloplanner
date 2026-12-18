# Solo Planner

A planner for consultants and freelancers who work for several clients. In a single file, you plan your working days, log your time, track your contract days and follow the money you are still owed.

**In one sentence:** the independent consultant's pocket planner: days, hours and payments for every client in one place, with no accounts and no cloud.

## Highlights

- Works offline in the browser. No account, no server, no build step: it is one file, [index.html](index.html).
- Your data lives in a JSON file you own. Chrome and Edge save to it automatically; other browsers use Export / Import.
- Supports GBP, EUR and USD. Totals are per currency, with no conversion.
- Optional password lock, a "hide amounts" toggle, and a client selector that shows one client everywhere, for sharing your screen.
- Undo for destructive actions, keyboard navigation in grids, light and dark themes, print-friendly reports.

## Screenshots

Taken with the built-in example data.

| | |
|---|---|
| **Today**<br>![Today](docs/screenshots/today.png) | **Planner**<br>![Planner](docs/screenshots/planner.png) |
| **Timesheet**<br>![Timesheet](docs/screenshots/timesheet.png) | **Income**<br>![Income](docs/screenshots/income.png) |
| **Reports**<br>![Reports](docs/screenshots/reports.png) | **Clients**<br>![Clients](docs/screenshots/assignments.png) |
| **One client only**<br>![One client only](docs/screenshots/focus.png) | |

## Getting started

1. Open [index.html](index.html) in Chrome or Edge.
2. Create a new data file, or open an existing one. Put it in a folder synced by OneDrive, iCloud, Google Drive or Dropbox for free cloud backup.
3. Add your first client (or use "Load example data").
4. A short "Getting started" checklist on the Today tab tracks the first steps. Dismiss it any time.

A password is optional: set it later in Settings › Password.

## The seven tabs

### Today
The daily view, with big targets that also work on a phone.

- One card per client running today: **− / +** buttons (0.5 day or 1 hour), quick buttons (**Half day / Full day** for day-rate clients, **Full day (8 h)** for hourly clients, using the client's hours per day), a **Clear** button once something is logged, and a note box. The card shows the value of the time logged so far.
- Shows planned days for today and the contract days left. If no client runs today, a message says so and you can still log time in the week strip below.
- A "This week" strip: tap a day to cycle full day, half day, none (day-rate clients) or type hours (hourly clients). "Fill week from plan" copies the plan.

### Planner
Planned days per week, one row per client.

- **Week view:** 12 weeks at a time. Weeks you leave alone follow the client's default. Change a cell to override it, or clear it to go back to the default. "Reset row" (shown when you hover or focus a row, always visible on touch screens) restores the default for the weeks shown, with undo. A legend explains the shading, and the number of days used is shown with one decimal.
- **Month view:** a read-only overview of 12 months (the arrows move 3 months at a time), worked out from the weekly plan and shaded against capacity. Summary rows show planned days, used days (Timesheet), capacity and free days. Select a month, or use "Open weeks", to edit its weeks. The week view moves 4 weeks at a time, and "Today" brings you back.
- **Used days:** under each planned number (current and past weeks or months) a small "x used" shows the days already logged in the Timesheet, with ▲ when it is more than planned. A "Used days (Timesheet)" row sums them. Hourly work is converted to days using Hours per day.
- Only clients that run during the dates on screen are listed. Finished (or not yet started) clients are hidden, with a note and a "Show" link under the table. Go back in time and a client appears again for the weeks it ran.
- **Capacity** is your working days per week (default 5; set it in Settings).

### Timesheet
Daily time logging for the week or the month.

- Every cell is a visible box with its unit (d or h). Enter days (0.5 steps, max 1 per day) for day-rate work, or hours (max 24) for hourly work.
- Arrow keys and Enter move between cells. The × (clear, with undo) and ✎ (note) buttons sit next to the box and appear when you hover or focus the cell; a note that exists is always shown in the accent colour.
- "Fill from plan" (shown when you hover the row) copies the planned days into empty cells, with undo.
- A **Total (days)** row sums every client per day, and the Total column shows each client's time and value plus the grand total in days and money.
- **Share ▾** (top right, shown when time is logged in the period): for each client with time logged, **Copy text**, **Open email** (addressed to the client's timesheet email; if the text is too long for a link it is copied instead) or **PDF / print** (a printable page with the date, time and note of each day). It covers the week or month on screen, including weekend days with entries.
- **Clear this week / month…** (below the grid, with confirmation and undo) removes every entry and note in the period for all clients. A **Notes this week / month** list under the table repeats the notes you wrote, with the time logged that day.
- The "Show weekends" switch hides Saturday and Sunday (days with entries stay visible).
- **Contract days left** table below the grid (see below), with units in days.

### Income
Money view, by month, per client.

Top tiles: Received this year, Outstanding, Overdue, Forecast for the next 3 months.

For hourly clients, hours are shown with the same time in days (hours divided by the client's hours per day) in Income (Logged, Forecast), the Timesheet (row totals) and Reports (By week / By month and Detail), so they add up to the day totals.

| Column | Meaning |
|---|---|
| Logged | Time logged in the Timesheet, with its money value |
| Forecast | Time logged before today plus the days you plan from today on. Today counts as planned until you log it |
| Invoice | Optional invoice number (the app suggests the next one from your last invoice: `2026-INV001` → `2026-INV002`, keeping your format and zeros, and starting again at `2027-INV001` in a new year, the suggestion is shown inside the empty field and Enter accepts it) and the date you sent it. In Chrome / Edge, the paperclip icon copies the PDF into your invoice folder (see below) and becomes a file icon that opens it later |
| AT invoice | The first number is labelled **Internal** (your own invoice number). Under it, two optional fields for the Portuguese tax authority (Portal das Finanças): the **AT invoice number** and the **date it was issued on AT**. They are only a record for you and do not change the due date, which still follows the "sent" date. In Chrome or Edge, the clip next to the AT number attaches the file issued on the AT portal. It is copied into the same `Year/Month` folder as the internal invoice and **keeps its original file name** (an existing file with that name is only replaced after you confirm, and it never overwrites the internal invoice). The file icon opens it; **Remove AT link** only removes the link, not the file. |
| Received | A **money amount** you type in; the currency symbol (£, € or $) is inside the field. The date it arrived appears below it, and "Mark received" fills the full logged amount. Shown only when there is work to invoice |
| Due | Invoice sent date (or month end if none) plus payment terms, with year. A dash when there is nothing to invoice |
| Status | In progress, Planned, Invoiced, Awaiting payment, Part received, Received, Overdue, Overdue (part) |

The list covers the last 11 months and the next 9. Earlier months are collapsed under "Earlier months". Assumptions: you invoice at month end unless you enter the date you sent the invoice, and the due date is that date plus the client's payment terms. A month is "Overdue" once the due date has passed and the received amount is below the logged amount. Totals are per currency, with no conversion.

### Reports
Reports by week, month, quarter, half-year or year, for all clients or one.

- Tiles: days worked, utilisation (with a progress bar), earned, received. In the current period, utilisation is measured against the working days that have already passed ("64% of 18 working days so far (21 in the period)"); past periods use the whole period, and future periods show a dash.
- A stacked column chart of days worked per period, in each client's colour. It has a legend only when there is more than one client (with one client, the client's name is in the title). It scrolls sideways on very narrow screens. The tables below carry the exact numbers; periods with no time logged are dimmed.
- Tables: by client, by day / week / month, and a detail list with notes. In the by-client table, a payment received in a period with no time logged shows the hours, days and earnings of the month it settles, marked with that month (for example "48 h / October 2026").
- The **Received** column shows the date the money arrived under the amount (the date you set in Income). With several payments in the period, each gets its own line with its date and amount.
- The **Internal invoice** and **AT invoice** columns list the invoices whose month falls in the period, one per line, with the month (internal) or the AT issue date underneath. A quarter shows up to three per client.
- **IRS: invoicing by quarter** (below the by-client table): always January to December, with the year arrows. For each quarter it shows the number of invoices, the total invoiced and the share set in Settings (35% by default), plus the year. Open a quarter to list its invoices. It ignores the period and client filter above, so the figures do not change when you switch week or month. An invoice is a client and month with an invoice record in Income; its amount is the value of the time logged for that client and month, without VAT. It counts in the quarter of the **date issued on AT**; if that is missing, the date sent, then the end of the month worked (the section says how many invoices used a fallback). Totals are per currency with no conversion, so convert foreign currency yourself.
- **Export:** CSV download (summary and detail, including the **Received on** dates, a **Paid for** month column and the internal / AT invoice numbers and AT dates), or Print / save as PDF.

### Clients
Client list first; "Add client" opens the form.

| Group | Fields |
|---|---|
| Client | Name, Role or type of work (optional, for example "Senior data analyst"; shown next to the rate on Today, Planner, Timesheet, Reports and the client list, and exported in the CSV), Description (optional free text, shown in the client list and exported in the CSV), Color |
| Billing | Day or hourly rate, Rate, Currency, Hours per day (hourly only) |
| Dates and payment | Start, End (optional), Payment terms (days) |
| Days | Days I plan to work per week, Contract allowance, Contract days |

Also under Client: **Timesheet email** (optional, one or more addresses separated by commas; used by Share › Open email).

Each field shows inline help, and errors appear next to the field. **Delete client** is inside the edit form (with confirmation and undo), not on the list.

The list shows each client in three lines (Work, Contract, Progress) with a status chip: **Active**, **Starts …** or **Ended**. Ended clients are grouped, dimmed and collapsed under "Ended clients" (open by default only when there is nothing else). Each client also has its list of documents (below).

- **Client documents (Chrome / Edge):** each client has a list of documents (Contract, Amendment, SOW or Other, with an optional label and the date it was signed or issued). "Add document" copies the file into a `Contracts` subfolder of the same folder as the invoices, named `Client_Type_YYYY-MM-DD.ext`, for example `Contracts/Acme-Analytics_Contract_2026-03-02.pdf` (for type Other, the label replaces the type). A file with the same name is never overwritten: a `-2`, `-3` … is added. Click a document to open it. "×" removes only the link, with undo; the file stays in the folder. Deleting a client does not delete its files. The list shows the newest first.

### Settings
Everything that is not a client.

- **General:** working days per week (capacity, between 0.5 and 7), date and number format (UK, US, Portuguese for Portugal or Brazil, Spanish, French, German), and "Show weekends in Today and Timesheet" (the Timesheet has the same switch). Weeks always start on Monday.
- **IRS coefficient (%):** the share of your invoicing shown in the quarterly IRS summary in Reports (35 by default, between 0 and 100). Change it if your regime uses another percentage.
- **Time off:** leave, out of office, public holidays and sick days (see "Time off" below). Add a period with a type, first and last day and an optional note; remove it with Undo available.
- **Invoice folder (Chrome / Edge):** the folder where attached invoices are copied, organised as `Year/Month/InvoiceNo_Client_YYYY-MM.pdf`, for example `2026/10/2026-INV001_Acme-Analytics_2026-10.pdf`. Year and month are the month the invoice covers. The invoice number is required (it is part of the file name) and should be exactly the number printed on the invoice. If the file already exists you are asked before replacing it. If you change the invoice number later, the file is **renamed automatically** (the old name is removed); if the new name is already taken, or the file was moved, the app tells you and leaves things as they are. Attaching a new file to the same invoice replaces the earlier copy. Renaming a client does not rename files that already exist. "Remove link" only removes the link, never the file. The folder is chosen per browser; the data file stores only the relative path, so a folder synced by OneDrive works on every device. The browser may ask you to allow access again from time to time.
- **Rate calculator (optional):** works out your hourly rate for an engagement from its length and the hours you work a week. Nothing is built in: you enter your own figures, and they are saved in the data file. Pick the length tier and the hours per week and it shows the hourly rate, about how much that is a week, and how the rate is made up (base, length, fewer hours). Hours between the 8-hour steps are charged pro rata. To set it up, fill in the currency, the base hourly rate (for a full engagement), the hours per week in a full engagement (up to 80), the amount added per hour for every 8 hours a week fewer, an optional note and any number of length tiers (a label and the amount each adds per hour; with no tiers only the base rate is used). Removing a tier can be undone. With no base rate the calculator stays off.
- **Data file:** switch file, export a copy, import.
- **Password (optional):** set (at least 4 characters), change, lock now, remove. Once a password is set, a **Lock** button also appears in the header.
- **Clear all data** (with confirmation and undo) is at the bottom.

## Sharing your screen: show one client

Pick a client in the **Show** menu at the top and the whole app shows only that client: Today, Planner, Timesheet, Income, Reports and Clients. A coloured bar and a "Showing only …" chip stay visible, and **Show all clients** brings everything back.

What changes while one client is selected:
- Every list, total, tile, chart, note, invoice number and payment covers that client only. The Reports client filter and the CSV / PDF exports follow it.
- Aggregates that would reveal other work are removed: the Capacity and Free days rows in the Planner, the invoice-number suggestion (it comes from all invoices), and the Getting started checklist.
- The **Settings** tab is hidden (it holds your rate calculator, password and data file), and you cannot add other clients.
- "Clear this week" only clears the selected client, and its confirmation says so.
- The choice is remembered for this browser tab, so a reload keeps it. A new tab starts on All clients.

Limits, so you do not rely on it more than you should:
- It is a view filter, not security. The data file still holds every client, and nothing is encrypted.
- Choose the client **before** you start sharing: the menu lists every client name while it is open. Once one is selected the menu is replaced by the chip, so the other names are not on screen.
- The data file name is replaced by "data file" in the status pill and in warnings while one client is shown. The browser tab title ("Solo Planner") and address bar do not show client names.
- If the file changes on another device, the selection stays; if the selected client no longer exists, the app goes back to All clients.

## Time off

Add leave, out of office, public holidays or sick days in **Settings › Time off**. A period applies to **every client** and is saved in the data file.

On a day off (Monday to Friday):
- **Plan and forecast:** the planned days for that day are 0. The rest of the week keeps its share, so one day off in a 5-day week leaves 4 planned days, and a week that is entirely off plans 0. The Income forecast, the monthly planned days and a total-pot contract cap all follow.
- **Capacity:** the Planner's capacity and "Free days" shrink by the same share (a week fully off has capacity 0).
- **Utilisation:** days off are left out of the working days in Reports, and the report says how many were excluded.
- **Time you log on a day off still counts** as logged and earned. Only the plan changes.

Where you see it: a banner on **Today** when today is a day off (otherwise the next period coming up), an "OFF" tag and a striped column on Today and the Timesheet, and "N off" under the week or month in the Planner. The raw number you typed in a Planner week is kept; the totals row shows the plan after time off.

Not covered: a different time off per client, half days, and country holiday calendars. Enter public holidays yourself.

## Plan vs contract days

Two separate ideas:

| | Days I plan to work per week | Contract allowance |
|---|---|---|
| What it is | Your intention | The days the client contracted |
| Feeds | Planner and income forecast | "Contract days left" in the Timesheet |
| Can change | Week by week in the Planner | Fixed per client |

Contract allowance options: **Don't track contract days**, **Days per week** (unused days carry over), **Days per month** (unused days carry over), **Total days for the whole contract**. With a total pot, the Income forecast stops counting planned days once the pot is used up: days still left after what you have logged are the most it will add. The Planner and Reports keep showing your plan as typed.

The "Contract days left" table shows, per client: **Carried in**, **New days**, **Logged**, **Days left**. A negative number (red) means you logged more than the contract allows. Unused days always roll over, with no expiry. Days only accrue for periods that overlap the client's start and end dates. Hourly work is converted using Hours per day.

**Example: two weeks at 3 days per week.** Start = Monday of week 1, End = last day of week 2, plan 3 days per week, allowance *Per week* with 3 contract days. If you log 2 days in week 1, week 2 shows 1 carried in + 3 = 4 available. (Alternative: a total pot of 6.)

## Data and privacy

- **Storage:** one JSON file with clients, plan, time entries, notes, invoices, payments and settings.
- **Changes made elsewhere:** when you come back to the window, the app reloads the data file if it changed (for example by your sync service). It waits while the client form or the document dialog is open, so nothing you are typing is lost, and tries again at the next focus.
- **Saving:** automatic in Chrome / Edge (File System Access API), about 0.6 s after a change. A status pill at the top right shows the state; save errors and file conflicts also show a banner with actions.
- **Other browsers:** changes are only in memory. A banner offers "Export a copy now".
- **Undo:** clearing an entry, resetting a row, filling from plan, marking received, deleting a client, clearing a week or all data, and replacing data from an import can be undone from the toast for a few seconds.
- **Password lock:** optional screen lock for this browser only. The password is hashed (PBKDF2, 200,000 iterations) in local storage. It does **not** encrypt the data file.
- **Hide amounts:** masks money values on screen. Visible by default; the choice is remembered.
- **Client selector:** shows one client everywhere while you share your screen. See "Sharing your screen" above for what it hides and what it does not.
- **Network:** the only external request is Google Fonts (IBM Plex). Everything else is local. Offline, the app falls back to system fonts.
- **Data files are cleaned when loaded:** client ids, colours, currencies, dates, numbers, text fields, documents, plan, entries, notes, payments, invoices and settings (an unknown locale falls back to English UK) are forced into safe shapes, because they end up in HTML attributes and in calculations. Values that make no sense are dropped, so a hand-edited file will not break the app, but it can lose those values the next time it is saved. Keep a backup before editing the JSON by hand.
- **Browser support:** Chrome and Edge give you automatic saving, the invoice folder and client documents. Other browsers can use everything else, but you have to export a copy to keep your changes.
- **Theme:** light or dark, following your system setting (there is no manual switch). Print styles are used for "Print / save as PDF".

## Tech notes

- Single file with inline CSS and JavaScript, no dependencies or build step.
- Data keys: entries `clientId|YYYY-MM-DD`, plan `clientId|week-Monday`, payments and invoices `clientId|YYYY-MM`. The data file still calls clients `assignments`; each client also holds its `docs`, `allowMode` / `allowDays` (contract allowance), `role` and `description`.
- In the browser: the file handles for the data file and the invoice folder live in IndexedDB (`solo-planner`). `localStorage` keeps the hide-amounts choice, the password hash and the Getting started state; `sessionStorage` remembers that you unlocked this tab.
- Screenshots in `docs/screenshots/` were taken in Chromium with the built-in example data (client names edited for the picture).
- Colors are stored per client. The default palette in `COLORS` only pre-selects a color for a new client.
