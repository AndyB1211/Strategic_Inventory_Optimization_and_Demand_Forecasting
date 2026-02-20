# Strategic Retail Inventory Optimization & Demand Forecasting
> **Bridging the 73% Inventory Gap through Predictive Analytics**

## Project Overview
This project addresses a critical challenge in retail operations: the "Inventory Gap." By transitioning from stagnant historical stocking averages to a dynamic predictive model, I identified a systemic **73% under-stocking trend** across 5 regional stores. This solution provides a data-driven roadmap to capture previously missed revenue and optimize capital allocation.



## Key Results
* **Precision Inventory Shift:** Quantified a requirement for a **1.7x increase** in safety stock levels to meet true market demand velocity.
* **Forecasting Accuracy:** Achieved a **Mean Absolute Error (MAE) of 89.46 units**, providing a high-confidence foundation for automated replenishment.
* **Strategic Drivers:** 7-Day Sales Trends** as the primary predictors of demand variance.

## Visualizing the Impact: The Dumbbell Analysis
The chart below illustrates the shift from stagnant historical inventory (Grey) to optimized safety stock requirements (Blue). The "Gap" represents the unmet demand potential that this model aims to capture.

### Visualizing the Impact: The Dumbbell Analysis
![Inventory Gap Analysis](visuals/precision_visualizer.png)

### Regional Demand Volume
![Regional Demand Analysis](visuals/inventory_gap_analysis.png)

## Methodology & Technical Stack
To ensure real-world reliability, the project utilizes an ensemble-based analytical framework:

### 1. Advanced Feature Engineering
* **Temporal Dynamics:** Developed 1-day and 7-day sales lags and 7-day rolling means to capture short-term momentum.
* **Price Elasticity:** Calculated the "Price Delta" between internal store prices and competitor benchmarks to model price sensitivity.
* **Environmental Context:** Integrated weather and promotional data to account for external demand shocks.

### 2. Predictive Modeling
* **Architecture:** Utilized a **Random Forest Ensemble** to manage non-linear relationships and high-dimensional features.
* **Data Integrity:** Implemented strict feature-selection protocols to eliminate **Data Leakage**, ensuring the model does not "cheat" by seeing future-dated variables (like forecasted orders) during training.

## Project Structure
```bash
├── data/              
├── notebooks/          
 (Full Analysis)
├── visuals/            
├── requirements.txt    
└── README.md           

