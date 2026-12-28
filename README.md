# Re# 🍔 Restaurant Customer Analytics Dashboard

A three-page Power BI dashboard that analyses food court customer survey responses to understand satisfaction, spending, offers and payment habits, and turns them into practical recommendations.

> **Sample:** 50 survey responses (26–27 November 2026). The sample is small, so treat the findings as indicative.

## 📌 Objectives

- Measure overall customer satisfaction and ratings
- Compare outlets, food types and price ranges
- Understand which offers customers respond to
- Identify problem areas and suggest improvements

## 🖼️ Dashboard Preview

### 1. Overview
![Overview](images/overview.png)

### 2. Customer Behavior Analysis
![Customer Behavior Analysis](images/customer-behavior.png)

### 3. Conclusion & Insights
![Conclusion and Insights](images/conclusion.png)

## 📊 Key Metrics

| Metric | Value |
|---|---|
| Total responses | 50 |
| Average rating | 4.02 / 5 |
| Satisfied customers (rating ≥ 4) | 35 (70%) |
| UPI responses | 40 (80%) |
| Weekend responses | 30 (60%) |

## 🧭 Dashboard Pages

**Overview**
- KPI cards
- Responses by day and by food type
- Payment method split
- Average rating by outlet
- Outlet name filter

**Customer Behavior Analysis**
- Combo offer responses
- Price range distribution
- Discount analysis
- Average rating by outlet
- Brand type filter

**Conclusion & Insights**
- Top 3 problems, top 3 positives and recommendations

Buttons on each page let you move between the three views.

## 🔍 Insights

### Positives
1. **Satisfaction is healthy:** the average rating is 4.02, 70% are satisfied and no rating is below 3.
2. **Buy 1 Get 1 is the best-rated offer:** 4.34 average, 91% satisfied.
3. **Indian food rates higher than fast food:** 4.25 average and 82% satisfied, against 3.96 and 66%.

### Problems
1. **Weekdays are weaker:** 55% satisfied (3.81 average), against 80% on weekends (4.16).
2. **Percentage discounts underperform:** 3.69 average, 50% satisfied.
3. **Higher price ranges feel poor value:** satisfaction is 45% at 301–400 and 40% at 401–500, against 82% at 201–300.

## 💡 Recommendations

1. Run weekday Buy 1 Get 1 or combo deals, and check service speed on those days.
2. Replace percentage discounts with Buy 1 Get 1 and combo offers.
3. Add value combos or smaller portions in the 301–500 price range.
4. Promote Indian food outlets and widen menu variety beyond fast food.

## 🍽️ Data Overview

| Food type | Responses (approx.) |
|---|---|
| Fast food | 35 |
| Indian food | 11 |
| Bakery & snacks | 3 |
| Chinese food | 1 |

**Outlets include:** Chicking, Domino's, Farsa, Farsa Biriyani, KFC, McDonald's, Nesto, Popeyes and Subway.

## 🛠️ Tools Used

- **Power BI Desktop:** data modelling and visualisation
- **Survey data:** customer responses

## 📁 Repository Structure

```
├── images/
│   ├── overview.png
│   ├── customer-behavior.png
│   └── conclusion.png
├── Restaurant_Customer_Analytics.pbix
└── README.md
```

## 🚀 How to Use

1. Clone or download this repository.
2. Open `Restaurant_Customer_Analytics.pbix` in Power BI Desktop.
3. Use the navigation buttons and filters to explore the data.

## ⚠️ Limitations

- Small sample collected over two days
- Some groups have very few responses, so comparisons between them are not reliable
- Some responses list more than one outlet or brand type (for example "KBC, Farsa")
- The results show patterns, not proof of causesal-World-Project
