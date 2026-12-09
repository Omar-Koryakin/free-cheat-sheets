# Analyst workflow cheat sheet (Data analysis: SQL, pandas, Power BI, DAX, statistics)

Free cheat sheet by Omar Koryakin. PDF version: [analyst-workflow-cheat-sheet.pdf](analyst-workflow-cheat-sheet.pdf). Full course: [Data Analyst Bootcamp: SQL, Python & Power BI, Real Projects](https://www.udemy.com/course/data-analyst-bootcamp-sql-python-power-bi-real-projects/?referralCode=BF117AEA4BF3EC14A1E9).

# The analyst workflow cheat sheet

> From a vague request to a decision someone acts on. Sections 1, 14, 23 and 53.

The tools change from job to job. The way I work does not, and it is the part interviewers and bosses notice first.
This is the whole loop on a few pages, the way we practise it at Brightline.

## The four steps (U1L02)

| Step | The work | Done when |
|---|---|---|
| 1. The question | turn the request into a precise question: which money, which dates, which customers | the requester agrees with your sentence |
| 2. The data | find the tables, check them, write down what one row is | every number you need has a trusted source |
| 3. The answer | query, clean, analyse, check against a second number | the answer survives your own checks |
| 4. The decision | say what the number means and what to do | someone can act on it, and often asks the next question |

## Before the first query: the requirements note (U53L01 to U53L03)

A few minutes of questions cost far less than one version that misses. Ask the five questions (the decision, the
measure, the period, the filters, the deadline), then write the answers in the requester's own words, in a short
file, before any SQL:

| Line of the note | Ana's note, as written in U53L03 |
|---|---|
| Decision | keep free delivery on every web shop order in 2027, or not |
| Measure | orders and their value, by size of order; delivery cost as a share of order value, by size of order |
| Period | from the launch on 1 November 2025 to the latest day |
| Filters | dealers' web shop orders, cancelled orders left out |
| KPI definitions | Delivery share: freight of its shipments divided by its value, for orders with a shipment |
| Deadline | Monday 7 December, for her plan meeting on 10 December |
| Form | not said yet; I'll suggest one Power BI page and a short talk |
| Out of scope | visits, clicks and conversion, a separate request |

## Agree the definitions (U53L04)

One name means one thing. In October 2026 "on time" gave 91.0, 84.5 or 83.2 percent depending on the definition, and
every query was correct. Keep a KPI dictionary with one entry per number:

| Field | Example |
|---|---|
| Name | Active customer |
| Formula | a customer with an order, not cancelled, in the last 365 days |
| Source | `v_sales_lines` |
| Owner | sales: the team that decides what it means and answers questions about it |
| Example from the data | 30 November 2026, 170 customers |

## Plan the work (U53L05, U53L06)

- **Estimate from the steps**, not from a feeling, and add a buffer: data always holds a surprise or two.
- **Priority** goes to the request whose decision comes first, not to the loudest email. Plan against the hours you
  really have free.
- **A good yes** says when and in what form the answer comes. **A polite no** thanks the person, gives the reason, offers
  a date and, if it can, something smaller sooner.
- **A quick answer** fits a rough number needed now; give it with a caveat, one line that says what it has not been
  checked for. **A full analysis** is for numbers that get written down, signed or repeated. Even in a hurry, read
  the shared view that carries the agreed definition: the quick query of U53L06 counted cancelled orders.

## Before any number leaves your desk: the six checks (U23L02, U23L03)

<!-- t:b -->
```sql
-- complete: COUNT(*) against COUNT(column)
SELECT COUNT(*), COUNT(km_ridden) FROM warranty_claims;
-- unique: rows against different keys
SELECT COUNT(*), COUNT(DISTINCT order_id) FROM orders_import_staging;
-- valid: can this value exist at all
SELECT shipment_id, weight_kg FROM shipments WHERE weight_kg > 2000;
-- timely: how fresh is the newest row
SELECT MAX(order_date) FROM orders;
-- a business rule as a check: it should return no rows
SELECT order_id, status FROM orders WHERE status = 'shipped' AND ship_date IS NULL;
-- orphans: lines whose order does not exist
SELECT l.order_id, l.line_no FROM order_lines l LEFT JOIN orders o
ON o.order_id = l.order_id WHERE o.order_id IS NULL;
```

| Check | The question |
|---|---|
| Complete | is anything missing that should be there |
| Unique | is anything there twice |
| Valid | can the value exist at all, like a shipment of 158,700 kg in nine packages |
| Consistent | do two places that hold the same fact agree |
| Timely | is the newest data fresh enough for this job |
| Accurate | does it match what really happened; the hardest, because a value can pass the other five and still be untrue |

And three habits from the whole course: count the rows after every cleaning step and let an `assert` raise the
alarm; compare every total with a second source you trust (finance's figure, a SQL count, last month's report); and
compare like with like, such as 1 to 27 November in both years when the data ends on the 27th.

## Which tool for which part of the job (U1L02, U25L07)

| Tool | Best at |
|---|---|
| SQL in PostgreSQL | owning the numbers: one definition in a view that every other tool reads |
| Python and pandas | files, cleaning, statistics, charts and routines that need checks |
| Power BI | pages people click by themselves, with slicers, drill and refresh |
| A spreadsheet | reading, filtering and what-if for one person, and files that are sent around |
| The local AI helper | drafts: SQL to check, an explanation, an email; never the source of a number |

The helper's three rules (U13L01): the model never is the source of a number, never sends anything out unread and never
changes data. A query it writes that runs is not yet a query that is right: compare its number with one you trust.

## Present it so people act (U14L07, U53L07 to U53L09)

1. **Situation**: one sentence on why we are looking.
2. **Finding**: what the data shows that they did not know, in one sentence with its number.
3. **Recommendation**: what to do about it, with a who and a when.

| Habit | Why |
|---|---|
| A finding-first title, like a headline: "The new press cut disc scrap from 4.6 to 1.7 percent" | the reader knows what to see before looking |
| One chart per slide | the eye finds the point |
| Know the audience | the weekly meeting wants the action first, the board the money in euros, the shop floor the machine |
| Put a caveat that decides the answer in the first lines | not at the bottom of a list of figures |
| End with a follow-up: who does what by when | "let me know if you have questions" is not one |
| When the data cannot answer yet, say when you will know | never guess in front of the board |

## Mistakes analysts make with people (U53L09)

| Mistake | Instead |
|---|---|
| Answering a nearby question instead of the one asked | read back the requirements note before you send |
| Burying the finding deep in the text | the answer in the first line |
| Table names and numbers nobody asked for | keep them for the appendix, if anywhere |
| Several versions of a report because nobody asked first | the five questions before the first query |

## Leave work others can run (U51L08)

A project folder with a `README.md` (what it is, who to ask, how to run it), a `requirements.txt` with exact versions,
a `.gitignore` that keeps passwords and data out, and the history in Git. Test the README by following it word for
word, as a newcomer would.

