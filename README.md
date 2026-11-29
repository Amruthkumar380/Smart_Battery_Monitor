# Smart Battery Monitoring: A Machine Learning Approach to Status Classification
 
Classifying the charge status of Li-Ion EV batteries (**Fully Charged / Partially Charged / Needs Charging**) from sensor readings, with explainability analysis and business recommendations for fleet operations in Delhi.
 
**Team:** Hari, Varshitha, Priyavadhana, Amruth
 
---
 
## Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Repository Structure](#repository-structure)
- [Methodology](#methodology)
- [Results](#results)
- [Explainability](#explainability)
- [Key Insights](#key-insights)
- [Challenges and Proposed Solutions](#challenges-and-proposed-solutions)
- [How to Run](#how-to-run)
- [Limitations](#limitations)
---
 
## Overview
 
EV batteries are expensive, sensitive, and critical to performance. Smart sensors track voltage, current, temperature and charge level; this project turns that raw data into actionable intelligence.
 
**Tasks**
1. **Battery Status Classification:** classify batteries by current status from sensor-based electrical parameters.
2. **Insight Generation & Business Recommendations:** interpret patterns, explain what each status implies, and advise on battery state and maintenance.
## Dataset
 
Sensor readings from Li-Ion batteries (values are normalized). Target: `Battery Status`.
 
| Feature | Meaning |
|---|---|
| Voltage | Battery power at a moment |
| Current | Electricity flowing at a moment |
| Temperature | Battery heat level; high values can indicate damage or overuse |
| AverageVoltage | General power level over time (dropped, see below) |
| AverageCurrent | Long-term load (dropped, see below) |
| SOC | State of Charge, the "fuel gauge" |
| Battery Status | Label: Fully Charged, Partially Charged, Needs Charging |
 
## Repository Structure
 
| File | Description |
|---|---|
| `Automative_Data_.csv` | Dataset (CSV) |
| `Automotive_Data.mat` | Dataset (MATLAB format) |
| `Automotive_Project.mlx` | MATLAB Live Script: EDA and modelling |
| `Automotive_Problem_Statement.docx` | Problem statement |
| `Automative_Data.pptx` / `Automative_Data.pdf` | Project presentation |
| `table_for_accuracy.txt` | Model comparison table |
 
## Methodology
 
### 1. Exploratory Data Analysis
- **Correlation analysis:** AverageVoltage is highly correlated with Voltage (0.99) and AverageCurrent with Current (0.86), so both averages were dropped as redundant. SOC is also strongly correlated with Voltage (0.95).
- **Retained features:** Voltage, Current, Temperature, SOC.
- **Temperature:** bimodal, with most batteries running at high temperature.
- **SOC vs. status:** Fully Charged batteries have high SOC, while Partially Charged and Needs Charging have progressively lower SOC, which validates the labels.
### 2. Modelling
Seven classifiers were compared (MATLAB Classification Learner): Coarse Tree, Narrow Neural Network, Linear SVM, Logistic Regression, Default Fine Tree, Modified Fine Tree, Medium KNN.
 
**Why decision trees:** structured numeric data, clear feature-status relationship, small-to-medium dataset, native multi-class support, no feature scaling needed, and step-by-step explainable predictions.
 
**Why Fine Tree over Coarse Tree:** the Coarse Tree (only 3 splits) tends to confuse Partially Charged and Needs Charging batteries and cannot capture subtle variations in SOC, Voltage and Temperature. Misclassifying a "Needs Charging" battery carries operational risk.
 
### 3. Cost-Sensitive Tuning
A custom misclassification cost matrix was applied to produce the **Modified Fine Tree**:
 
| True \ Predicted | Fully Charged | Needs Charging | Partially Charged |
|---|---|---|---|
| **Fully Charged** | 0 | 5 | 10 |
| **Needs Charging** | 5 | 0 | 5 |
| **Partially Charged** | 20 | 2 | 0 |
 
- Partially Charged predicted as Fully Charged is penalized most (20), since it risks a battery being treated as full when it is not.
- Fully Charged predicted as Partially Charged costs 10, since it would trigger unnecessary charging.
- Needs Charging errors cost 5, as those counts were already low.
## Results
 
| Algorithm | Validation Accuracy (%) | Test Accuracy (%) |
|---|---|---|
| Coarse Tree | 91.4 | 87.3 |
| Narrow Neural Network | 89.5 | 86.7 |
| Linear SVM | 88.1 | 83.3 |
| Logistic Regression | 85.4 | 85.6 |
| Default Fine Tree | 87.3 | 81.1 |
| **Modified Fine Tree (final)** | **89.0** | **83.3** |
| Medium KNN | 89.2 | 85.6 |
 
**Final model: Modified Fine Decision Tree**
 
| Metric | Result |
|---|---|
| Validation accuracy | 89.0% |
| Test accuracy | 83.3% |
| ROC AUC | ~91% |
| Precision | ~89% (Fully), ~86.4% (Partially), ~93% (Needs Charging) |
| Recall | ~91% (Fully), ~89.65% (Partially), ~85% (Needs Charging) |
 
**Confusion matrix (validation) impact of cost tuning:** Partially Charged batteries misclassified as Fully Charged dropped from **17 to 10**, and correctly classified Partially Charged rose from 90 to 95.
 
> **Note:** The Coarse Tree scores higher on raw accuracy. The Modified Fine Tree was chosen for its better per-class behaviour on the costly confusions and for its explainability.
 
## Explainability
 
| Method | Findings |
|---|---|
| **Shapley** | SOC dominates in both trees. The Default Fine Tree also uses Temperature and Voltage meaningfully; the Modified Fine Tree relies almost entirely on SOC (Voltage has ~no importance). |
| **LIME** | Local, per-prediction view of feature contributions, compared for the Default and Modified trees on "Needs Charging" test samples. |
| **Partial Dependence (SOC)** | Modified tree is flatter and stable, sensitive mainly near full charge; Default tree shows sharper changes at both low and high SOC. |
 
**Trade-off:** the Modified Fine Tree is simpler and more interpretable, but its heavy reliance on SOC means accuracy could suffer if SOC readings are noisy.
 
## Key Insights
 
| Insight | Impact |
|---|---|
| High-SOC batteries are classified as Fully Charged | Confirms data quality and model alignment |
| Low SOC with moderate temperature often means Needs Charging | Helps prioritize maintenance |
| Temperature significantly influences battery health | Monitor heat as a preventive measure |
| Most batteries hold high voltage; a small group is lower | Early signal for partial or degraded batteries |
| Decision tree explains decisions step by step | Builds trust and adoption among business teams |
 
## Challenges and Proposed Solutions
 
| Challenge | Proposed Solution |
|---|---|
| Sudden EV battery failures on the road | Predictive analytics on historical temperature/voltage data with early driver alerts |
| Air pollution and dust damaging sensors | Dust-resistant sensor casings; frequent maintenance in heavy-pollution seasons |
| Difficulty tracking many fleet vehicles | Centralized fleet dashboard highlighting critical batteries first |
| Overheating of charging ports and connectors | Smart charging ports with thermal monitoring and auto-shutdown |
 
## How to Run
 
**Requirements:** MATLAB with the Statistics and Machine Learning Toolbox.
 
1. Clone the repository.
2. Open `Automotive_Project.mlx` in MATLAB.
3. Load the data from `Automotive_Data.mat` (or `Automative_Data_.csv`).
4. Run the live script to reproduce the EDA and models. Models can also be explored in the **Classification Learner** app.
## Limitations
 
- Test accuracy (83.3%) is lower than validation accuracy (89.0%), which indicates some overfitting.
- The Modified Fine Tree depends heavily on SOC; noisy SOC data would degrade predictions.
- Features are normalized, so values do not map directly to physical units.

 
