# pl-budget-vs-actual
# Power BI Finance Dashboard: P&L and Budget vs Actual

## Overview
A Power BI prototype of a CFO-level finance dashboard. It combines a clean star-schema data model, documented DAX measures (variance analysis and time intelligence) and a three-page report for monthly management reporting.

The dataset is **simulated** (General Ledger + Budget) and covers **2023-2024** across **4 departments** (Sales, Marketing, IT, Admin). Sales is the only revenue-generating department; the other three are cost centres.

---

## Project Structure
```
├── finance.pbip                 # Power BI project (open this file)
├── finance.Report/              # Report definition (3 pages)
├── finance.SemanticModel/       # Data model and measures (TMDL)
├── data/
│   ├── Chart_of_Accounts.csv    # Account hierarchy and P&L categories
│   ├── GL_Actuals.csv           # General Ledger actuals
│   └── Budget.csv               # Monthly budget by account and department
├── DAX_Measures_Documentation.md
└── README.md
```

---

## Data Model (Star Schema)

Two fact tables and three dimension tables:

| Table | Type | Description |
|---|---|---|
| `GL_Actuals` | Fact | General Ledger transactions (actuals) |
| `Budget` | Fact | Monthly budget amounts |
| `Dim_Date` | Dimension | Calendar table (2023-2024), marked as date table |
| `Dim_Department` | Dimension | Department list |
| `Chart_of_Accounts` | Dimension | Account hierarchy: `Category` (Revenue / COGS / OpEx), `P&L_Group`, `Sign` |
| `_Mesures` | Measure table | Hosts all DAX measures |

### Relationships
All many-to-one, single direction (dimension → fact):

- `Dim_Date[Date]` → `GL_Actuals[Date]` and `Budget[Date]`
- `Dim_Department[Department]` → `GL_Actuals[Department]` and `Budget[Department]`
- `Chart_of_Accounts[Account_ID]` → `GL_Actuals[Account_ID]` and `Budget[Account_ID]`

### Sorting
`Month Name` and `Month Short` are sorted by `Month Number`. `Year-Month` (text `yyyy-MM`) is sorted by `YearMonth Key` (`YEAR*100+MONTH`) so that monthly axes are chronological. `P&L_Group` is sorted Revenue → COGS → Operating Expenses.

---

## Sign Convention

| Source | Revenue | COGS / OpEx |
|---|---|---|
| `GL_Actuals[Amount]` | positive (Credit) | **negative** (Debit) |
| `Budget[Budget_Amount]` | positive | **positive** |

`Total Budget` multiplies each budget row by `Chart_of_Accounts[Sign]` so that actuals and budget share the same signed convention. As a result:

- **Actual − Budget is positive when favorable, on every line**, and totals equal net profit.
- P&L measures (`COGS …`, `OpEx …`) are displayed as positive amounts (`ABS`); their variances are therefore computed **Budget − Actual**, keeping "positive = favorable".

---

## DAX Measures

43 measures, fully documented in [`DAX_Measures_Documentation.md`](DAX_Measures_Documentation.md) and organized into display folders:

- **01 - Base**: `Total Actual`, `Total Budget`
- **02 - P&L actual**: `Revenue actual`, `COGS actual`, `Gross Margin actual`, `Gross Margin % actual`, `OpEx actual`, `Net Profit actual`, `Net Profit % actual`
- **03 - P&L budget**: the same seven lines on the budget
- **04 - Variance**: `Variance Value`, `Variance %`, `Revenue / COGS / Gross Margin / OpEx / Net Profit variance`, `Gross Margin % variance`
- **05 - Time Intelligence**: YTD (`Revenue`, `COGS`, `OpEx`, `Net Profit`, actual and budget), `Revenue PM`, `Revenue MoM %`, `Revenue PY`, `Revenue YoY %`
- **06 - Formatting**: `Color … variance` measures driving the green/red conditional formatting

### Key DAX patterns
- `SUMX` + `RELATED` to re-sign the budget
- `DIVIDE()` without fallback value (returns BLANK, never text)
- `ABS()` for expense display and in the denominator of `Variance %`
- `CALCULATE()` with category filters to isolate P&L lines
- `TOTALYTD()`, `DATEADD()`, `SAMEPERIODLASTYEAR()` on a continuous date table, with `HASONEVALUE` guards
- Colour measures returning hex codes (`#2E7D32` / `#C62828`)

---

## Report Pages

1. **P&L Summary**: slicers (Year, Month, Department); four KPI cards (Revenue, Gross Margin %, OpEx, Net Profit), each with its variance vs budget in green/red; waterfall from Revenue to Net Profit; OpEx by account (actual vs budget); Net Profit by department (actual vs budget).
2. **Budget vs Actual**: matrix by department and P&L group (Total Actual, Total Budget, Variance Value, Variance %) with conditional colours, plus a bar chart of the variance by account.
3. **Monthly Trend & YTD**: Revenue actual vs budget, monthly Net Profit (columns) vs budget (line), cumulative Net Profit YTD vs budget, and a table of revenue MoM / YoY growth.

Slicers are synchronized across pages.

---

## Control Values

Use these to check the model after a refresh (no filter, 2023-2024):

| | Actual | Budget | Variance |
|---|---|---|---|
| Revenue | 8,348,551 | 8,400,000 | −51,449 |
| COGS | 3,391,538 | 3,360,000 | −31,538 |
| OpEx | 3,593,623 | 3,570,000 | −23,623 |
| **Net Profit** | **1,363,390** | **1,470,000** | **−106,610** |

| Year | Revenue | Net Profit actual | Net Profit budget | Variance |
|---|---|---|---|---|
| 2023 | 3,886,628 | 597,784 | 700,000 | −102,216 |
| 2024 | 4,461,923 | 765,606 | 770,000 | −4,394 |

The hidden measure `Check Variance` must equal **0** in every context.

---

## How to Open

1. Open `finance.pbip` in **Power BI Desktop**.
2. If prompted, update the data source paths to point to the `data/` folder.
3. Click **Refresh** to reload the CSV files.
4. Check that `Dim_Date` is marked as a date table (*Table tools → Mark as date table*).

---

## Known Limitations

- `Dim_Date` covers 2023-01-01 to 2024-12-31; extend the range if the data grows.
- MoM / YoY and the PM / PY measures are defined for **revenue** only; `Net Profit` has cumulative (YTD) measures but no growth measures.
- KPI cards on the P&L Summary page use the visual's automatic abbreviation (e.g. "4M"); exact figures are on the other pages.
- The simulated data has no revenue outside Sales, so departmental gross margins are not comparable with the company total.

---

## Author

Prepared as a portfolio prototype for a Power BI Finance Dashboard project (P&L and Budget vs Actual).
