# Smart Expense Tracker with Fraud Detection

Track income and expenses, categorise transactions automatically, see where your money goes, forecast next month's spending, and get warned about suspicious transactions and budget overruns.

| Layer | Tech |
| --- | --- |
| Frontend | React 18, Vite, Tailwind CSS, Recharts, Lucide icons |
| Backend | Python, Flask, Flask-CORS (REST API) |
| Database | SQLite via SQLAlchemy (swap to PostgreSQL with one environment variable) |
| ML / analytics | Pandas, scikit-learn, Matplotlib, joblib |

## What the machine learning does

| Feature | Model |
| --- | --- |
| Auto-categorisation | `TfidfVectorizer` (character n-grams) + `LogisticRegression`, trained on sample merchant descriptions. Low-confidence guesses fall back to "Other". You can always override the category manually. |
| Fraud / anomaly detection | `IsolationForest` over amount, log amount, deviation from your usual spend (per merchant, or per category for new merchants), hour of day, weekend, transactions per day and per hour, and first-time merchant. Each flagged transaction gets a 0-100 score (50 is the decision line) and plain-language reasons. |
| Next-month forecast | `Ridge` regression on completed monthly totals, per category and overall, with a likely range. Unreviewed suspicious transactions are excluded so they do not distort the trend. |

## Requirements

- Python 3.10 or newer
- Node.js 18 or newer
- VS Code (any editor works)

## Run it in VS Code

Open the `smart-expense-tracker` folder in VS Code (File, Open Folder), then open the integrated terminal with Ctrl+` (Cmd+` on macOS).

### 1. Backend (terminal 1)

macOS / Linux:

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Windows (PowerShell):

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

If PowerShell blocks activation, run `Set-ExecutionPolicy -Scope Process Bypass` first. On Windows Command Prompt use `.venv\Scripts\activate.bat`.

On first launch the backend creates `expense_tracker.db`, trains and saves the models in `backend/models/`, and seeds about 400 transactions: six full months plus the current month, with nine deliberate anomalies. It then serves the API at http://127.0.0.1:5000. Check http://127.0.0.1:5000/api/health in a browser.

### 2. Frontend (terminal 2)

Click the `+` in the terminal panel to open a second terminal, then:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. The dev server proxies `/api` to Flask, so no extra configuration is needed.

### 3. Test the fraud detection

The seeded data already contains flagged transactions: a $2,450 purchase at 3 AM, a $1,899 jewelry charge at 2 AM, four rapid charges at 11 PM, an overseas wire transfer, and others. They appear in the red banner on the Dashboard and in Transactions (tick "Needs review only").

To test a live transaction, click **Add transaction** and enter:

| Field | Value |
| --- | --- |
| Type | Expense |
| Amount | `4999` |
| Date and time | today, at `03:30` |
| Merchant | `UNKNOWN OFFSHORE ELECTRONICS` |
| Payment method | Credit Card |
| Category | Detect automatically |

After you save, a red toast reports a suspicious score and the reasons (amount far above your usual spend, unusual hour, first purchase from this merchant). The transaction also appears in the Dashboard banner. Click **This was me** to mark it safe.

For a normal comparison, add `Starbucks` for `6.50` at about 8:30 AM. It should score as normal.

Or call the API directly:

```bash
curl -X POST http://127.0.0.1:5000/api/transactions \
  -H "Content-Type: application/json" \
  -d '{"type":"Expense","amount":4999,"merchant":"UNKNOWN OFFSHORE ELECTRONICS","payment_method":"Credit Card","occurred_at":"2026-01-01T03:30"}'
```

Change the date to today first so the transaction lands in the current month. The response has `is_anomaly`, `anomaly_score` and `anomaly_reasons`.

### Debugging in VS Code

`.vscode/launch.json` has two configurations: **Backend: Flask API (debug)** and **Frontend: open in Chrome**. Select the Python interpreter in `backend/.venv` first (Ctrl+Shift+P, "Python: Select Interpreter").

## Budgets and alerts

On the Budgets page set an overall monthly limit and limits per category. The dashboard shows a yellow alert when spending reaches 80% of a limit and a red alert at 100%. Alerts update after every add, edit or delete. The seeded budgets are set so that some alerts show straight away.

## API reference

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Status check |
| GET / POST | `/api/transactions` | List (filters: `type`, `category`, `search`, `month=YYYY-MM`, `flagged=true`) or create |
| GET / PUT / DELETE | `/api/transactions/<id>` | Read, update, delete |
| POST | `/api/transactions/<id>/review` | `{"action":"safe"}` or `{"action":"flag"}` |
| POST | `/api/categorize` | `{"description":"Uber Eats"}` returns category, confidence, alternatives |
| GET | `/api/dashboard?month=YYYY-MM` | Everything the dashboard needs |
| GET | `/api/analytics?month=YYYY-MM` | Trends, category history, forecast |
| GET | `/api/forecast` | Next-month forecast |
| GET / PUT | `/api/budgets` | Budget status, upsert a budget |
| DELETE | `/api/budgets/<id>` | Remove a budget |
| GET | `/api/alerts` | Open alerts (`?kind=fraud` or `budget`) |
| POST | `/api/alerts/<id>/dismiss` | Dismiss an alert |
| POST | `/api/ml/retrain` | Retrain both models and rescore all transactions |
| GET | `/api/reports/monthly?month=YYYY-MM[&download=1]` | Matplotlib report as PNG |

## Configuration

- **Currency:** edit `CURRENCY` in `frontend/src/utils.js` (for example `"EUR"`). Backend report images use `$`.
- **PostgreSQL:** `pip install psycopg2-binary`, then set `DATABASE_URL=postgresql+psycopg2://user:password@localhost:5432/expenses` before `python app.py`.
- **Start fresh:** stop the backend, delete `backend/expense_tracker.db`, and start it again. Or run `python seed_data.py --reset` from `backend/`.
- **Deploying the frontend separately:** build with `npm run build` and set `VITE_API_URL` to your API's `/api` URL.
- **Fraud sensitivity:** change `contamination` in `FraudDetector.train` in `backend/ml_models.py` (default 0.025). Higher flags more transactions.

## Project layout

```
smart-expense-tracker/
├── backend/
│   ├── app.py            Flask routes, alerts, startup
│   ├── database.py       SQLAlchemy models (Transaction, Budget, Alert)
│   ├── ml_models.py      Categoriser, IsolationForest, forecaster
│   ├── analytics.py      Pandas aggregations, Matplotlib report
│   ├── seed_data.py      Realistic data plus anomalies
│   ├── requirements.txt
│   └── models/           Saved .pkl models (created on first run)
├── frontend/
│   └── src/ (App.jsx, api.js, components/, pages/)
├── .vscode/launch.json
└── README.md
```

## Troubleshooting

- **"Can't reach the backend" in the browser:** the Flask server is not running. Start it in terminal 1.
- **Port 5000 in use (macOS AirPlay Receiver):** change the port in the last line of `backend/app.py` and the proxy target in `frontend/vite.config.js`.
- **Fonts look different offline:** the UI loads Google Fonts and falls back to system fonts without internet.
