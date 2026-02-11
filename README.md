# Customer Purchase Probability Analysis
Notebook Link:https://www.kaggle.com/code/surajtheanalyst/customer-purchase-behavior-analysis
Dataset Link:https://www.kaggle.com/datasets/carrie1/ecommerce-data
## Objective
To apply probability theory to understand customer purchasing behavior using real transactional e-commerce data.

The goal is to compute marginal and conditional probabilities and evaluate whether customer purchase volume influences repeat buying behavior.

---

## Dataset
UCI Online Retail Dataset  
Contains real UK-based e-commerce transaction data.

Why this dataset:
- Real transactional data
- Suitable for event-based probability modeling
- Allows customer-level behavioral analysis

---

## Workflow (With Rationale)

### 1. Data Cleaning
- Removed product returns (negative quantities)
- Removed missing customer IDs

---

### 2. Customer-Level Aggregation
Converted transaction-level data into customer-level metrics.

Why:
Probability events must be defined at the correct unit of analysis.

---

### 3. Event Definition
Event A: Customer is a repeat buyer  
Event B: Customer has high purchase quantity

Why:
Defining events clearly is fundamental to probability modeling.

---

### 4. Marginal Probability
Calculated P(A) and P(B)

Why:
Establishes baseline likelihood of each event.

---

### 5. Conditional Probability
Calculated P(A|B) and P(B|A)

Why:
Measures how probability changes when additional information is known.

---

### 6. Independence Testing
Compared P(A|B) with P(A)

Why:
Determines whether repeat behavior depends on purchase volume.

---

## Key Statistical Insight
Repeat customers are more likely to purchase higher quantities, indicating statistical dependence between purchase frequency and order volume.

---

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

---
