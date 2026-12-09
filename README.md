# Instacart Market Basket Analysis

This project was developed as part of the **Massive Data Mining (Fall 2026)** course final project by Krish Gopani, Atharv Karbhari, and Chaitanya Ranware.

The project implements and compares three frequent itemset mining algorithms: **Apriori, PCY, and FP-Growth**, using the Instacart Online Grocery Shopping dataset. It evaluates their performance across different dataset sizes and minimum support thresholds.

## 1. Dataset Download

The project uses the Instacart Online Grocery Shopping dataset.

**Download the dataset from Kaggle:**

https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis

Download and extract the dataset. Place the following six CSV files directly inside the project's `data/` directory:

- `aisles.csv`
- `departments.csv`
- `orders.csv`
- `order_products__prior.csv`
- `order_products__train.csv`
- `products.csv`

Do not place these files inside an additional nested folder.

## 2. Environment Setup

The project uses Python and Jupyter notebooks.

From the project root, activate your Python virtual environment and install the required dependencies. Then launch Jupyter:

```bash
jupyter notebook
```

Open the notebooks from the `src/` directory.

## 3. Execution Order

Run the notebooks in the following order. Execute all cells in each notebook before proceeding to the next one.

| Order | Notebook | Purpose |
|---|---|---|
| 1 | `01_data_preprocessing.ipynb` | Prepares the Instacart data and generates the basket dataset. |
| 2 | `02_exploratory_analysis.ipynb` | Performs exploratory analysis of the dataset. |
| 3 | `03_apriori.ipynb` | Implements and runs the Apriori algorithm. |
| 4 | `04_pcy.ipynb` | Implements and runs the PCY algorithm. |
| 5 | `05_fp_growth.ipynb` | Runs FP-Growth for comparison. |
| 6 | `06_association_rules.ipynb` | Generates and evaluates association rules. |
| 7 | `07_benchmarking.ipynb` | Runs performance and support-threshold benchmarks. |
| 8 | `final_results.ipynb` | Consolidates the final experimental results. |
| 9 | `final_results_figures.ipynb` | Generates figures used to present the results. |

## 4. Generated Outputs

Running the notebooks generates files in the following directories:

- `data/samples/` – Sampled basket datasets used in the experiments.
- `data/processed/` – Processed baskets, frequent itemsets, association rules, and benchmark results.

The generated outputs can be recreated by executing the notebooks in the specified order, starting with the original Kaggle dataset.

## 5. Reproducibility

The experiments use deterministic sampling with a fixed random seed. The same input dataset and execution environment should allow the generated samples, frequent itemsets, association rules, and benchmark results to be reproduced.

### IMPORTANT NOTE
The data folder contains truncated generated data for the sake of submission which is a sample of the generated outputs on the original system.
The original dataset must still be downloaded to see the generation in action.