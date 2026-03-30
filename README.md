# Personal Expense Tracker

## Tech Stack
- **Python** — core logic, validation, summary scripts
- **SQLite** — local DB with encrypted storage (`cryptography.fernet`)
- **Flask** — lightweight REST API server
- **HTML/CSS/JS** — frontend dashboard

## Features
- ✅ Add expenses with full validation (amount, date, category, description)
- ✅ SQLite storage with **Fernet encryption** on amount, description, note fields
- ✅ Delete expenses
- ✅ Filter by category, month, keyword
- ✅ **Automated Monthly Summary** (total, by-category, daily avg, budget status)
- ✅ **Automated Quarterly Summary** (Q1–Q4, month-wise breakdown, top category)
- ✅ Budget limits per category with visual usage bars

## Setup

```bash
cd expense_tracker

# Install dependencies
pip install -r requirements.txt

# Run the app
python app.py
```

Then open **http://localhost:5000** in your browser.

## Project Structure
```
expense_tracker/
├── app.py          # Python backend (Flask + SQLite + encryption + summaries)
├── index.html      # Frontend dashboard
├── requirements.txt
├── expenses.db     # Auto-created SQLite DB (gitignore this)
└── secret.key      # Auto-generated Fernet key (never commit this!)
```

## Validation Rules
| Field       | Rules                                      |
|-------------|---------------------------------------------|
| date        | YYYY-MM-DD format, not in the future       |
| category    | Must be from predefined list               |
| amount      | Positive float, max ₹10,00,000             |
| description | Non-empty, max 200 characters              |

## Encryption
- All sensitive fields (`amount`, `description`, `note`) are encrypted using **Fernet symmetric encryption** before storage.
- Encryption key stored in `secret.key` — keep this safe!
- Data is decrypted only at read time.
