# Customer Segmentation — Cluster Analysis & Multidimensional Scaling (MDS)

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=flat&logo=microsoft-excel&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-Customer%20Analytics-8A2BE2?style=flat)
![Method](https://img.shields.io/badge/Method-K--Means%20%7C%20MDS-0078D4?style=flat)
![Status](https://img.shields.io/badge/Status-Complete-2ea44f?style=flat)

## Overview

This project applies two advanced unsupervised analytics techniques — **K-Means Cluster Analysis** and **Multidimensional Scaling (MDS)** — to airline customer rating data. The goal: identify distinct customer segments and build a perceptual map showing how customers perceive competing airlines across key service dimensions.

Applied across both a standalone homework analysis and a full exam case study (Rhiney Custom Apparel and Natural Soap), demonstrating method versatility across industries.

---

## Datasets

### Airline Customer Ratings (Cluster + MDS)
Customer ratings across 6 dimensions:
- Cost
- Flight Availability
- Likelihood of Delays
- Loyalty Program Quality
- Tiered Seating Options

### Exam Datasets
- **Rhiney Custom Apparel** — Customer segmentation for product line decisions
- **Natural Soap Company** — Soap product conjoint + cluster analysis for market positioning

---

## Analysis Performed

### Part 1 — K-Means Cluster Analysis
- Ran a **4-cluster solution** on customer rating data
- Profiled each cluster by average attribute scores
- Named and interpreted each segment (e.g., "Price-Sensitive Loyalists," "Premium Experience Seekers")
- Provided strategic recommendations for which segments to prioritize

### Part 2 — Multidimensional Scaling (MDS)
- Built correlation table across all customers
- Converted correlations to dissimilarity matrix (1 – r)
- Ran MDS to reduce to 2-dimensional perceptual space
- Plotted perceptual map showing relative positioning of airlines
- Interpreted axes to identify underlying perceptual dimensions (e.g., Axis 1: Cost vs. Premium, Axis 2: Reliability vs. Flexibility)

---

## Key Outputs

| Output | Description |
|--------|-------------|
| Cluster profiles | 4 distinct customer segments with attribute means |
| Segment recommendations | Strategic guidance per cluster |
| Correlation matrix | Full customer × customer similarity table |
| MDS perceptual map | 2D positioning of airlines in customer perception space |
| Axis interpretation | Business meaning of each perceptual dimension |

---

## Sample Finding

> Cluster 3 (high loyalty program score, low cost sensitivity) represents premium frequent flyers — the highest-CLV segment. Airlines should protect this group with dedicated service tiers rather than competing on price, as price reductions disproportionately attract Cluster 1 (price-only switchers) at margin cost.

---

## Skills Demonstrated

- Unsupervised machine learning: K-Means clustering
- Dimensionality reduction: Multidimensional Scaling (MDS)
- Customer analytics: Segmentation, profiling, strategic interpretation
- Excel: Matrix operations, correlation calculations, scatter chart visualization
- Business communication: Translating statistical outputs into actionable strategy

---

## Tools Used

- Microsoft Excel (cluster calculations, MDS matrix operations, perceptual map charting)

---

## Related Projects

- [Conjoint Analysis — Product Feature Valuation](#)
- [Customer Lifetime Value (CLV) Modeling](#)
