# Implementation Plan — Instacart Market Basket Analysis

**CS550 Massive Data Mining | Krish Gopani, Atharv Karbhari, Chaitanya Ranware**
## What we're building

Find grocery products that are bought together, while testing how frequent-pair algorithms perform under limited memory. We'll implement **Apriori** and **PCY** ourselves, use **FP-Growth** to check correctness, and compare runtime, memory, and minimum feasible support. We'll also generate association rules using support, confidence, and lift.

## Current progress

- Dataset downloaded; `src/01_data_preprocessing.ipynb` completed.
- `data/processed/baskets.csv` contains one order per row with unique, sorted product IDs.
- Full run: **3,214,874 baskets**, **49,677 products**, **10.09 products per basket** on average.
- The 10,000-order test file contains the **first** orders, not a random benchmark sample.

Notebooks run from `src/`, so data paths start with `../data/`. Keep large CSVs out of Git.

## Work plan

| When | Work | What should be ready |
|---|---|---|
| Days 1–3 | Finish preprocessing checks, explore baskets and product frequencies, create fixed-seed order samples | EDA notebook, samples, initial plots |
| Days 4–5 | Implement Apriori: frequent singles, candidate pairs, exact counts | `apriori.py`, manual tests |
| Days 6–7 | Implement PCY: hashed buckets, bitmap, filtered pair counts | `pcy.py`, same pairs as Apriori |
| Days 8–11 | Verify with FP-Growth; benchmark both algorithms | Runtime, memory and candidate-count graphs |
| Days 12–13 | Generate association rules with product names | Support, confidence, lift table |
| Days 14–16 | Report, slides, demo and rehearsal | Final deliverables |

## How we'll compare the algorithms

Use the **same baskets and support threshold** for each comparison. Test 10%, 25%, 50%, and 100% of orders, lowering support until time or memory becomes limiting. Track runtime, peak process memory, frequent items/pairs, and candidate counts; for PCY, also track buckets and bitmap rejections. Choose a fixed memory budget and repeat timed runs where possible.

Apriori and PCY must return **identical frequent pairs and counts**. FP-Growth is a reference, not a third algorithm to build. Avoid a dense orders-by-products matrix.