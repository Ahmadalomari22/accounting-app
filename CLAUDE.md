# DOCUMETRIX

**Intelligent Document Analytics**

- Name: Document + Metrics.
- Identity: extracting information and indicators and turning them into measures that can be analysed.
- Slogan: Extract. Structure. Analyze.
- Visual identity: black with yellow (dark interface, yellow for primary actions and highlights, coral for warnings and flags).

Desktop program for macOS and Windows. The user types the variables he needs, selects a folder of company reports (PDF), and receives an Excel file with the raw values and the finished dataset. Extraction is done through an LLM API.

Screen mockups (milestone 1): https://claude.ai/artifact/FESURy4gtHK5AZPo5CoMzZ

## Working with the owner

- Owner: Ahmad. Users: Ahmad (Mac) and Fawwaz (Windows). Private use only: not commercial, and not for public distribution.
- Talk to him in Jordanian Arabic. Keep code, comments and file names in English.
- Work step by step and ask before starting each milestone. Within an approved milestone, carry on without asking about obvious steps.
- When a choice is not covered here, ask. Do not decide for him.
- Do not use the superpowers:brainstorming skill.

## Agreed design

### 1. Inputs
- **Variables box:** a free-text box. Each comma starts a new variable. Accept both `,` and the Arabic `،`. A definition may be typed directly, for example `ROA = net income / total assets`.
- **API keys:** three boxes, one each for Claude, OpenAI and Gemini. The program works with at least one key.
- **Model list:** a drop-down beside each key. The user chooses the model in the program, not on the provider's website. Load the available models from the provider using the key.
- **Browse button:** selects the reports folder.
- **Interface language:** Arabic. Excel column names stay in English so that Stata reads them.

### 2. Definition approval, before any extraction
- The program proposes a measurement for every variable and lists the raw items it needs.
- **Approve:** the proposed measurement is adopted.
- **Edit:** a text box opens and the user writes how the variable is measured.
- Extraction cannot start until every variable is approved.
- Approved definitions are saved for later projects.
- If a variable normally needs data that is not in the reports (for example Tobin's Q needs a share price), say so at this stage. The user decides whether to remove it or fill it from another source such as S&P Capital IQ.
- If a definition needs the previous year (for example average total assets), say so at this stage.
- **Statement scope:** one choice for the whole project, consolidated or separate (parent only). Default: consolidated. If a report has only one kind, record that in the note.
- **Unit scaling option:** per variable, the user may allow scaling of the unit only (thousands or millions to units) within the same currency, in sheet 2 only. Sheet 1 always stays as written in the report. Intended for variables such as `ln(total assets)`.

### 3. Run
- Progress counter from 0 to 100.
- Show a cost estimate before the run and enforce a spending limit set by the user.
- Send the model only the pages that hold the needed statements and notes, not the whole report. Locate them locally first.
- Save after every report. After a lost connection or a closed program, resume from the same place without paying twice for finished reports.
- With more than one key, the user chooses either one provider, or two providers that extract the same report and are compared. Comparison is optional because the cost of both models is added together.
- **Comparison mode disagreement:** leave the cell empty, flag it, and put both values in the note. Never pick one silently.

### 4. Firm and year
- Take them from the file name (example: `2030 - Annual Report - 2020.pdf`) and confirm them from the first pages of the report.
- If the two disagree, alert the user. Do not choose silently.

### 5. Output: a new Excel file with exactly two sheets
- **Sheet 1, raw variables (`Raw`):** one row per firm-year. For each raw item: value, unit and currency as written in the report, page number, and a note. Also the source file and the model used.
- **Sheet 2, final data (`Final`):** one row per firm-year with the requested variables, ready for analysis.
- Example: for ROA, sheet 1 holds net income and total assets, and sheet 2 holds ROA.
- Ratios are calculated by the program, not by the model, and written as Excel formulas that refer to sheet 1.
- Store the calculated result together with each formula, so that Stata and other software read the numbers without opening Excel first. Test this with a real Stata import.

### 6. Confidence (manual check on 30 reports)
- Right after the last definition is approved, and before extraction starts, the program creates a project folder on the desktop: `Desktop/DOCUMETRIX/<project name>/`.
- In it, `Confidence.xlsx`: the same columns as sheet 1, in the same order, with 30 rows pre-filled with firm, year and source file. The user fills the values by hand from the reports.
- **Choosing the 30 reports:** random, spread across firms and years, reproducible (fixed seed). The user can swap a report.
- **Filling rules:** `NA` means the value is not in the report. An empty cell means not filled yet. The file is ready when no cell is empty.
- When the run ends: if the file is ready, the interface shows **Confidence%** at once. If not, the user fills it later and presses the **Confidence%** button.
- **What is compared:** both the raw items (sheet 1) and the final variables (sheet 2). The headline figure is on the raw items.
- **Match rule:** exact match of number, unit and currency after normalising digits, separators and parentheses. An equivalent value in another unit (45,200 thousands against 45.2 millions) is reported separately and not counted as an error. The page number does not count.
- **Report:** overall confidence, confidence for the final variables, confidence per raw item, and counts of each mismatch type: different value, different unit, missing (automatic empty, manual has a value), invented (automatic has a value, manual is `NA`, the most serious). A list of mismatches with a link to the page. The user can correct the manual file and recalculate.
- The confidence report is saved as its own file in the project folder. It is not added to the output Excel file, which stays at exactly two sheets.
- The same mechanism is used for the accuracy comparison of models in milestone 3.

### 7. Project folder and log
- One folder per project: `Desktop/DOCUMETRIX/<project name>/`, holding the output Excel file, `Confidence.xlsx`, the confidence report, the SQLite project state and a text log.
- The log records the provider, model, definition version and date.

## Extraction rules

- Read values from the report only. Never guess.
- A value that is not in the report stays empty, with the reason in the note.
- **Do not unify currency or units.** Ahmad decided this. Keep every number as it appears in the report (riyals, thousands, millions, any currency) and record the unit and currency beside it. The only exception is the per-variable unit scaling option above, in sheet 2 only.
- If the items of one ratio have different units or currencies, do not convert them. Leave the result empty, flag the row and let the user decide.
- Ask the model for the raw value, its unit, the page, the year of the column it was read from and the supporting sentence. Check in code that the sentence and number exist on that page. If not, flag the value.
- Financial statements have a current-year and a previous-year column. Check in code that the value comes from the right column.
- **Previous-year column:** use it for years that have no report of their own, and for previous-year items such as opening equity, with a note. Also use it to detect restated figures.
- **Restated figures:** keep the original figure from the year's own report. Put the restated figure in the note and flag the row.
- Record the provider, model, definition version and date in the project log.

## Models (official pages checked 21 December 2026, check again before coding)

| Provider | Default | Economy |
|---|---|---|
| Claude | `claude-sonnet-5-5` | `claude-haiku-5-5` |
| OpenAI | `gpt-6.1-terra` | `gpt-6-luna` |
| Gemini | `gemini-3.8-flash` | `gemini-3.5-flash-lite` |

- These are starting defaults. The user can choose any available model.
- Accuracy on Arabic reports has not been tested. Compare the six models with the Confidence mechanism on 30 hand-coded reports before recommending one.
- Take prices from the official pages. Gemini 3.8 Flash doubles in price on 1 January 2027.
- When Ahmad and Fawwaz collect data for the same paper, they should use the same model and the same definitions. Allow a project's settings to be exported and imported, without the keys.
- Use structured output (JSON schema) with every provider, and prompt caching when several variables are extracted from the same pages.

## API keys

- API use is billed separately from chat subscriptions. Each user enters his own keys.
- Store keys in macOS Keychain or Windows Credential Manager. Never in code, project files, logs, the Excel output or Git.
- Show only the last 4 characters.
- Report text is sent to the chosen provider. State this in the settings screen.
- Recommend a spending limit on the provider's website too, and a paid Gemini key, because free-tier data is used to improve Google products.

## Known problems in these reports

- Arabic text from PDFs can come out with changed letter order (for example "العمالء" instead of "العملاء"). Normalise text before searching.
- Numbers need normalising too: Arabic-Indic digits (١٢٣), Arabic separators (٬ ٫), negatives in parentheses `(1,234)`, and numbers split or reversed by PDF extraction.
- Tables lose their column order in extracted text. Send the page image with the text for statement pages when needed.
- Some reports are scanned images. Use Arabic and English OCR, and send the page image to the model when OCR is unclear.
- A firm may change its fiscal year, or have two reports for the same year.
- Later reports can restate earlier figures.

## Stack (approved)

- Python with PySide6 for the interface (one codebase, right-to-left support)
- PyMuPDF for PDF text and page images, Tesseract (ara + eng) for OCR
- XlsxWriter for the output, because it can store a formula with its calculated value
- SQLite for project state, keyring for API keys
- One common interface with a separate adapter for each provider
- PyInstaller for packaging, and GitHub Actions to build the macOS and Windows versions

Unsigned builds show a security warning on first launch. This is acceptable for two users.

## Repository

- The repository keeps the name `accounting-app`.

## Milestones

1. Show the screens as a mockup and settle the open questions. No code before approval. **Done on 21 December 2026: all decisions above approved.**
2. Extraction engine on 5 reports with one provider, without an interface, producing the two-sheet Excel file.
3. The other two providers, then the accuracy test of the six models with the Confidence mechanism on 30 hand-coded reports.
4. Full interface: variables, definition approval, keys and models, folder, progress, Confidence.
5. Comparison mode.
6. macOS and Windows installers, each tested on a real machine.

A milestone is done only after it has been run on real reports and the result has been checked.
