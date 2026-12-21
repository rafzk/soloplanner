# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Solo Planner: an offline planner for consultants (days, hours, contract days, invoices and payments per client). The whole app is one file, [index.html](index.html) (~1,900 lines of inline CSS + vanilla JS in a single IIFE). There is no build, package manager, linter or test suite. [README.md](README.md) is the full user-facing feature spec; check it before changing behaviour.

Run it by opening `index.html` in Chrome or Edge (needed for the File System Access API features; other browsers work but cannot auto-save). There are no commands to build or test. To verify a change, load the page and use "Load example data" in the app.

`solo-planner-data.json` and `invoices/` are the owner's real data and attached files, not fixtures. Do not edit, reformat or commit them casually, and treat them as private.

## Architecture

**State.** A single `state` object (`index.html` near "state" section): `assignments`, `plan`, `entries`, `payments`, `notes`, `invoices`, `settings`. `assignments` is the legacy name for **clients** in code and in the JSON file (UI says "Clients"). Records are keyed by composite strings:
- `entries` / `notes`: `clientId|YYYY-MM-DD`
- `plan`: `clientId|<week Monday ISO date>`
- `payments` / `invoices`: `clientId|YYYY-MM`

**Render loop.** No framework. `render()` rebuilds `#main` via `innerHTML` from a per-tab function (`renderToday`, `renderPlanner`, `renderTimesheet`, `renderIncome`, `renderReports`, `renderAssignments`, `renderSettings`). Routing is `location.hash` → `view` (`route()`). Interaction goes through delegated event listeners using `data-act` attributes near the end of the script. After edits that change totals, `renderKeepFocus()` re-renders preserving focus and scroll, and `refreshPlannerTotals()` / `refreshTimesheetTotals()` update totals in place. Everything interpolated into HTML must go through `esc()`.

**Persistence.** Data is one JSON file via the File System Access API; the file and invoice-folder handles are stored in IndexedDB (`solo-planner`). Call `changed()` after any mutation: it triggers `scheduleSave()` (debounced) → `flush()`. The app also reloads the file on window focus if it changed on disk (sync services), with a conflict banner. Non-FS browsers only keep memory state plus Export/Import.

**Data sanitising.** `applyData()` / `cleanAssignments()` force every loaded value into a safe shape because values end up in HTML attributes and arithmetic. When adding a new field to clients or settings, add it to the sanitiser too, or it will be dropped on the next load and save.

**Undo.** Destructive actions call `snapshot()` before mutating and then `toast(msg, snap)`; the snapshot covers all state keys listed in `snapshot()`. A new top-level state key must be added to `snapshot()`, `serialize()` and `applyData()`.

**Domain logic** (the "domain" section): `plannedOnDate`, `usedDays`, `dayEq` (hourly → days using `hoursPerDay`), `bankAt` (contract-day carry-over for week/month/total allowances), `monthStats` (logged/forecast/received/status per client-month, shared by Income and Reports). Day-rate clients log days (0.5 steps, max 1/day); hourly clients log hours (max 24). Totals are per currency; there is never currency conversion.

**Invoices and documents.** Invoice PDFs are copied into the chosen folder as `Year/Month/InvoiceNo_Client_YYYY-MM.pdf` and renamed when the invoice number changes (`attachInvoice`, `renameInvoiceFile`). Client docs go to `Contracts/`. The data file stores only relative paths; the folder handle is per browser.

**Password lock** is a screen lock only (PBKDF2 hash in localStorage); it does not encrypt the data file.

## Conventions

- Plain ES5-style JS (`var`, `function`), no dependencies. The only network request is Google Fonts; keep it that way.
- Weeks start on Monday; dates are ISO strings in data and are formatted with the user's `settings.locale` (`LOC()`) for display.
- Keep the README in sync when user-visible behaviour changes.
