# Course guidebook (Data analysis: SQL, pandas, Power BI, DAX, statistics)

Free cheat sheet by Omar Koryakin. PDF version: [course-guidebook.pdf](course-guidebook.pdf). Full course: [Data Analyst Bootcamp: SQL, Python & Power BI, Real Projects](https://www.udemy.com/course/data-analyst-bootcamp-sql-python-power-bi-real-projects/?referralCode=BF117AEA4BF3EC14A1E9).

# Course guidebook

> Set up every tool, see the whole course, meet Brightline and its data, and know where to get help.

Welcome to Brightline. I'm Omar, the senior analyst you sit next to for the whole course, and this guide is the one
document I would hand you on your first day. It tells you how to set up every tool on your own PC, in the order the
course needs them, what the course covers from the first query to the second capstone, who Brightline is and how its
data fits together, and what to do when something does not work. Keep it open in a second window while you install,
and come back to it whenever a new tool appears.

Everything in the course is free. Nothing needs a paid licence, a cloud account or a credit card, and every program
runs on your own computer with Brightline's data, which we invented for the course.

## 1. What you need before you start

| Need | Details |
|---|---|
| A Windows PC | Windows 10 or 11. Power BI Desktop runs only on Windows. On a Mac, PostgreSQL, DBeaver, Python, LibreOffice, VS Code and Git all work; for the Power BI sections use Windows in a virtual machine, or borrow a Windows PC |
| Disk space | about 15 GB free covers all the tools, the course folder and the local AI model |
| Internet | for the downloads; after that everything runs offline, except the lessons of section 42 that fetch exchange rates and weather from two free web services |
| The course folder | the zip file in the resources of lesson U1L04 |
| Rights to install programs | Windows asks "Do you want to allow this app to make changes?" for some installers; answer Yes |

## 2. The tools at a glance

Install them when the course gets to them. The first five are needed in section 1; the rest arrive later.

| Tool | Version used in the course | Where it comes from | First used |
|---|---|---|---|
| PostgreSQL (the database server) | 18.7 | postgresql.org | U1L04 |
| DBeaver Community (the SQL editor) | 26.2.5 | dbeaver.io/download | U1L05 |
| Python | 3.14 | python.org (the Python install manager) | U1L06 |
| JupyterLab and the course packages | JupyterLab 4.6.6, pandas 3.1.1 | `pip install -r requirements.txt` | U1L06 |
| Power BI Desktop | 2.160 | Microsoft Store | U1L07 |
| The second database, `brightline_b` | | the course folder, `data\partb` | U16L01 (Part B) |
| The Part B Python packages | Streamlit 1.67.0, statsmodels 0.15.0 and others | pip | Part B |
| Ollama and the model qwen3:8b | Ollama 0.40.16 | ollama.com | section 13 |
| LibreOffice Calc | 26.8 | libreoffice.org | section 24 |
| VS Code | 1.145 | code.visualstudio.com | section 41 |
| Git | 2.55 | git-scm.com | section 51 |

A newer version is fine for the programs. For the Python packages, keep the exact versions in `requirements.txt`:
a newer pandas can change an error message or the way a result prints, and I don't want you chasing a difference that
isn't your mistake.

## 3. Setting up, step by step

### 3.1 The course folder (U1L04)

Download the zip file from the resources of lesson U1L04 and unpack it straight onto the C drive, so that you end up
with a folder called `C:\DataCourse` with a folder called `data` inside it. Please use exactly that place: every
command, notebook and report in the course expects it.

| Folder | What lives there |
|---|---|
| `data` | `brightline.sql` (the whole database as one file), `csv`, `files` (the files that arrive "by email"), `partb` |
| `sql`, `notebooks`, `powerbi` and more | your work, one folder per section, filling up as the course goes on |
| `requirements.txt` | the list of Python packages with their exact versions |
| `.venv` | the Python environment you make in U1L06 |

### 3.2 PostgreSQL and the Brightline database (U1L04)

1. On postgresql.org choose Download, then Windows, then the link to the installer, and pick version 18 for Windows.
2. Open the file and answer Yes when Windows asks. Keep the folders the wizard suggests and keep all four components
   ticked.
3. **The password for the user postgres:** the course uses `brightline`, all in small letters. Write it down. For a
   database with real company data in it, pick a strong one of your own.
4. **The port:** keep 5432. Keep the default language setting too.
5. At the very end, untick Stack Builder and click Finish.

Then open PowerShell (press the Windows key, type PowerShell, press Enter) and type these lines, one at a time:

<!-- t:ps -->
```powershell
cd C:\DataCourse
dir data
Get-Service postgresql*
$env:Path += ";C:\Program Files\PostgreSQL\18\bin"
psql --version
createdb -U postgres brightline
psql -U postgres -d brightline -q -f C:\DataCourse\data\brightline.sql
psql -U postgres -d brightline -c "SELECT COUNT(*) FROM orders;"
```

| What you see | What it means |
|---|---|
| `Running  postgresql-x64-18` | the server runs in the background; if it says Stopped, restart the computer once |
| `psql (PostgreSQL) 18.7` | PowerShell found the PostgreSQL commands |
| A Password prompt where nothing appears as you type | normal: the prompt hides the letters. Type `brightline` and press Enter |
| Fifteen lines `NOTICE: table ... does not exist, skipping` | harmless: the file removes old copies of its tables first, and a new database has none |
| `7476` | the restore worked: Brightline has 7,476 orders |

The `$env:Path` line tells this one PowerShell window where PostgreSQL's commands are. In a new window, type it again.
To start over with a fresh copy at any time: `dropdb -U postgres brightline`, then the `createdb` and `psql -f` lines
again.

### 3.3 DBeaver: connect to the database (U1L05)

1. From dbeaver.io/download choose the Community edition for Windows and click through the installer, keeping what it
   suggests. The first time it starts it asks a few setup questions; the defaults are fine.
2. Click the plug button with the plus, top left. Type `postgres` in the search, double-click the elephant
   (PostgreSQL) and keep the standard driver.
3. Host `localhost`, port `5432`, database `brightline`, user `postgres`, password `brightline`. Name the connection
   `brightline`.
4. Press Test Connection. DBeaver asks to download its driver files: click Download. When the test says Connected,
   click OK and Finish.
5. In the navigator open brightline, Databases, brightline, Schemas, public, Tables: the fifteen tables are there.

The SQL button opens a new script. Ctrl+Enter runs the query the cursor is in, Alt+X runs the whole script. If the
test complains about the password, right-click the connection, Edit Connection, and type the password you chose in the
installer.

### 3.4 Python, JupyterLab and the course packages (U1L06)

<!-- t:ps -->
```powershell
cd C:\DataCourse
py -3.14 --version
py -3.14 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -c "import pandas as pd; print(pd.__version__)"
jupyter lab
```

| Step | What to expect |
|---|---|
| `py -3.14 --version` | `Python 3.14.x`. If it cannot find 3.14: on python.org download the Python install manager under Downloads, install it, type `py install 3.14`, and check again |
| `py -3.14 -m venv .venv` | prints nothing: the course's own toolbox of packages now exists in `.venv` |
| `.venv\Scripts\Activate.ps1` | the line now starts with `(.venv)`. If PowerShell answers in red that running scripts is disabled on this system, type `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, answer Y, and activate again |
| `pip install -r requirements.txt` | a minute or two; the last line starts with `Successfully installed`. If it ends in red, it is nearly always the connection: run it again |
| the pandas check | `3.1.1` |
| `jupyter lab` | your browser opens JupyterLab on the course folder. Leave the PowerShell window open: it keeps JupyterLab running |

When you finish for the day, press Ctrl+C in the PowerShell window. When you come back, three lines bring it all back:
`cd C:\DataCourse`, `.venv\Scripts\Activate.ps1`, `jupyter lab`. You never install the packages again.

### 3.5 Power BI Desktop (U1L07, U10L03)

1. Open the Microsoft Store, search for Power BI Desktop and click Get. The Store also keeps it up to date. If your
   work computer has the Store switched off, use the download link on Microsoft's Power BI website, under Products,
   Power BI Desktop.
2. The first time it starts it may ask you to sign in. You don't need an account for anything in this course: close
   that window.
3. To open a course report: Open, Browse this device, then `C:\DataCourse\powerbi`.
4. To connect a report to the database (U10L03): Home, Get data, type PostgreSQL, choose PostgreSQL database,
   Connect. Server `localhost`, database `brightline`, keep Import, OK. On the credentials page keep the Database tab,
   user `postgres`, password `brightline`, Connect. When it says the connection is not encrypted, press OK: the data
   never leaves your PC.

### 3.6 Before Part B: the database brightline_b (U16L01)

Part B works on a bigger copy of Brightline's database, with 39 more tables. Your Part A database stays as it is.
The second file is `brightline_partb.sql` in `C:\DataCourse\data\partb`.

<!-- t:ps -->
```powershell
$env:Path += ";C:\Program Files\PostgreSQL\18\bin"
createdb -U postgres brightline_b
psql -U postgres -d brightline_b -q -f C:\DataCourse\data\brightline.sql
psql -U postgres -d brightline_b -q -f C:\DataCourse\data\partb\brightline_partb.sql
psql -U postgres -d brightline_b -c "SELECT COUNT(*) FROM web_events;"
```

The first restore prints the fifteen NOTICE lines you know, the second prints 39 more, one per new table, and the
count says 505677. Then:

- **In DBeaver:** right-click the connection `brightline`, Edit Connection, and type `brightline_b` as the database.
  The connection keeps its name.
- **The sales view:** Part B reads the view `v_sales_lines` from U5L08. Open a script on `brightline_b` and run its
  `CREATE VIEW` once (it is on the SQL cheat sheet).
- **Power BI and Python:** the database name is `brightline_b`, in Get data and at the end of the connection string.
- **The Part B packages,** once, in PowerShell with the course environment active:

<!-- t:ps -->
```powershell
cd C:\DataCourse
.venv\Scripts\Activate.ps1
pip install streamlit==1.67.0 statsmodels==0.15.0 scikit-learn==1.9.1 openpyxl==3.1.5 fpdf2==2.9.0 pyarrow==26.0.1 aiosmtpd==1.4.6
streamlit version
```

### 3.7 Ollama and the local model (section 13)

1. Download Ollama for Windows from ollama.com and install it. It runs in the background, like PostgreSQL.
2. In PowerShell: `ollama pull qwen3:8b`. The model is a download of about 5 GB. `ollama list` shows it when it is
   there.
3. The Python side, the package `ollama`, is already in your course environment. This cell in JupyterLab proves the
   two can talk:

<!-- t:ollama -->
```python
import ollama

def ask(prompt):
    reply = ollama.chat(model="qwen3:8b", think=False,
                        options={"temperature": 0, "seed": 42},
                        messages=[{"role": "user", "content": prompt}])
    return reply.message.content

print(ask("Explain in two sentences what a LEFT JOIN does."))
```

The first answer takes a few seconds longer, while the model loads. It runs fastest on a graphics card; without one it
still works, only slower.

### 3.8 LibreOffice Calc (section 24)

Download LibreOffice from libreoffice.org and install it with the suggested settings. Calc is the spreadsheet in it.
It opens and saves Excel files, and every formula of sections 24 and 25 is written the same way in Excel, so if you
have Excel, you can stay with it.

### 3.9 VS Code (section 41)

1. Download VS Code from code.visualstudio.com and install it.
2. File, Open Folder, and choose the folder the lesson works in, for example `C:\DataCourse\scripts`.
3. The first time you open a `.py` file, VS Code offers the Python extension from Microsoft: install it.
4. Ctrl+Shift+P, type `select interpreter`, and choose the Python inside `C:\DataCourse\.venv`. If it is not in the
   list, choose Enter interpreter path and point it at `python.exe` in the `Scripts` folder of `.venv`.
5. Ctrl and the backtick key opens the terminal panel. Its line should start with `(.venv)`; if not, type
   `..\.venv\Scripts\Activate.ps1` from a folder inside the course folder.

### 3.10 Git (section 51)

<!-- t:gitsetup -->
```powershell
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

If `git --version` is not recognised, download Git from git-scm.com, run the installer and accept what it suggests on
every page. The last line matters: a fresh Git for Windows calls the first branch `master`, and the lessons call it
`main`. If you already made a repository on `master`, `git branch -m main` renames it.

### 3.11 Streamlit (U50L02)

Streamlit came with the Part B packages. `pip install streamlit` shows "Requirement already satisfied" if it is there,
and `streamlit version` answers `Streamlit, version 1.67.0`. An app starts with `streamlit run app.py` from the
folder of the app, and opens in the browser at `localhost:8501`. Ctrl+C in the terminal stops it.

### 3.12 Check everything in two minutes

| Check | Type | You should see |
|---|---|---|
| The server | `Get-Service postgresql*` | Running |
| Part A data | `psql -U postgres -d brightline -c "SELECT COUNT(*) FROM orders;"` | 7476 |
| Part B data | `psql -U postgres -d brightline_b -c "SELECT COUNT(*) FROM web_events;"` | 505677 |
| Python | `python -c "import pandas as pd; print(pd.__version__)"` with `(.venv)` active | 3.1.1 |
| JupyterLab | `jupyter lab --version` | 4.6.6 |
| Streamlit | `streamlit version` | Streamlit, version 1.67.0 |
| The model | `ollama list` | qwen3:8b in the list |
| Git | `git --version` | git version 2.55 or newer |

## 4. The course map

The course has two parts and 566 lessons. Part A is the complete core path, from your first query to a monthly
business review. Part B is the advanced, job-ready track. Every lesson has a start file and a finished file, a moment
where I stop and you try first, and every section ends with a project.

### Part A: the core path

| # | Section | Lessons |
|---|---|---|
| 1 | Start here: the analyst's job and your toolkit | 8 |
| 2 | Data you can trust: tables, types and keys | 8 |
| 3 | SQL 1: ask the database questions | 9 |
| 4 | SQL 2: summarise with GROUP BY | 9 |
| 5 | SQL 3: JOINs, combine the tables | 9 |
| 6 | SQL 4: analyst SQL, CTEs and window functions | 9 |
| 7 | Python 1: pandas meets the database | 9 |
| 8 | Python 2: clean messy data | 9 |
| 9 | Python 3: analysis and charts for decisions | 9 |
| 10 | Power BI 1: get and shape data | 9 |
| 11 | Power BI 2: the data model and DAX | 10 |
| 12 | Power BI 3: reports people use | 10 |
| 13 | Your local AI helper for analysis | 7 |
| 14 | Capstone: Brightline's monthly business review | 9 |
| 15 | Real-world projects: five jobs, start to finish | 5 |

**Capstone 1 (section 14):** Daniel's monthly business review, from the SQL views through the data checks, the
quality analysis and the Power BI pages to three findings and the summary email. **The projects of section 15:** an
ABC analysis of the warehouse, a supplier scorecard, RFM customer groups, budget against actual, and a downtime Pareto.

### Part B: the advanced and job-ready track

| # | Section | Lessons |
|---|---|---|
| 16 | SQL 5: design tables the right way (modelling and normalisation) | 9 |
| 17 | SQL 6: indexes, EXPLAIN and fast queries | 8 |
| 18 | SQL 7: transactions, safe changes and MERGE | 8 |
| 19 | SQL 8: views, materialised views, functions and procedures | 9 |
| 20 | SQL 9: time in SQL: date dimension, gaps and slowly changing data | 9 |
| 21 | SQL 10: JSON, text and arrays in PostgreSQL | 8 |
| 22 | SQL 11: advanced analytic SQL | 10 |
| 23 | SQL 12: data quality checks in SQL | 8 |
| 24 | Spreadsheets 1: formulas, lookups and clean data in LibreOffice Calc | 10 |
| 25 | Spreadsheets 2: pivot tables, charts and what-if in LibreOffice Calc | 9 |
| 26 | Python 4: pandas in depth | 10 |
| 27 | Data cleaning at scale | 10 |
| 28 | Python charts 2: report-ready charts | 8 |
| 29 | Statistics 1: samples, spread and confidence intervals | 10 |
| 30 | Statistics 2: hypothesis tests and A/B tests | 10 |
| 31 | Statistics 3: correlation and regression | 10 |
| 32 | Forecasting and time series | 10 |
| 33 | Customer analytics 1: cohorts and retention | 9 |
| 34 | Customer analytics 2: churn, lifetime value and segments | 9 |
| 35 | Sales and pricing analytics | 8 |
| 36 | Quality analytics 1: SPC charts in depth | 10 |
| 37 | Quality analytics 2: capability, measurement systems and Pareto | 9 |
| 38 | Operations analytics: OEE, downtime and throughput | 9 |
| 39 | Supplier and purchasing analytics | 8 |
| 40 | Finance analytics | 8 |
| 41 | Python automation 1: scripts, settings and scheduled reports | 10 |
| 42 | Python automation 2: Excel, PDF, email and APIs | 10 |
| 43 | Python ETL: load the database reliably | 9 |
| 44 | Power Query M: the language behind the steps | 10 |
| 45 | Power BI modelling in depth | 10 |
| 46 | Advanced DAX 1: context, iterators and variables | 10 |
| 47 | Advanced DAX 2: patterns analysts use every week | 10 |
| 48 | Power BI performance, security and upkeep | 8 |
| 49 | Report design and storytelling | 10 |
| 50 | Streamlit data apps | 10 |
| 51 | Git for analysts and a project folder that works | 8 |
| 52 | Your local AI helper 2: free text, labels and checks | 8 |
| 53 | The analyst at work: requirements, stakeholders and presenting | 10 |
| 54 | Industry project 1: e-commerce, the web shop funnel | 6 |
| 55 | Industry project 2: retail, a dealer chain's store performance | 6 |
| 56 | Industry project 3: mobility, an e-bike sharing fleet | 6 |
| 57 | Industry project 4: people analytics, overtime and absence | 6 |
| 58 | Industry project 5: logistics, delivery performance and freight | 6 |
| 59 | Industry project 6: energy and sustainability in the plants | 6 |
| 60 | Industry project 7: after-sales, warranty claims and service | 6 |
| 61 | Industry project 8: finance, cash and receivables | 6 |
| 62 | Industry project 9: marketing, campaigns and trade fair leads | 6 |
| 63 | Capstone 2: the 2027 e-bike bracket line decision | 12 |
| 64 | SQL interview practice | 12 |
| 65 | The analyst interview and your portfolio | 10 |

**The industry projects (54 to 62)** take the toolkit into nine fields, each a job from the question to the
recommendation. **Capstone 2 (section 63)** is one decision from the requirements to the board: data model, pipeline,
quality, forecast, capacity, money, report, app and repository. **Sections 64 and 65** turn all of it into interview
answers and a portfolio.

## 5. Brightline Components

Brightline makes bicycle and e-bike parts: brake discs, front and rear hubs, cranks, chainrings, e-bike motor
brackets and spoke kits, 24 products in six categories. It has about 400 people, its head office and first plant in
**Porto** (Portugal) and a second plant in **Taichung** (Taiwan). Money is in euros. It sells to 180 customers in 13
countries, in three segments: bike brands (Brand OEM), bike shops (Dealer) and distributors. The data runs from
2 January 2025 to Friday 27 November 2026, and the course's "today" is Monday 30 November 2026.

| Person | Role | What they bring you |
|---|---|---|
| Priya Nair | sales director | "are we selling more than last year?", the board report, key accounts |
| Daniel Brooks | finance director, the boss of the monthly review | one number per month, margins, budget against actual |
| Tomás Ferreira | quality manager, Porto | late shipments, scrap per machine, disc thickness, control charts |
| Mei-Ling Chen | production manager, Taichung | downtime logs, production files, the plant comparison |
| Lukas Weber (Part B) | purchasing and supply chain manager, Porto | supplier contracts and prices, delivery performance, freight |
| Ana Sousa (Part B) | marketing and web shop manager, Porto | the web shop, its A/B test, the funnel, campaigns and leads |
| Omar | senior analyst | sits next to you, and makes mistakes on purpose so you learn to catch them |

Two outside companies share data in Part B's industry projects: **Velo Norte**, a chain of 12 bike shops in northern
Portugal and Galicia, and **Rota Mobility**, a city e-bike sharing operator whose bikes use Brightline motor brackets.

## 6. The data model

### 6.1 The Part A database, brightline

| Table | One row is | Key | Points to |
|---|---|---|---|
| plants | a plant (Porto, Taichung) | plant_id | |
| products | a product (SKU), such as BR-DISC-160 | product_id | plants |
| customers | a customer | customer_id | |
| suppliers | a supplier | supplier_id | |
| machines | a machine, such as PR-03 | machine_id | plants |
| orders | an order (open, shipped or cancelled) | order_id | customers, plants |
| order_lines | one product on one order | order_id + line_no | orders, products |
| returns | a return of part of a line | return_id | orders, products |
| production_runs | one shift on one machine: pieces made and scrapped | run_id | machines, products |
| inspections | one measured disc | inspection_id | production_runs |
| downtime | one stop of a machine: minutes and cause | event_id | machines |
| porto_scrap_log, taichung_scrap_log | each plant's own scrap log | run_id | |
| purchase_receipts | one delivery from a supplier | receipt_id | suppliers |
| orders_import_staging | the web shop's import, with no key | | |

```text
customers        1 ---< orders            (orders.customer_id)
orders           1 ---< order_lines       (order_lines.order_id)
products         1 ---< order_lines       (order_lines.product_id)
orders           1 ---< returns           (returns.order_id)
plants           1 ---< machines, products, orders
machines         1 ---< production_runs, downtime
production_runs  1 ---< inspections       (inspections.run_id)
suppliers        1 ---< purchase_receipts
```

Read `1 ---<` as "one to many": one customer has many orders, one order has many lines. Money lives on the order
lines: a line is worth `qty * unit_price * (1 - discount)`. The view `v_sales_lines` (U5L08) gives every line of every
order that was not cancelled, with its `line_value` and `line_cost`, and the sales numbers of the whole course come
from it.

### 6.2 The Part B database, brightline_b

`brightline_b` holds the 15 tables above, unchanged, plus 39 more:

| Area | Tables |
|---|---|
| Customers and prices | customer_history (the versions of a customer over time), price_list, account_managers, customer_accounts, sales_regions, customer_regions |
| Calendar and money | plant_holidays, fx_rates |
| Purchasing | purchase_orders, po_receipts, supplier_ncr, legacy_price_agreements |
| Plant floor | machine_specs, line_stations, shifts, machine_events (JSON), energy_readings |
| Quality | scrap_defects, disc_samples, visual_checks, plant_mix_2024 |
| Web shop | webshop_orders_raw (JSON), staging_web_orders, staging_web_lines, web_sessions, web_events |
| After-sales and logistics | warranty_claims, shipments |
| Finance | cost_centres, gl_accounts, gl_actuals, gl_budget, ar_invoices, ar_payments |
| People | hr_employees, hr_absence, hr_hours (anonymised: ids, no names) |
| Marketing | campaigns, leads |

The biggest are `web_events` (505,677 rows), `energy_readings` (139,008) and `web_sessions` (123,179). Part B's files,
from Lukas's contract sheet to Velo Norte's till files and Rota's trips, are in `C:\DataCourse\data\partb\files`.

## 7. How to get help

### 7.1 Asking a question

Post it in the course's Q&A. I read every question and answer as soon as I can. Help me help you quickly:

- the lesson: its title, or the code in its file names, such as U5L08;
- the exact error, copied as text, plus a screenshot of the whole window;
- the command or query you ran, and what you expected to see;
- your versions, if the question is about an install.

Before you post, compare your work with the lesson's finished file. Most differences show up there in a minute.

### 7.2 Common problems and their fixes

| Problem | Fix |
|---|---|
| `The term 'psql' is not recognized` | this window does not know where PostgreSQL is: `$env:Path += ";C:\Program Files\PostgreSQL\18\bin"` |
| `password authentication failed for user "postgres"` | the password you chose in the installer; passwords are case-sensitive |
| Nothing appears when you type a password | normal: type it and press Enter |
| Fifteen NOTICE lines during a restore | harmless; count the orders to be sure |
| You changed the data and want it back | `dropdb -U postgres brightline`, then restore again (3.2) |
| DBeaver cannot connect | `Get-Service postgresql*` should say Running; if not, restart the computer once |
| DBeaver shows 200 rows | a page, not the table: count with `SELECT COUNT(*)` |
| `relation "v_sales_lines" does not exist` | the view is missing in this database: run its `CREATE VIEW` (U5L08) |
| `running scripts is disabled on this system` | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, answer Y |
| `No module named 'pandas'` | the course environment is not active: `.venv\Scripts\Activate.ps1` |
| JupyterLab stopped working | its PowerShell window was closed: `cd`, activate, `jupyter lab` |
| Power BI asks you to sign in | close the window; no account is needed |
| Power BI warns the connection is not encrypted | press OK: the data stays on your PC |
| `git switch main` fails in a new repository | `git config --global init.defaultBranch main`, and `git branch -m main` in that repository |
| `git log` waits with a colon at the bottom | it is showing a long list page by page: press q |
| The model is not found | `ollama pull qwen3:8b`, then `ollama list` |
| Your number differs from mine | start from the lesson's start file, on a freshly restored database |

The cheat sheets that come with the course (SQL, pandas, DAX, Power Query M, statistics and A/B tests, Calc formulas,
Git and the analyst workflow) hold the commands of each part on a few pages. Enjoy the course, and welcome to the team.

