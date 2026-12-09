# Git commands cheat sheet (Data analysis: SQL, pandas, Power BI, DAX, statistics)

Free cheat sheet by Omar Koryakin. PDF version: [git-commands-cheat-sheet.pdf](git-commands-cheat-sheet.pdf). Full course: [Data Analyst Bootcamp: SQL, Python & Power BI, Real Projects](https://www.udemy.com/course/data-analyst-bootcamp-sql-python-power-bi-real-projects/?referralCode=BF117AEA4BF3EC14A1E9).

# Git commands cheat sheet

> Version control for queries, notebooks and reports. Section 51.

Git keeps every earlier state of a project folder with who changed it, when and why. It is free, runs on your own
computer and needs no account. Type these in PowerShell or in the terminal of VS Code, inside the project folder.

## Once per computer

| Command | What it does |
|---|---|
| `git --version` | is Git installed, and which version (get it free from git-scm.com) |
| `git config --global user.name "Your Name"` | your name on every commit, for every repository |
| `git config --global user.email "you@example.com"` | and your email |
| `git config user.name "Brightline Analyst"` | without `--global`: a name for this repository only |
| `git config --global init.defaultBranch main` | new repositories start on a branch called main, as in the lessons (a fresh Git for Windows says master) |

## The daily loop (U51L02)

<!-- t:git -->
```powershell
git init
git status
git add .
git commit -m "Add the README and the monthly revenue query"
git add queries/top_customers.sql
git commit -m "Add the top customers query"
git log --oneline
```

Git has three places. The working folder holds the files as you edit them. The staging area holds the changes you
chose for the next commit, like pages collected on a tray. The repository holds the chain of commits. `git add` puts a
change on the tray, `git commit` staples the tray into one commit with a note.

| Command | What it does |
|---|---|
| `git status` | what Git sees: untracked files in red, staged changes in green |
| `git add .` | stages everything in the folder (the `.gitignore` decides what is left out) |
| `git add queries/top_customers.sql` | stages one file |
| `git commit -m "..."` | saves what is staged as one step, with a message that says what it does |
| `git commit -am "..."` | stages and commits every changed file Git already tracks |
| `git diff` | the changes not staged yet: a minus line was taken out, a plus line put in |
| `git log --oneline` | the history, newest on top; add `-3` for the last three. A long list opens page by page: press q to leave it |
| `git log --oneline -- queries/monthly_revenue.sql` | only the commits that changed that file |
| `git log --oneline --stat -1` | the last commit and the files it touched |

## Keep secrets and data out (U51L03)

A file committed once stays in the history, so passwords and customer data must never reach a commit. A file called
`.gitignore` in the project folder lists what Git must never take:

<!-- t:gitignore -->
```text
# Never in Git: secrets, data, outputs, what Python rebuilds
.env
data/
outputs/
.venv/
__pycache__/
```

| Command | What it does |
|---|---|
| `git rm --cached .env` | takes a file off the staging area and leaves it on your disk |
| `git status --ignored` | lists the files Git leaves out, so you can check the list works |
| `git status --short --ignored` | the same, one line per file |

## Branches and merging (U51L04)

<!-- t:git -->
```powershell
git branch
git switch -c two-years
git commit -am "Add 2025 to the monthly revenue query"
git switch main
git merge two-years
git log --oneline --graph
```

A branch is a second line of commits beside `main`: you change and commit there while `main` stays as it is. When both
sides changed the same lines, Git stops with a conflict and writes both versions into the file between marker lines
(`<<<<<<<`, `=======`, `>>>>>>>`). Make the file right, remove every marker line, then:

| Command | What it does |
|---|---|
| `git checkout --theirs queries/monthly_revenue.sql` | take the branch's version of the conflicted file as a starting point |
| `git add queries/monthly_revenue.sql` | mark the conflict as settled |
| `git commit -m "Merge two-years: 2025 and 2026, complete months only"` | end the merge |
| `git merge --abort` | give up and go back to before the merge |
| `git branch -d two-years` | delete a branch that is already merged; its commits stay |

## Notebooks and Power BI in Git (U51L05)

| Job | How |
|---|---|
| Commit a notebook without its outputs | `jupyter nbconvert --clear-output --inplace notebooks/board_pack.ipynb`, or in JupyterLab Edit, Clear Outputs of All Cells |
| A report Git can read line by line | Power BI Desktop: File, Save as, Power BI project (.pbip). A .pbix is one packed file, so Git can only say it changed |

## A team and a remote (U51L06)

| Command | What it does |
|---|---|
| `git switch -c env-example` | one branch for every change |
| `git diff main..env-example` | what the branch changes, the way a reviewer reads it |
| `git remote add origin <the address IT gives you>` | once: where the shared copy lives |
| `git push -u origin main` | once: send main up; after that `git push` |
| `git pull` | bring down what colleagues pushed |

Ignored files never travel, so keep a `.env.example` that shows which settings a newcomer must create, without the
password.

## Fixing mistakes (U51L07)

| Situation | Command |
|---|---|
| A merge is half done and you want out | `git merge --abort` |
| A big file got into the last commit, not shared yet | `git rm --cached sales_export_2026.csv` then `git commit --amend --no-edit` |
| You looked at an old commit and are "detached" | `git switch main` |
| A commit belongs on its own branch | `git branch round-euros`, then on main `git reset --hard HEAD~1` |
| See every branch at once | `git log --oneline --graph --all -4` |

`git reset --hard` throws away uncommitted changes, so run `git status` first. Shared history is rewritten only after
talking to the team. GitHub refuses any single file over 100 MB.

## Releases (U51L08)

| Command | What it does |
|---|---|
| `git ls-files` | every file Git holds: what a colleague gets |
| `git tag -a v1.0 -m "The version that made the November board pack"` | a name fixed to this commit forever |
| `git tag` | list the tags |
| `git push origin v1.0` | send the tag to the server |
| `git switch --detach v1.0` | look at the release later |

A project a stranger can run has a `README.md` (what it is, who to ask, how to run it), a `requirements.txt` with exact
versions, and a `.gitignore`. Test the README by following it word for word.

