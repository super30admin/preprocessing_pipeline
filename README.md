# Data Preprocessing Pipelines — FAANG-Level Hands-On (sklearn)

**Goal:** Make preprocessing *correct and repeatable* using `Pipeline` + `ColumnTransformer`, while avoiding the most common leakage bugs.

**Outcome:** Students can:
- build end-to-end sklearn pipelines for mixed-type data,
- handle missing values, scaling, and one-hot encoding correctly,
- use CV without leakage,
- debug common pipeline mistakes (wrong dtypes, unseen categories, fit on full data).

---

# How to Start

1. **Fork** this repository.  
2. Open `prep_student_lab.ipynb` in **Google Colab**.  
3. Complete all **TODO** sections.  
4. **Restart runtime → Run All** cells.  
5. Push changes and submit a **Pull Request**.  

⚠️ **Do NOT edit notebooks directly on GitHub.**

---

## Lab Rules (FAANG Style)

- ✅ No preprocessing outside the pipeline
- ✅ Use CV with pipelines (preprocess is fit inside each fold)
- ✅ Treat leakage as a severity-0 bug
- ✅ Keep features + transformations explicit and auditable

---

# Dataset

Primary: **Customer Churn** at `data/churn/churn.csv` (same path as Week 5 Day 4).  
Fallback: synthetic churn-like dataset so the notebook always runs.

---

## Section 1 — Load data + define target

### Task 1.1: Robustly parse `Churn` (Yes/No or 0/1)

---

## Section 2 — Build preprocessing with ColumnTransformer

### Task 2.1: Numeric pipeline

- impute (median)
- scale (StandardScaler)

### Task 2.2: Categorical pipeline

- impute (most_frequent)
- one-hot (handle_unknown='ignore')

**FAANG Gotcha:**

- If you don’t set `handle_unknown='ignore'`, production can crash on unseen categories.

---

## Section 3 — End-to-end model pipeline

### Task 3.1: Pipeline(LogReg)

Evaluate with CV.

---

## Section 4 — Leakage demo

### Task 4.1: Wrong vs right preprocessing

Show how fitting preprocess on full data inflates CV.

---

## Submission Expectations

- Working preprocessing pipeline
- CV metrics reported
- Short writeup of leakage demo

---

## FAANG Interview Evaluation Rubric

| Skill                           | Evaluated |
|--------------------------------|-----------|
| Leakage avoidance               | ✅        |
| Correct preprocessing pipelines | ✅        |
| Robustness (unknown categories) | ✅        |
| Experiment discipline           | ✅        |
| Communication clarity           | ✅        |

---

## Stretch Problems (Optional)

- Add `SimpleImputer(add_indicator=True)` and compare
- Add `class_weight='balanced'` and compare PR-AUC
- Compare LogisticRegression vs LinearSVC within the same pipeline
