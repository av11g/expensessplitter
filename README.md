# 💸 SplitWise — Expense Splitter

A full-stack expense splitting application with:
- **Frontend**: HTML + CSS + Vanilla JS (dark, modern UI)
- **Backend**: Python Flask REST API
- **Database**: SQLite (via Python's built-in `sqlite3`)

---

## 🚀 Setup & Run

### 1. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 2. Start the Flask backend

```bash
python app.py
```

The API will start at `http://localhost:5000`

### 3. Open the frontend

Open `index.html` in your browser — that's it!

> ⚠️ Make sure the backend is running before opening the frontend.

---

## ✨ Features

- **Create Groups** — e.g. "Goa Trip", "Flat Expenses"
- **Add Members** — any number of people per group
- **Log Expenses** — who paid, how much, description
- **Equal Split** — automatically divide among all members
- **Custom Split** — specify exact amounts per person
- **Settlement Calculator** — minimal transactions to settle all debts
- **Delete Expenses / Groups** — full CRUD support

---

## 🧮 How Settlement Works

The app uses a **greedy debt simplification algorithm**:

1. Compute each person's net balance (paid - owed)
2. Separate into creditors (+) and debtors (-)
3. Greedily match largest debtor with largest creditor
4. Minimizes the number of transactions needed

---

## 📁 File Structure

```
expense_splitter/
├── app.py            ← Flask backend + SQLite logic
├── index.html        ← Complete frontend (HTML/CSS/JS)
├── requirements.txt  ← Python dependencies
└── README.md
```

The SQLite database `expense_splitter.db` is auto-created on first run.
