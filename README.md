# banking-system-sqlserver[README.md](https://github.com/user-attachments/files/25359309/README.md)
# 🏦 SQL Banking System

A production-style **pure SQL project** built on **Microsoft SQL Server** that simulates real-world banking operations. No frontend — all business logic, reporting, and data processing is handled entirely through SQL.

> **Level:** 2+ Years Experience | **Database:** SQL Server | **Tool:** SSMS

---

##  Project Highlights

- 7 relational tables with proper foreign key constraints
- 100+ sample transactions with realistic banking data
- Full coverage of all major SQL concepts used in production
- 20 interview-level practice queries solved from scratch

---

##  Tech Stack

| Tool | Purpose |
|---|---|
| Microsoft SQL Server (Developer Edition) | Database engine (free) |
| SSMS (SQL Server Management Studio) | Write & execute all queries |
| Git + GitHub | Version control & portfolio showcase |
| dbdiagram.io | ER Diagram visualization |

---

##  Database Schema

```
branches      → branch_id, branch_name, location
customers     → customer_id, full_name, email, phone, branch_id
accounts      → account_id, customer_id, account_type, balance, status
transactions  → txn_id, from_acc_id, to_acc_id, amount, txn_type, txn_date
loans         → loan_id, customer_id, loan_amount, interest_rate, tenure_months
employees     → emp_id, full_name, role, salary, branch_id
audit_log     → log_id, action, table_name, changed_at, details
```

---

##  Folder Structure

```
sql-banking-system/
├── schema/
│   └── 01_create_tables.sql          # All 7 tables with constraints
├── data/
│   └── 02_insert_data.sql            # 30 customers, 100+ transactions
├── features/
│   ├── 03_joins.sql                  # INNER, LEFT, multi-table JOINs
│   ├── 04_views.sql                  # Customer portfolio, branch summary
│   ├── 05_indexes.sql                # Performance indexes
│   ├── 06_stored_procedures.sql      # Money transfer, account opening
│   ├── 07_functions.sql              # EMI calculator, interest calculator
│   ├── 08_triggers.sql               # Auto balance update, audit log
│   ├── 09_window_functions.sql       # Running balance, rank, LAG/LEAD
│   ├── 10_cte_temp_tables.sql        # Monthly reports, spending analysis
│   └── 11_pivot_case.sql             # Branch-wise pivot, loan category
├── acid/
│   └── 12_acid_transactions.sql      # BEGIN TRAN, COMMIT, ROLLBACK
├── interview_questions/
│   └── 13_practice_queries.sql       # 20 real interview questions solved
└── README.md
```

---

## SQL Features Covered

| Feature | File | What's Built |
|---|---|---|
| JOINs | `03_joins.sql` | Customer + Account + Transaction reports |
| Views | `04_views.sql` | Portfolio view, branch summary view |
| Indexes | `05_indexes.sql` | Email, account, date, composite indexes |
| Stored Procedures | `06_stored_procedures.sql` | Fund transfer SP with TRY/CATCH |
| Functions | `07_functions.sql` | EMI calculator, simple interest UDF |
| Triggers | `08_triggers.sql` | Balance auto-update, audit logging |
| Window Functions | `09_window_functions.sql` | Running balance, RANK, LAG/LEAD |
| CTE & Temp Tables | `10_cte_temp_tables.sql` | Monthly spending, above-avg customers |
| Pivot & CASE | `11_pivot_case.sql` | Branch-wise account pivot, loan status |
| ACID Transactions | `12_acid_transactions.sql` | Full transfer with ROLLBACK on failure |

---

## ⚙️ How to Run

**Step 1 — Prerequisites**
- Install [SQL Server Developer Edition](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) (free)
- Install [SSMS](https://aka.ms/ssmsfullsetup)

**Step 2 — Clone the repo**
```bash
git clone https://github.com/yourusername/sql-banking-system.git
```

**Step 3 — Run scripts in order inside SSMS**
```
1. schema/01_create_tables.sql       ← Creates database + all 7 tables
2. data/02_insert_data.sql           ← Populates with sample data
3. features/03_joins.sql             ← Start exploring features
   ... and so on in order
```

**Step 4 — Open SSMS → New Query → Paste → Press F5**

---

## 🔍 Sample Interview Questions Solved

```sql
-- Top 3 transactions per customer
SELECT * FROM (
    SELECT c.full_name, t.amount, t.txn_type,
           ROW_NUMBER() OVER (PARTITION BY c.customer_id
                              ORDER BY t.amount DESC) AS rn
    FROM customers c
    JOIN accounts a ON c.customer_id = a.customer_id
    JOIN transactions t ON a.account_id = t.from_acc_id
) x WHERE rn <= 3;

-- Customers with balance above average
WITH avg_balance AS (
    SELECT AVG(balance) AS avg_bal FROM accounts
)
SELECT c.full_name, a.balance, ab.avg_bal
FROM customers c
JOIN accounts a ON c.customer_id = a.customer_id
CROSS JOIN avg_balance ab
WHERE a.balance > ab.avg_bal;

-- Month-over-month transaction growth
SELECT MONTH(txn_date) AS mo, SUM(amount) AS total,
       LAG(SUM(amount)) OVER (ORDER BY MONTH(txn_date)) AS prev_month
FROM transactions
GROUP BY MONTH(txn_date);
```

> See all 20 questions → [`interview_questions/13_practice_queries.sql`](interview_questions/13_practice_queries.sql)

---

## 📊 ER Diagram

> Generated using [dbdiagram.io](https://dbdiagram.io)

```
branches ──< customers ──< accounts ──< transactions
                       ──< loans
branches ──< employees
accounts ──< audit_log (via triggers)
```

---

## 📅 Build Timeline

| Phase | Work | Days |
|---|---|---|
| Phase 1 | Schema Design | Day 1-2 |
| Phase 2 | Sample Data | Day 3 |
| Phase 3 | 10 SQL Features | Day 4-12 |
| Phase 4 | ACID Transactions | Day 13 |
| Phase 5 | Interview Questions | Day 14-15 |
| Phase 6 | Git & Documentation | Day 16 |

---

## 👤 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [linkedin.com/in/yourprofile](https://linkedin.com/in/yourprofile)

---

⭐ If you found this project helpful, feel free to star the repo!
