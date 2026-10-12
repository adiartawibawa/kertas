---
title: Formatting Data for Accounting System Imports
description: Format CSV data for accounting system imports. Clean blank rows and duplicates, fix dates and numbers, and split large files to fit row limits.
publishedAt: "2026-11-06"
translationKey: format-data-accounting-import
relatedToolPath: /office-tools/spreadsheet/csv-cleaner
coverImage: /img/blog/format-data-accounting-import.jpg
---

Your accounting software import stops at row 847 with an error message that explains nothing. Or the import succeeds, and a week later you find one invoice booked twice. In bookkeeping, one badly formatted row means a wrong balance. Formatting your CSV data before an accounting system import prevents journal corrections that take far longer to fix.

## Why Accounting Imports Fail

Seven problems show up most often:

- **Headers do not match.** The system looks for a column named "Invoice No", but your file says "Invoice Number".
- **Mixed date formats.** "12/10/26", "12 Oct 2026", and "2026-10-12" appear in one column.
- **Numbers mixed with symbols.** "$1,500.00" does not read as a number.
- **Hidden spaces.** "Maju Jaya Ltd " with a trailing space reads as a new customer.
- **Blank rows.** Leftovers from another system's export halt the import midway.
- **Duplicate transactions.** The same row appears twice and doubles the figures in your reports.
- **Files over the row limit.** The target system rejects a file that runs too long.

## Start From Your System's Import Template

Most accounting software provides an import template. Download it and treat it as the reference for column names, column order, date format, and number format. Paste your data into that template. Your system's documentation usually states the row limit per import too.

## Fix Column Formats in a Spreadsheet

Format fixes happen in Excel or Google Sheets, before you export the CSV. This table covers the columns that cause the most trouble:

| Column                               | Avoid                                     | Use                                                               |
| ------------------------------------ | ----------------------------------------- | ----------------------------------------------------------------- |
| Date                                 | A mix of "12/10/26" and "12 Oct 2026"     | One format that matches the template                              |
| Amount                               | "$1,500.00"                               | A plain number such as 1500.00, or whatever the template asks for |
| Account code, tax ID, invoice number | A number format that strips leading zeros | Plain text format                                                 |
| Names with commas                    | Commas without quotation marks            | Let the spreadsheet wrap them in quotes on export                 |
| Negative values                      | Parentheses or a trailing minus sign      | The format the template requires                                  |

To standardize dates in Excel, the `TEXT` function turns one cell into the format you pick:

```
=TEXT(A2,"yyyy-mm-dd")
```

To strip a currency symbol, use **Find and Replace** to swap the symbol for nothing, then set the column to a number format. Watch the thousands and decimal separators. The target system decides whether decimals use a dot or a comma.

## Clean the Data With CSV Cleaner

Once the column formats are right, export to CSV and clear out the rest with [CSV Cleaner](/office-tools/spreadsheet/csv-cleaner). The tool runs in your browser, so your financial data never uploads to a server.

1. Open [CSV Cleaner](/office-tools/spreadsheet/csv-cleaner).
2. Choose your CSV file or drag it onto the page.
3. Tick the options you need: **Trim spaces in each cell**, **Remove blank rows**, **Remove duplicate rows**, **Remove empty columns**.
4. Click **Copy result**, or click **Download .csv** to save the cleaned file.

Each option shows its effect as soon as you switch it on. The header stays as the first row, and the cleaning options apply to the data rows below it.

Here is data before cleaning. The first and fourth rows match exactly, one row is blank, and some cells carry spaces at the start or end:

```
Date,Invoice No,Customer,Amount
12/10/2026 ,INV-001, Maju Jaya Ltd ,$1500.00
,,,
12/10/2026,INV-002,Sinar Trading,$750.00
12/10/2026 ,INV-001, Maju Jaya Ltd ,$1500.00
```

The result with all four options on:

```
Date,Invoice No,Customer,Amount
12/10/2026,INV-001,Maju Jaya Ltd,$1500.00
12/10/2026,INV-002,Sinar Trading,$750.00
```

CSV Cleaner does not change cell contents. The Amount column above still holds the dollar sign, and the date format stays as it was. The tool also does not rename headers or reorder columns. Finish all of that in the spreadsheet before you export.

## Be Careful Removing Duplicates From Transaction Data

CSV Cleaner treats a row as a duplicate when all its cells match a row that appeared earlier. In accounting data, two legitimate transactions can look identical: two fuel purchases with the same date and amount, for example. The tool removes one of them.

Two steps prevent losing real transactions:

1. **Make sure every transaction has a distinguishing column**, such as an invoice number, voucher number, or sequence number. With that column, two legitimate transactions are never fully identical.
2. **Compare row counts before and after.** The difference should equal the number of duplicates you expected. Search a few invoice numbers that were duplicated in [CSV Viewer](/office-tools/spreadsheet/csv-viewer) and confirm each one has a single row.

## Split Large Files With CSV Splitter

Many accounting systems cap the rows or file size per import. [CSV Splitter](/office-tools/spreadsheet/csv-splitter) divides a large file into parts in your browser.

1. Open [CSV Splitter](/office-tools/spreadsheet/csv-splitter).
2. Choose your CSV file.
3. Pick a split mode and enter the number.
4. Turn on **Include the header in each file** so every part has a header row.
5. Download the parts one by one, or click **Download all**.

Two modes are available:

- **By row count** cuts the file into parts with a fixed number of rows, such as 5,000 rows per file.
- **By file count** divides the data evenly across the number of files you set.

Example: a file holds 12,000 transactions, and the target system accepts at most 5,000 rows per import. Choose **By row count** and enter 5,000. You get three files with 5,000, 5,000, and 2,000 rows. Check the row limit in your system's documentation, then pick a number below it.

The tool has no ZIP download yet. You download parts one at a time, or all together with the **Download all** button.

## Test a Small Batch and Reconcile the Totals

Do not import the whole file into the ledger in one go.

1. **Import ten rows first.** If your system offers test data or a trial mode, use it. Check that dates, amounts, and customer names land correctly.
2. **Match the control total.** Add up the amount column in the source file, then compare it with the amount recorded in the system after import. For split files, add up every part.
3. **Match the row count.** The data rows across all parts should equal the data rows in the cleaned file, not counting header rows.
4. **Keep the original.** Store the raw file and the cleaned file in separate folders, labeled with the import date.

## The Full Path From Raw Data to Import

1. Download the import template from your accounting system.
2. Match column names, order, dates, and numbers in a spreadsheet.
3. Export to CSV.
4. Clean with CSV Cleaner.
5. Split with CSV Splitter if the file passes the row limit.
6. Import ten rows as a test.
7. Import the rest, then reconcile totals and row counts.

## Frequently Asked Questions

### Does CSV Cleaner change date or number formats?

No. CSV Cleaner has four options: trim spaces, remove blank rows, remove duplicate rows, and remove empty columns. Fix date and number formats in a spreadsheet before you export.

### Does each split file keep the header row?

It can. Turn on **Include the header in each file** in CSV Splitter, and every part opens as a standalone CSV file.

### What is the difference between By row count and By file count?

**By row count** produces parts with a fixed number of rows, such as 100 rows per file. **By file count** divides the data evenly across the number of files you set.

### Does my financial data upload to a server?

No. CSV Cleaner and CSV Splitter run in your browser, and no data goes to a server.

### Which CSV format is correct for my accounting system?

The one that matches the target system's import template. Each system sets its own rules for column names, dates, and numbers, so your system's template is the reference.
