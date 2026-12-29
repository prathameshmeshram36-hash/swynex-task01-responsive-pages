# Swynex Web Development Internship — Task 01: Build Responsive Pages

This project is a simulated, accessible, responsive service booking website built from the supplied synthetic practice dataset (`practice-data.csv` and `mock-input.json`). No real customer data, personal information, passwords, or API keys are used.

## Folder Structure

- `input/`
  - `practice-data.csv` — Original unmodified practice dataset (24 synthetic records, 5 fields).
  - `mock-input.json` — Original unmodified JSON mirror of the 24 synthetic records.
  - `data-dictionary.csv` — Original field definitions and synthetic examples.
  - `validation-template.csv` — Original blank validation template.
- `output/`
  - `index.html` — Self-contained, offline-ready, responsive & accessible multi-view service booking pages (Services Catalog, Service Detail & Simulated Slot Reservation, Validation & Tests, Workflow & Docs).
  - `validation-results.csv` — Completed validation results (`T01`, `T02`, `T03`) with expected results, observed results, pass/fail status, and evidence.
  - `validation-test-log.txt` — Readable test execution log produced by automated validation checks.
  - `README.md` — This documentation file.

## Tools & Technologies

- **HTML5**: Semantic landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`), skip-to-content link, accessible form labels, and `aria-live` / `role="alert"` status announcements.
- **CSS3**: Responsive CSS Grid and Flexbox layouts (mobile, tablet, desktop), high-contrast palette, visible `:focus-visible` keyboard outlines, and tap-friendly button targets.
- **Vanilla JavaScript (ES6+)**: Client-side search, filter, sort, card/table view switching, strict data validation, CSV/JSON import parser, and simulated in-memory slot reservations.
- **Python 3**: Automated verification script comparing `practice-data.csv` with `mock-input.json`, executing `T01`–`T03` validation checks, and generating `validation-results.csv` and `validation-test-log.txt`.
- **Zero External Dependencies**: No CDN links, build tools, or backend servers required.

## Data Dictionary & Preserved Fields

| field | example | meaning_or_unit | Validation Rule |
| :--- | :--- | :--- | :--- |
| `service_id` | `SERVICE-0001` | Synthetic identifier; preserve as text | Required, non-empty, unique |
| `name` | `Sample A` | Name; fictional practice value | Required, non-empty |
| `duration_min` | `84` | Duration min; fictional practice value | Required integer (`1`–`480`) |
| `price` | `306` | Price; fictional practice value | Required non-negative number (`>= 0`) |
| `available_slot` | `11:00` | Available slot; fictional practice value | Required 24-hour `HH:MM` format |

Missing or malformed values are **never silently replaced** — they trigger explicit validation error messages.

## Original-to-Output Workflow

1. **Inspect supplied files**: Verified `practice-data.csv` (24 records) matches `mock-input.json` (24 records) with 0 mismatches.
2. **Build responsive accessible pages**: Created `output/index.html` with 4 views:
   - **Services Catalog**: KPI summary, search, filter by `name` and `available_slot`, sort, and Card/Table layout toggle.
   - **Service Detail**: Full documented field view with Previous/Next navigation and a local simulated slot reservation form (no real personal info collected).
   - **Validation & Tests**: Built-in `T01`, `T02`, and `T03` test runners plus custom CSV/JSON file upload and paste tester.
   - **Workflow & Docs**: Interactive documentation, data dictionary, assumptions, limitations, and submission checklist.
3. **Run & record validation**: Executed `T01` (Normal input), `T02` (Missing/empty input), and `T03` (Constraint violation); recorded observed outcomes in `output/validation-results.csv` and `output/validation-test-log.txt`.
4. **Package deliverables**: Kept original `input/` files separate from `output/` deliverables.

## How to Run & Reproduce

1. Unzip `swynex-task01-submission.zip` (or open `output/index.html` directly).
2. Double-click `output/index.html` to open it in any modern browser (no local server or internet needed).
3. Test keyboard navigation (`Tab`, `Shift+Tab`, `Enter`, `Space`) starting from the **Skip to main content** link.
4. Open **Validation & Tests** in the top navigation bar and click:
   - **Load T01: Normal (24 records)** → expects 24/24 valid, 0 errors.
   - **Load T02: Missing / Empty Input** → expects empty/missing fields explicitly flagged.
   - **Load T03: Constraint Violation** → expects duplicate ID, `duration_min <= 0`, negative/non-numeric `price`, and invalid `available_slot` rejected.
5. Open `output/validation-results.csv` and `output/validation-test-log.txt` to inspect recorded evidence.

## Assumptions & Limitations

- **Synthetic data only**: All 24 records (`SERVICE-0001` to `SERVICE-0024`) are fictional practice records and are visibly labeled synthetic.
- **No currency assumed**: `data-dictionary.csv` does not specify a currency for `price`, so prices are shown as synthetic numeric units.
- **No backend or persistence**: Simulated reservations live in browser memory only and reset on page refresh.
- **Client-side validation scope**: Reasonable duration bounds (`1`–`480` min) are documented as an explicit assumption; no external database or real booking API is connected.
