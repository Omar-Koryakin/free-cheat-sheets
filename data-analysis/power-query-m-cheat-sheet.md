# Power Query M cheat sheet (Data analysis: SQL, pandas, Power BI, DAX, statistics)

Free cheat sheet by Omar Koryakin. PDF version: [power-query-m-cheat-sheet.pdf](power-query-m-cheat-sheet.pdf). Full course: [Data Analyst Bootcamp: SQL, Python & Power BI, Real Projects](https://www.udemy.com/course/data-analyst-bootcamp-sql-python-power-bi-real-projects/?referralCode=BF117AEA4BF3EC14A1E9).

# Power Query M cheat sheet

> The buttons of section 10 and the language behind them, section 44.

Every click in Power Query writes one line of M, and the Applied Steps list is those lines. This sheet has the buttons
first, then the M we type by hand in the Advanced Editor. The queries are the ones from the lessons, so the table and
file names are Brightline's.

## The buttons (section 10)

| Job | Where |
|---|---|
| Open Power Query | Home, Transform data (or Transform Data instead of Load in the Navigator) |
| Bring in the database | Home, Get data, PostgreSQL database; server `localhost`, database `brightline` (Part B: `brightline_b`), Import |
| Set a column's type | select the column, Home, Data Type |
| Rename a column | double-click its header, type, Enter |
| Remove a trailing space | Home, Replace Values: Value To Find one space, Replace With empty |
| Cut a code at its last dash | Home, Split Column, By Delimiter: Delimiter `-`, Split at Right-most delimiter |
| Stack two tables with the same columns | Home, Append Queries (the UNION ALL of Power Query) |
| Bring in columns from another table by a key | Home, Merge Queries, then the expand button on the new column |
| Month columns into rows | select the columns to keep, Transform, Unpivot Columns arrow, Unpivot Other Columns |
| Read the source again | Refresh Preview |
| See or type the whole query | Home, Advanced Editor |
| Take the result to the report | Close and Apply |

Unpivot Other Columns keeps working when a new month column appears, because it names the columns you kept, not the
ones it turned into rows.

## How a query reads (U44L02)

<!-- m -->
```m
let
    Source = PostgreSQL.Database("localhost", "brightline_b"),
    public_shipments = Source{[Schema="public",Item="shipments"]}[Data],
    #"Filtered Rows" = Table.SelectRows(public_shipments, each ([carrier] = "EuroCargo Link")),
    #"Removed Columns" = Table.RemoveColumns(#"Filtered Rows",{"public.orders", "public.plants"}),
    late = Table.SelectRows(#"Removed Columns", each [delivered_date] > [promised_date])
in
    late
```

| Piece | Meaning |
|---|---|
| `let` ... `in` | the steps, then the step the query hands on |
| `late = ...` | one step: a name, an equals sign and a formula |
| a comma at the end of every step but the last | a missing one gives `Token ',' expected` |
| `#"Removed Columns"` | a step name with a space, written with a hash and quotes |
| `[Schema="public",Item="shipments"]` | square brackets: a record of named values, or a field picked from a row |
| `{"public.orders", "public.plants"}` | curly brackets: a list, or a row picked from a table |
| `each [delivered_date] > [promised_date]` | `each` is a small function of one row; `[col]` is that row's value, short for `_[col]` |

The last line, `late`, is the one you see. Point it at an earlier step and the preview shows that step instead.

## Filters and new columns typed by hand (U44L03)

<!-- m -->
```m
let
    Source = PostgreSQL.Database("localhost", "brightline_b"),
    gl = Source{[Schema="public",Item="gl_actuals"]}[Data],
    year2026 = Table.SelectRows(gl, each _[month] >= #date(2026, 1, 1)),
    signed = Table.AddColumn(year2026, "signed_eur", each if [account] < 5000 then [amount_eur] else -[amount_eur], type number),
    november = Table.SelectRows(signed, each [month] = #date(2026, 11, 1))
in
    november
```

## Read a file, and make it a function (U44L04)

<!-- m -->
```m
let
    file = File.Contents("C:\DataCourse\powerbi\44-m\ledger\taichung_ledger_2025_12.csv"),
    rows = Csv.Document(file, [Delimiter = ","]),
    headers = Table.PromoteHeaders(rows, [PromoteAllScalars = true]),
    typed = Table.TransformColumnTypes(headers, {{"month", type date}, {"account", Int64.Type}, {"amount_twd", type number}}, "en-US")
in
    typed
```

The same steps as a function, in a Blank Query named `fnLedger`:

<!-- m -->
```m
(file as binary) as table =>
let
    rows = Csv.Document(file, [Delimiter = ","]),
    headers = Table.PromoteHeaders(rows, [PromoteAllScalars = true]),
    typed = Table.TransformColumnTypes(headers, {{"month", type date}, {"account", Int64.Type}, {"amount_twd", type number}}, "en-US")
in
    typed
```

Call it with `ledger = fnLedger(file)`. The last argument of `Table.TransformColumnTypes` is the culture: `"en-US"`
reads a point as the decimal mark on every computer, `"pt-PT"` reads a decimal comma.

## A whole folder of files, with parameters (U44L05, U44L08)

Parameters come from Home, Manage Parameters, New Parameter: `LedgerFolder` (text), `Server` = localhost, `Database`
= brightline_b, `Year` = 2026 (a number). Any query can then use the name in place of typed text.

<!-- m -->
```m
let
    files = Folder.Files(LedgerFolder),
    csv = Table.SelectRows(files, each [Extension] = ".csv"),
    read = Table.AddColumn(csv, "data", each try fnLedger([Content]) otherwise null),
    ok = Table.SelectRows(read, each [data] <> null),
    kept = Table.SelectColumns(ok, {"Name", "data"}),
    lines = Table.ExpandTableColumn(kept, "data", {"month", "cost_centre", "account", "account_name", "amount_twd"}),
    typed = Table.TransformColumnTypes(lines, {{"month", type date}, {"account", Int64.Type}, {"amount_twd", type number}}),
    year = Table.SelectRows(typed, each Date.Year([month]) = Year)
in
    year
```

And a second query that lists the files that failed, so a quiet error cannot hide:

<!-- m -->
```m
let
    files = Folder.Files(LedgerFolder),
    csv = Table.SelectRows(files, each [Extension] = ".csv"),
    read = Table.AddColumn(csv, "data", each fnLedger([Content])),
    failed = Table.SelectRowsWithErrors(read, {"data"}),
    names = Table.SelectColumns(failed, {"Name"})
in
    names
```

## M functions from the course

| Function | What it does |
|---|---|
| `PostgreSQL.Database(Server, Database)` | the connection, here from two parameters |
| `Table.SelectRows(signed, each [month] = #date(2026, 11, 1))` | keeps the rows where the condition is true |
| `Table.SelectColumns(october, {"event_id", "session_id", "event_ts", "web_order_id"})` | keeps only these columns |
| `Table.RemoveColumns(with_time, {"read_at"})` | drops columns |
| `Table.AddColumn(readings, "read_date", each DateTime.Date([read_at]), type date)` | a custom column, worked out for every row |
| `Table.TransformColumnTypes(promoted, {{"amount_twd", type number}}, "pt-PT")` | sets types, with the culture of the file |
| `Table.NestedJoin(taichung, {"account"}, accounts, {"account"}, "acc", JoinKind.Inner)` | Merge Queries as a line |
| `Table.ExpandTableColumn(joined, "acc", {"name", "pl_line"}, {"account_name", "pl_line"})` | opens the merged column |
| `Table.AddIndexColumn(october, "row", 1, 1, Int64.Type)` | a running number; put it last, it stops folding |
| `Table.PromoteHeaders(rows, [PromoteAllScalars = true])` | the first row becomes the headers |
| `Csv.Document(file, [Delimiter = if semicolons then ";" else ","])` | cuts a file into rows and columns |
| `Text.Contains(Text.FromBinary(file), ";")` | does the file use semicolons? |
| `#date(2026, 11, 1)`, `#datetime(2026, 10, 1, 0, 0, 0)` | a date and a date with time |
| `Date.Year([month])`, `DateTime.Date([read_at])`, `Time.Hour([read_at])` | parts of a date or a time |
| `try fnLedger([Content]) otherwise null` | catches an error in its own cell |

## Query folding (U44L06)

Folding means Power Query writes its steps as one SQL query, so PostgreSQL filters and only the result travels. Right
click a step and choose View Native Query: if you can open it, the steps up to there fold; greyed out, they do not.
Filters, chosen columns, sorting and grouping usually fold. Put them first, and steps such as an index column last:
moving the index to the end let 122 October purchases travel instead of 505,677 events.

## Errors and what they mean (U44L08, U44L09)

| Message or symptom | Cause | Fix |
|---|---|---|
| `Token ',' expected` | a step without its comma | add the comma at the end of the line above |
| The name 'headers' wasn't recognized | a step was renamed at one end only | point the next step at the new name |
| The column 'amount' of the table wasn't found | the file's header is different | copy names from the preview: `amount_twd` |
| An empty table, no error | M compares text letter for letter: `"tch-prod"` is not `"TCH-PROD"` | write the text as the file writes it |
| Every amount a hundred times too big | a decimal comma read with `"en-US"` | the file's culture: `"pt-PT"` |
| One bad file fails the whole refresh | the error waits until a later step needs the cell | `try ... otherwise null` plus a Keep Errors query |
| Replace Errors made the numbers look fine | the errors were a wrong culture, now hidden | fix the cause; keep Replace Errors for cells that really cannot be read |

Quiet mistakes are only caught by holding a result against a number you trust, such as a row count from the database.

