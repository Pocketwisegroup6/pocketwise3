# PocketWise

A simple budget and expense tracker for students (Project P07). It records income and spending, sets monthly budgets for eight categories, warns at 80% and again when a budget is exceeded, and tracks a savings goal.

The whole app is one file, `index.html`. There is nothing to install and no server to run. Syncing accounts across devices needs a free Firebase project (see `FIREBASE_SETUP.md`).

## Run it
- **Online:** open the GitHub Pages link for this repository.
- **On your computer:** double-click `index.html`.

To publish it: Settings > Pages > Deploy from a branch > `main` / `(root)` > Save.

## Try it in 30 seconds
1. Open the app and press **Get started**.
2. Press **Try the demo account** (demo@pocketwise.com / demo123).
3. Home shows the balance, this month's spending, budget alerts and the savings goal.

More sample data and test steps are in `docs/TEST_DATA.md` and `docs/TEST_CASES.md`.

## Where to find each user story
| Story | What it does | Where |
|---|---|---|
| US01 | 8 student categories and three months of sample data | Demo account, Add |
| US02 | Add an expense, with an error for an empty amount | Add > Expense |
| US03 | Add income, see the available balance | Add > Income, Home |
| US04 | Monthly budget for each category | Budget |
| US05 | Spending this month, which resets each month | Home |
| US06 | 12 built-in test cases with recorded results | Tips > For the team |
| US07 | Amber alert at 80%, red alert over budget | Home |
| US08 | Spending-by-category chart with a month picker | Insights |
| US09 | Savings goal with progress and an Achieved state | Goal, Home |
| US10 | Split an expense with roommates | Add > Expense |
| US11 | Ten money-tip cards | Tips |
| US12 | Tester feedback log for the one-week trial | Tips > For the team |
| US13 | Import a UPI or bank statement, skipping duplicates | Add > Import |
| US14 | Six-month report with a share option | Insights |
| US15 | Repeating expenses added each month | Add > Repeat |
| Extra | Move an account to another device with a backup file | Tips > Move to another device, Log in > Restore a backup |

## Repository contents
| Path | Purpose |
|---|---|
| `index.html` | The app |
| `FIREBASE_SETUP.md` | One-time setup for syncing accounts across devices |
| `docs/dod/` | One Definition of Done checklist per user story, with space for evidence |
| `docs/TEST_CASES.md` | Built-in and manual test cases |
| `docs/TEST_DATA.md` | Demo account, test accounts and import files |
| `docs/BUG_LOG.md` | Bugs found and their status |
| `sample-data/` | CSV files for testing the import |
| `TEAM_DOD.md` | The team's Definition of Done |
| `CONTRIBUTING.md` | How the team works on the code |

## Using your account on another device
**Recommended:** set up cloud sync once by following `FIREBASE_SETUP.md`. After that, an account made on your laptop works on your phone: log in with the same email and password.

**Without cloud sync** (config left empty): data is stored in each browser, so an account made on one device does not exist on another. The demo account works on every device. To move your own account:
1. On the first device open **Tips > Move to another device** and press **Download backup** (or **Copy backup text**).
2. Send the file to yourself.
3. On the other device open the app, choose **Log in > Restore a backup from another device**, pick the file (or paste the text) and press **Restore account**.
4. Log in with the same password.

This copies your data once. It is not live sync, so repeat it if you keep using both devices. Keep the backup file private because it holds your entries.

## Limitations
- Cloud sync needs the one-time Firebase setup in `FIREBASE_SETUP.md`. Without it, each device keeps its own accounts and you must use the backup steps above.
- With cloud sync on, the app works offline only for what is already loaded; changes sync when you are back online.
- Importing Excel files needs an internet connection, and PDF statements are not supported.
