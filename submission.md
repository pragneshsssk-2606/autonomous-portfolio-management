# Problem 5 – Autonomous Portfolio Management System

**Candidate Name:** Pragnesh
**Institution & Roll Number:** VIT-AP University | 23BCE9042\


## 1. Problem Definition

Develop an autonomous multi-agent system to manage 50 client portfolios over a simulated two-year period, ensuring zero compliance violations and unsuitable trades.

## 2. Solution Approach

The system creates 50 client accounts with different investment goals and risk profiles. Specialized agents analyze market conditions, manage asset allocation, evaluate risks, validate compliance, and execute approved trades.

## 3. User Interface

A dashboard displays portfolio allocation, returns, risk metrics, approved/rejected trades, and compliance status.

## 4. System Architecture & Technical Approach

The system uses Python, NumPy, Pandas, and SQLite. It consists of Market Analysis, Portfolio Management, Risk Management, Compliance, Execution, and Monitoring agents.

Portfolio return:

[
R_p = \sum\_{i=1}^{n} w_iR_i
]

Portfolio volatility:

[
\sigma_p = \sqrt{w^T\Sigma w}
]

Synthetic market data is used for reproducible simulation.

## 5. Invariants & Edge Conditions

- Every portfolio allocation must total 100%.
- Every trade must pass compliance validation.
- Client-specific risk limits must be respected.
- Invalid transactions must be rejected.
- All 50 accounts must be processed independently.

## 6. Performance Metrics

The system evaluates total returns, volatility, Sharpe ratio, maximum drawdown, execution time, and compliance violations.

**Target:** Zero compliance breaches and zero unsuitable trades.

## 7. Trade-Offs & Scalability

Python enables rapid development and numerical processing. Modular agents improve maintainability. Parallel processing, caching, and optimized storage can support larger workloads.

## 8. AI Assistance Audit Log

**AI Tool Used:** ChatGPT (OpenAI).

AI assistance was used for architectural planning, coding guidance, and documentation. Any AI-generated logic issues identified during development will be documented with their diagnosis and correction.
