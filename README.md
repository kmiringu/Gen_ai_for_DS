# Gen AI for Data Science — Prompt Engineering Lab

## Overview

This lab explores how different prompting strategies produce different AI-generated solutions across three real-world data science scenarios. Each scenario documents the full prompt engineering process: initial prompt construction, generated code, follow-up refinements, and final working solutions.

## Scenarios

### 1. Retail Inventory Analysis
Analyzing inventory turnover at a retail chain. Calculates turnover rates, identifies slow-moving items, predicts stockouts, and visualizes patterns.

**Key techniques:** `pandas` aggregation, `np.where` for division-by-zero guards, matplotlib scatter plots with reference lines.

### 2. Website Analytics Debug
Debugging a user engagement function that produced impossible metrics (bounce rates > 100%, negative session times). Identifies root causes, fixes logic, adds data validation.

**Key techniques:** Two-step aggregation (within-group then across-group), data validation pipeline, `nunique` vs `count` distinction.

### 3. Customer Segmentation Query
SQL query (PostgreSQL) to segment active, high-value customers using CTEs and percentile calculations.

**Key techniques:** CTE-based query architecture, `PERCENTILE_CONT` vs `NTILE`, filter-early optimization, `CROSS JOIN` with single-row aggregate.

## How to Run

```bash
pip install pandas numpy matplotlib
jupyter notebook gen_ai_lab.ipynb
```

## Author

Ken Wanjiru — Moringa School Data Science Program
