# Personal Expense Tracker

A Python 3 console project that records daily expenses in a CSV file and creates
category-wise and monthly spending summaries.

## Requirements
- Python 3
- pandas

## Setup
Open a terminal in this project folder and run:

```bash
python -m pip install -r requirements.txt
```

## Run
```bash
python expense_tracker.py
```

The program automatically creates `expenses.csv` the first time it runs.

## Menu
1. Add Expense
2. Show All Expenses
3. Category Summary
4. Monthly Summary
5. Exit

## CSV format
The file uses these columns: `Date, Category, Description, Amount`.

## Validation
- Date must be a real date in `YYYY-MM-DD` format.
- Category and description cannot be empty.
- Amount must be numeric and greater than zero.
- Invalid entries are not saved.

## Test case 4 example
Add these records:
- 2026-08-10, Food, Lunch, 250
- 2026-08-10, Travel, Bus, 100
- 2026-08-11, Food, Dinner, 150

Choose option 3. Expected summary:
```text
Food: 400
Travel: 100
Total: 500
```

## Files
- `expense_tracker.py` - main application
- `expenses.csv` - data file (created automatically; starter header included)
- `requirements.txt` - Python dependency
