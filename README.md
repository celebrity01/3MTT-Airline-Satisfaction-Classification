# Logistic Regression – Airline Customer Satisfaction Prediction

## Project Overview

This project builds a **binomial Logistic Regression classifier** to predict airline customer satisfaction (satisfied vs. dissatisfied) using the Invistico Airline dataset of 129,880 survey responses. By identifying which flight experience features most strongly drive satisfaction, the model provides actionable intelligence for targeted operational investment.

**Key Finding:** **Inflight entertainment** is the single most powerful predictor of satisfaction (coefficient = 0.97), with an effect nearly 2.5× larger than any other positive driver. The model achieves **82.88% accuracy** with balanced precision and recall.

---

## Dataset Description

**File:** `Invistico_Airline.csv`

| Column | Type | Description |
|---|---|---|
| satisfaction | Categorical (target) | `satisfied` / `dissatisfied` |
| Customer Type | Categorical | `Loyal Customer` / `disloyal Customer` |
| Age | Integer | Customer age |
| Type of Travel | Categorical | `Personal Travel` / `Business travel` |
| Class | Categorical | `Business` / `Eco` / `Eco Plus` |
| Flight Distance | Integer | Flight distance in miles |
| Seat comfort | Integer (0-5) | Rating |
| Departure/Arrival time convenient | Integer (0-5) | Rating |
| Food and drink | Integer (0-5) | Rating |
| Gate location | Integer (0-5) | Rating |
| Inflight wifi service | Integer (0-5) | Rating |
| Inflight entertainment | Integer (0-5) | Rating |
| Online support | Integer (0-5) | Rating |
| Ease of Online booking | Integer (0-5) | Rating |
| On-board service | Integer (0-5) | Rating |
| Leg room service | Integer (0-5) | Rating |
| Baggage handling | Integer (0-5) | Rating |
| Checkin service | Integer (0-5) | Rating |
| Cleanliness | Integer (0-5) | Rating |
| Online boarding | Integer (0-5) | Rating |
| Departure Delay in Minutes | Integer | Delay in minutes |
| Arrival Delay in Minutes | Float | Delay in minutes (393 missing → median imputed) |

- **Observations:** 129,880 (0 rows dropped after median imputation)
- **Target split:** 54.7% satisfied / 45.3% dissatisfied

---

## Environment Setup

### Requirements

- Python 3.9+
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn

### Install

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### Run the Notebook

```bash
jupyter notebook logistic_regression_analysis.ipynb
```

---

## Classification Metrics

| Metric | Value | Interpretation |
|---|---|---|
| **Accuracy** | **82.88%** | 82.88% of all predictions are correct |
| **Precision** | **84.40%** | Of predicted satisfied, 84.40% truly were |
| **Recall** | **84.30%** | Of actual satisfied, 84.30% were identified |
| **F1-Score** | **84.35%** | Balanced harmonic mean of precision & recall |

### Confusion Matrix

|  | Predicted Dissatisfied | Predicted Satisfied |
|---|---|---|
| **Actual Dissatisfied** | TN = 9,544 | FP = 2,215 |
| **Actual Satisfied** | FN = 2,232 | TP = 11,985 |

---

## Top Feature Coefficients

### Top 5 Positive Drivers (Increase Satisfaction)

| Rank | Feature | Coefficient | Impact |
|---|---|---|---|
| 1 | Inflight Entertainment | +0.973 | 2.6× increase in satisfaction odds per SD |
| 2 | Seat Comfort | +0.392 | 1.5× increase per SD |
| 3 | On-board Service | +0.387 | 1.5× increase per SD |
| 4 | Checkin Service | +0.355 | 1.4× increase per SD |
| 5 | Ease of Online Booking | +0.334 | 1.4× increase per SD |

### Top 5 Negative Drivers (Decrease Satisfaction)

| Rank | Feature | Coefficient | Impact |
|---|---|---|---|
| 1 | Customer Type (Disloyal) | -0.725 | 52% reduction in satisfaction odds |
| 2 | Class (Economy) | -0.355 | 30% reduction vs. Business class |
| 3 | Type of Travel (Personal) | -0.350 | 30% reduction vs. Business travel |
| 4 | Departure/Arrival Convenience | -0.329 | 28% reduction per SD |
| 5 | Food and Drink | -0.296 | 26% reduction per SD |

---

## Strategic Business Takeaways

1. **Inflight Entertainment is the #1 Investment Priority** — Its coefficient (0.97) dwarfs all other features. A one-SD improvement in entertainment ratings multiplies satisfaction odds by 2.6×. This is the single highest-ROI operational lever available.

2. **Economy Class Needs Targeted Improvement** — Economy passengers are significantly less satisfied (coefficient = -0.35). Upgrading the Economy experience (seat comfort, amenities) will reach the largest passenger segment.

3. **Loyalty Programs Drive Satisfaction** — Disloyal customers have 52% lower odds of satisfaction. Frictionless enrollment and front-loaded benefits can convert disloyal travelers into satisfied loyalists.

4. **Core Service Touchpoints Compound** — Seat comfort, on-board service, check-in, and online booking each contribute meaningful positive coefficients. Coordinated improvements across all four would compound satisfaction gains.

5. **Delay Reduction Matters** — Arrival delays directly erode satisfaction (coefficient = -0.26). Operational efficiency and proactive delay communication are essential mitigation strategies.

---

## Repository Structure

```
3MTT-Airline-Satisfaction-Classification/
├── logistic_regression_analysis.ipynb     # Complete Jupyter Notebook
├── Invistico_Airline.csv                  # Source dataset
├── README.md                              # This file
├── confusion_matrix.png                   # Confusion matrix heatmap
└── feature_coefficients.png               # Top 20 feature coefficients chart
```

---

## License

This project is provided for educational and analytical purposes. No warranty is expressed or implied.
