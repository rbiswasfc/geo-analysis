# Geochemical Analysis of Sediment Core X-32

## What is this analysis?

This document analyzes elemental concentration data from a sediment core. Sediment cores are vertical samples extracted from lake or ocean floors — each layer represents a different time period, with deeper layers being older.

We have measurements of 13 chemical elements at 167 different depths. The question: **What patterns exist in this data, and how do they change through time?**

With 13 variables, direct visualization is impractical. We use **Principal Component Analysis (PCA)** to find the main patterns.

---

## The Data

**Source:** Sediment core X-32
**Samples:** 167 (after removing incomplete records)
**Depth range:** 825–1685 cm
**Elements (13):** Al, Zn, Pb, Cd, B, Mg, Ga, Ca, Sr, Ba, Na, Li, K

---

## Step 1: Understanding Element Distributions

Before any analysis, we need to see what we're working with.

![Element Distributions](figures/01_boxplot.png)

**What this shows:** Each box represents the range of concentrations for one element across all 167 samples. The box spans the middle 50% of values; whiskers extend to typical range; dots are outliers.

**Key observations:**

- **Scales vary enormously.** Ca and Al are measured in hundreds of thousands, while Cd is in single digits. If we analyzed raw values, Ca would dominate everything simply because its numbers are bigger.

- **Outliers exist.** Several elements have samples that fall far outside the typical range. These could be measurement issues or real anomalies worth investigating.

- **Distributions are skewed.** Most elements pile up at lower values with a tail stretching toward high values. This is typical for concentration data (you can't go below zero, but there's no upper limit).

**Implication:** We need to transform and standardize the data before analysis.

---

## Step 2: How Do Elements Relate to Each Other?

If all 13 elements varied independently, we'd have 13 separate stories. But elements often move together — when one goes up, others go up too. A correlation matrix reveals these relationships.

![Correlation Matrix](figures/02_correlation.png)

**How to read this:** Each cell shows the correlation between two elements. Red (+1) means they increase together perfectly. Blue (-1) means one increases as the other decreases. White (0) means no relationship.

The elements have been reordered by a clustering algorithm so that similar elements are adjacent. This makes patterns easier to see.

**What we observe:**

Three groups emerge:

| Group | Elements | Pattern |
|-------|----------|---------|
| **Group 1** | Mg, Ca, K, Na, Al | Strong positive correlations (red block in upper left). When one is high, the others tend to be high too. |
| **Group 2** | Zn, Pb, Sr | Another correlated cluster. |
| **Group 3** | B, Ga, Cd, Li | More variable relationships, some negative correlations with Group 1. |

**What this means:** The 13 elements don't tell 13 independent stories. Elements within a group rise and fall together, suggesting they're controlled by common factors. PCA will identify these shared patterns.

---

## Step 3: Principal Component Analysis

### What is PCA?

Imagine you measured both height and arm span for 100 people. These measurements are correlated — tall people have longer arms. You could describe each person with two numbers, but really there's one main pattern: "body size." A second, smaller pattern might be "proportions" (long-armed vs. short-armed for a given height).

PCA finds these underlying patterns automatically. It takes correlated variables and creates new, uncorrelated "components" that capture the main sources of variation.

### Preparing the Data

Before PCA, we:

1. **Log-transformed** the concentrations. This reduces the influence of extreme values and handles the skewed distributions.

2. **Standardized** each element to have mean=0 and standard deviation=1. This ensures all elements contribute equally, regardless of their original scale.

### Results: Four Components Capture 76% of Variation

| Component | Variance Explained | Cumulative |
|-----------|-------------------|------------|
| PC1 | 39.4% | 39.4% |
| PC2 | 17.3% | 56.7% |
| PC3 | 10.4% | 67.1% |
| PC4 | 9.4% | 76.5% |

The first component alone explains 39% of all variation in the data. By the fourth component, we've captured over three-quarters of the total variance. The remaining 9 components explain only noise and minor variations.

---

## Step 4: What Do the Components Mean?

Each component is defined by "loadings" — weights that show how much each element contributes.

![PCA Loadings](figures/03_loadings.png)

**How to read this:** Bars extending right (blue) mean the element increases when the component score increases. Bars extending left (red) mean the element decreases. Dashed lines at ±0.3 mark the threshold for "meaningful" contribution.

### Component Interpretations

**PC1 (39% of variance): Major Elements Moving Together**

All the major elements (Mg, Na, K, Ca, Al, Sr) have positive loadings around 0.3–0.4. None have negative loadings.

- When PC1 is high → all major elements are elevated
- When PC1 is low → all major elements are depleted

This component captures samples that are generally "element-rich" vs. "element-poor" across the major element suite.

**PC2 (17% of variance): A Contrast**

- Positive loadings: Zn (0.42), Pb (0.36), Sr (0.34)
- Negative loadings: Al (-0.35), Na (-0.33)

This component separates samples into two types:
- High PC2: enriched in Zn and Pb, depleted in Al and Na
- Low PC2: depleted in Zn and Pb, enriched in Al and Na

**PC3 (10% of variance): Trace Element Pattern**

- Positive loadings: Ga (0.57), Cd (0.56), B (0.33)

These three trace elements share a pattern that's independent of the major elements. When PC3 is high, Ga, Cd, and B are all elevated.

**PC4 (9% of variance): B and Li**

- Strong positive: B (0.70), Li (0.41)
- Negative: Pb (-0.35)

This captures variation in B and Li that isn't explained by earlier components.

---

## Step 5: Validation — Do These Patterns Hold Up?

PCA groups elements mathematically. But do elements with similar loadings actually behave similarly in the real data? Let's check by plotting individual elements against depth.

![Validation](figures/04_validation.png)

**Left panel — Zn vs Al:** These have opposite loadings on PC2 (Zn positive, Al negative). If PCA is working correctly, they should show different depth patterns. They do — Zn and Al clearly don't track together.

**Middle panel — B vs Li:** Both load positively on PC4. They should track together. They do — when B goes up, Li tends to go up.

**Right panel — Ca, Mg, K:** All load positively on PC1. They should move in parallel. They do — all three follow similar depth trends.

**Conclusion:** The PCA structure is real. Elements that PCA groups together actually co-vary in the depth record.

---

## Step 6: How Do Patterns Change with Depth?

This is the key output. Each panel shows one component's score plotted against depth. The faint line is raw data; the bold line is a 7-point moving average to highlight trends.

![Depth Profiles](figures/05_depth_profiles.png)

**How to read this:**

- **Depth increases downward** (deeper = older)
- **Zero line** (dashed) represents average composition
- **Positive scores** (right of zero) mean that sample is enriched in elements that load positively on that component
- **Negative scores** (left of zero) mean the opposite

**What we see:**

All four components show systematic variation with depth. This isn't noise — there's real structure in how element patterns change through the record.

- **PC1** shows broad swings between element-rich and element-poor conditions
- **PC2** shows intervals of high Zn/Pb enrichment alternating with low
- **PC3 and PC4** show their own distinct patterns

The specific interpretation of *what caused* these changes requires additional context: Where is this core from? What's the age model? What regional events might be recorded? That interpretation is beyond what the data alone can tell us.

---

## Summary

### What we found

1. **The data has structure.** 13 elements reduce to 4 main patterns explaining 76% of variance.

2. **Elements group by correlation:**
   - Major elements (Mg, Ca, K, Na, Al) move together
   - Zn and Pb vary opposite to Al and Na
   - Trace elements (Ga, Cd, B, Li) have distinct patterns

3. **Patterns change systematically with depth.** The element composition at different depths isn't random — there are trends and transitions in the record.

### What we don't know from this analysis

- **What processes drive these patterns.** PCA identifies correlations, not causes.
- **Why changes occur at specific depths.** That requires dating and regional context.
- **Whether signals are original or altered.** Post-depositional changes can modify element distributions.

### Next steps for interpretation

- Age model to convert depth to time
- Regional geological context
- Comparison with other environmental proxies
- Domain expertise in sediment geochemistry
