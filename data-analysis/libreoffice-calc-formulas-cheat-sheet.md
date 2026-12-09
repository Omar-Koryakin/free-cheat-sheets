# LibreOffice Calc formulas cheat sheet (Data analysis: SQL, pandas, Power BI, DAX, statistics)

Free cheat sheet by Omar Koryakin. PDF version: [libreoffice-calc-formulas-cheat-sheet.pdf](libreoffice-calc-formulas-cheat-sheet.pdf). Full course: [Data Analyst Bootcamp: SQL, Python & Power BI, Real Projects](https://www.udemy.com/course/data-analyst-bootcamp-sql-python-power-bi-real-projects/?referralCode=BF117AEA4BF3EC14A1E9).

# LibreOffice Calc formulas cheat sheet

> Formulas, lookups, cleaning, pivot tables and what-if. Sections 24 and 25.

Lukas lives in spreadsheets, and most of the people you will work for do too. Everything here is written the same way
in Microsoft Excel, except the one difference I mark below: how a formula names another sheet. The cell addresses are
the ones from the lessons, so you can try each formula on the lesson files.

## The basics (U24L01 to U24L03)

| Formula | What it does |
|---|---|
| `=K3*F4` | a formula starts with an equals sign; this is the kilos times the price |
| `=B2*C2*(1-F1)` | brackets decide what is worked out first |
| `=B2*C2*(1-$F$1)` | the dollar signs pin F1, so it stays put when the formula is copied down |
| `=SUM(D2:D6)` | adds a block of cells, from D2 to D6 |
| `=D2*$I$1` | the rate stays, the line value moves with every row |
| `=ROUND(B5/C5,2)` | the average of a group as its total divided by its count, rounded to two decimals |

| Habit | Why |
|---|---|
| Copy a formula with the fill handle, the small square at the corner of the cell | its addresses move with it: a relative reference |
| Put a number many rows share in one cell and point at it with `$` | one change updates every row |
| An address that slides onto an empty cell counts as zero | the answer is wrong without any error: check one copied row |
| Name Box, top left | type `C4` or `A1:G1` to jump there or select it |
| View, Freeze Cells, Freeze First Row | the headings stay on screen while you scroll |
| Format, Columns, Optimal Width | the columns as wide as their longest entry (Excel: AutoFit) |
| File, Save As, with the Excel file type (.xlsx) | keeps the workbook readable for colleagues on Excel |

## Totals with conditions (U24L04)

| Formula | What it does |
|---|---|
| `=SUMIFS(J2:J8970,E2:E8970,"Germany")` | adds column J on the rows where E is Germany |
| `=SUMIFS(J2:J8970,E2:E8970,"Germany",F2:F8970,"Dealer")` | every extra pair is one more test |
| `=COUNTIFS(E2:E8970,"Germany",F2:F8970,"Dealer")` | counts those rows; only the pairs |
| `=AVERAGEIFS(J2:J8970,E2:E8970,"Germany",F2:F8970,"Dealer")` | the average on those rows |
| `=SUMIFS($J$2:$J$8970,$E$2:$E$8970,"Germany",$F$2:$F$8970,L10)` | ranges pinned, the test read from the cell L10 |
| `=SUMIFS($J$2:$J$307,$C$2:$C$307,L10,$J$2:$J$307,">0")` | a test can be a comparison in quotes |
| `=SUMIFS(Data.D:D,Data.C:C,A2)` | whole columns of the sheet Data, so new rows are counted too |

All the ranges of one formula must cover the same rows. One of these formulas is one bucket of a GROUP BY; for every
bucket at once, fill it down or build a pivot table.

## Lookups (U24L05, U24L10)

| Formula | What it does |
|---|---|
| `=VLOOKUP(F1,A2:C18,3,0)` | finds F1 in the first column and returns the third; the 0 means an exact match |
| `=XLOOKUP(F1,A2:A18,C2:C18)` | what to find, where to search, what to return |
| `=INDEX(C2:C18,MATCH(F1,A2:A18,0))` | works in every version: MATCH finds the position, INDEX fetches the value |
| `=XLOOKUP(F6,C2:C18,A2:A18)` | searches the descriptions and returns the part number: a lookup to the left |
| `=XLOOKUP(E2,$L$4:$L$7,$L$4:$L$7,,-1)` | match mode -1: the largest price break the quantity reaches |
| `=A2&" "&B2&" "&E2` | joins several columns into one key |
| `=XLOOKUP(C2&" "&D2&" "&H2,$Prices.$H$2:$H$121,$Prices.$F$2:$F$121)` | finds that key on the sheet Prices |

| Watch out | Why |
|---|---|
| `#N/A` | the key is not in the list: check the spelling and the spaces before you doubt the formula |
| `=VLOOKUP(F1,A2:C18,3)` without its 0 | it assumes the list is sorted: on an unsorted list it misses a part that is there, or returns its neighbour with no warning |
| A new column inside the table | VLOOKUP's counted 3 now points at the wrong column; XLOOKUP and INDEX with MATCH do not move |
| `$Prices.$H$2` in Calc | Excel writes `Prices!H2`: a full stop in Calc, an exclamation mark in Excel |

## Text and dates (U24L06)

| Formula | What it does |
|---|---|
| `=LEFT(D2,2)` | the first two characters; `MID(D2,4,2)` from the 4th, two long; `RIGHT(D2,4)` the last four |
| `=DATEVALUE(RIGHT(D2,4)&"-"&MID(D2,4,2)&"-"&LEFT(D2,2))` | rearranges 03.02.2026 into 2026-02-03, which every computer reads alike |
| `=TEXT(G2,"YYYY-MM")` | the date as a label such as 2026-02; keep the real date beside it for sorting |
| `=VALUE(SUBSTITUTE(SUBSTITUTE(F2,".",""),",","."))` | 1.250,00 becomes the number 1250 |
| `=EOMONTH(B13,0)` | the last day of that month |
| `=NETWORKDAYS(B13,B14,D14:D17)` | weekdays between two dates, both counted, minus the holidays in D14:D17 |
| `=LEN(C6)`, `=LEN(TRIM(C6))` | 8 against 7: a space hides at the end of the text |

Text sits on the left of its cell and numbers on the right. A date or an amount on the left is stored as text, and
`SUM` skips it without a warning.

## Clean a list (U24L07)

| Job | How |
|---|---|
| Sort by two keys | Data, Sort: the second key decides the order inside each group of the first |
| Mark the copies | `=COUNTIF($A$2:A2,A2)` filled down: 1 is the first time, 2 a copy |
| Hide rows you do not want | Data, AutoFilter: the arrows hide rows, they never delete them |
| Split one column into several | make room first (Sheet, Insert Columns, Columns After), then Data, Text to Columns |
| Fill a formula down a long column | select the column in the Name Box, then Sheet, Fill Cells, Fill Down |

## Sheets that refuse bad values (U24L08, U24L09)

| Job | How |
|---|---|
| A drop-down that accepts only listed values | Data, Validity; switch on the Error Alert so a wrong value is refused |
| Colour a cell by a rule | Format, Conditional, Condition |
| Stop changes by mistake | Tools, Protect Sheet (give real files a password) |
| See what each cell holds | View, Value Highlighting: text black, numbers blue, formulas green |
| Check a total against a second source | `=23914100-G18`: finance's figure minus ours |

## Pivot tables (section 25)

| Job | How |
|---|---|
| Build one | select the block (header row included), Insert, Pivot Table: drag fields to Row Fields, Column Fields, Data Fields |
| After new data arrives | a cell of the table selected, Data, Pivot Table, Refresh |
| Catch rows typed under the data later | build on whole columns and tick Ignore empty rows in the layout box's Options |
| Days into months and years | a date in the table selected, Data, Group and Outline, Group; tick Years too |
| Shares instead of sums | double-click the data field, Displayed Value, Type, % of column |
| Biggest first | double-click the row field, Options, Sort by the data field, Descending |
| Change the layout | a cell of the table, Data, Pivot Table, Insert or Edit |

Row Fields do the job of GROUP BY and Data Fields the job of SUM. Built on the same rows, a pivot table and a GROUP BY
query give the same totals to the cent, and the grand total in the corner is the first number to check.

## Charts and what-if (U25L04 to U25L06)

| Job | How |
|---|---|
| A chart | select the little table, Insert, Chart; sort the table to sort the bars |
| A good chart | a line for time, bars to compare, the value axis from zero, one colour and at most one highlight |
| Find the input that gives a target | Tools, Goal Seek: the formula cell, the target value, the one cell it may change |
| Keep several cases side by side | Tools, Scenarios: a named set of input values per case |
| The best mix under limits | Tools, Solver: the target cell, maximum or minimum, the cells it may change, the limits |

Give Goal Seek the unrounded formula: on a rounded cell it stops at the first input that only looks right.

