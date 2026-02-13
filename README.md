# Dynamic Pricing Intelligence System

## Business Problem
Retail companies frequently rely on intuition or competitor pricing rather than data-driven decisions.  
This often leads to underpricing (lost revenue) or overpricing (lost demand).

This project develops a pricing recommendation system that analyzes customer demand behavior and suggests optimal pricing to maximize revenue.

---

## Objective
Measure customer price sensitivity and determine revenue-maximizing prices across product categories using demand elasticity modeling.

---

## Dataset
Retail transaction dataset containing:
- Transaction Date
- Product Category
- Quantity Sold
- Price per Unit
- Total Amount

---

## Tools & Technologies
- Python (Pandas, NumPy)
- Exploratory Data Analysis
- Price Elasticity Modeling
- Revenue Simulation
- Kaggle Notebook

---

## Methodology

### 1. Data Preparation
- Converted date fields into time features
- Created revenue metrics
- Aggregated transaction-level data into daily demand

### 2. Demand Analysis
- Examined relationship between price and quantity sold
- Identified behavioral purchasing patterns

### 3. Elasticity Modeling
- Calculated percentage change in demand vs price
- Measured customer sensitivity across categories

### 4. Revenue Simulation
- Tested multiple pricing scenarios
- Selected revenue-maximizing price point per category

---

## Key Findings
- All categories showed relatively inelastic demand
- Existing pricing was below optimal revenue level
- Price increases improved projected revenue
- Electronics category showed highest revenue opportunity

---

## Business Recommendations
- Gradually increase base prices instead of heavy discounting
- Use bundle offers rather than price cuts
- Maintain premium positioning for high-value categories

---

## Output
Generated pricing recommendation dataset containing:
- Current average price
- Optimal price
- Expected revenue impact

---

## Project Files
- dynamic_pricing_analysis.ipynb → complete analysis
- pricing_recommendations.csv → final recommendations
- processed_daily_data.csv → transformed dataset

---

## Dashboard Preview
![Dashboard](dashboard_preview.png)

---

## Data Source
Dataset obtained from Kaggle Retail Sales Dataset and used for educational and analytical purposes.
