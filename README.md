# Global Governance Quality & Economic Prosperity Analysis

A cross-sectional case study examining the structural association between global governance quality, political regimes, and national income using World Bank WGI/WDI datasets.

<div align="center">
  <img src="img/wgi_clustering_pca_gdp_final_callout_1.png" width="90%" alt="Institutional Clusters & Economic Prosperity">
  <p><em>Figure 1: Unsupervised WGI institutional clusters mapped against independent GDP per capita distributions.</em></p>
</div>

---

## 1. Machine Learning & Econometric Modeling
The core analytical engine of this project focuses on uncovering the hidden structure of global governance and its mathematical linkage to national prosperity without causing data leakage.

### Unsupervised Clustering & Institutional Capacity
Countries were clustered strictly on the basis of 6 Worldwide Governance Indicators (WGI)**—*Rule of Law, Government Effectiveness, Regulatory Quality, Control of Corruption, Political Stability, and Voice & Accountability*—completely excluding GDP metrics from the algorithm. 
* **Parameter Validation: Using the Elbow method and Silhouette analysis ($S = 0.35$), $K=3$ was mathematically validated as the optimal cluster count.
* Out-of-Sample Evaluation: When mapped against independent GDP per capita data, the resulting groups revealed a massive 9.3× median income gap between the "Fragile" and "Robust" governance clusters, confirmed by a highly significant Kruskal-Wallis test ($p < 0.001$).

<div align="center">
  <img src="img/decision_tree_tipping_points.png" width="90%" alt="Decision Tree Tipping Points">
  <p><em>Figure 2: Decision Tree Regressor capturing non-linear institutional tipping points for national income.</em></p>
</div>

### Explainable AI & Institutional Tipping Points
To account for non-linear returns to governance, a Decision Tree Regressor was trained on $\log(\text{GDP per capita})$ using the WGI features. 
* The model isolates critical tipping points (such as thresholds in *Regulatory Quality* and *Government Effectiveness*), demonstrating where incremental improvements in governance trigger structural leaps into high-income status (exceeding \$30,000+ GDP per capita).

### Robust Econometric PCR (Principal Component Regression)
Standard OLS regressions using all 6 WGI metrics simultaneously suffer from severe multicollinearity (Condition Number $> 1,000$). To resolve this:
* The first principal component ($\text{PC1} \rightarrow \text{inst\_capacity}$) was extracted, capturing 84.6% of total institutional variance.
* An OLS model with political regime controls and HC3 heteroskedasticity-robust standard errors confirms that general institutional capacity has a massive positive association with income ($\beta = +0.371, p < 0.001$), while specific political regime types hold minimal independent explanatory power once governance quality is controlled.

<div align="center">
  <img src="img/pcr_regression_results_ft.png" width="90%" alt="PCR Regression Results">
  <p><em>Figure 3: Principal Component Regression fit and coefficient forest plot with HC3 robust confidence intervals.</em></p>
</div>

---

## 2. Exploratory Analysis & Political System Dynamics (gov_type_analysis.ipynb)
Moving beyond machine learning, the exploratory analysis investigates how different structural forms of government distribute across the global governance and economic landscape.
* Regime Comparisons: Visualized via Financial Times (FT) style distribution boxplots, the analysis contrasts Presidential Republics, Parliamentary Republics, Constitutional Monarchies, Absolute Monarchies, and Military Juntas across multiple governance dimensions.
* The Monarchy Paradox: Special emphasis is placed on mapping monarchical systems against global income trends. While Constitutional Monarchies align closely with high rule-of-law scores and advanced economies, Absolute Monarchies show a distinct income premium driven by resource rents (hydrocarbon endowments) rather than institutional execution alone.

<div align="center">
  <img src="img/ft_scatter_monarchies.png" width="85%" alt="Monarchies Analysis">
  <p><em>Figure 4: Rule of Law and economic distribution across Constitutional and Absolute Monarchies.</em></p>
</div>

<div align="center">
  <img src="img/regimes_boxplots_ft.png" width="85%" alt="Regimes Boxplots">
  <p><em>Figure 5: Comparative governance performance distributions across sovereign regime types.</em></p>
</div>

---

## ⚠️ 3. Methodological Limitations
To maintain high academic rigor, several limitations of this research must be acknowledged:
1. Cross-Sectional Nature & Causal Fallacies: Because the dataset is cross-sectional, all findings reflect structural associations and correlations, not causal effects. We cannot rule out reverse causality—wealthier nations may also have more resources to build stronger institutions.
2. Measurement Error in Governance: WGI scores rely on perception surveys, expert assessments, and administrative data, which can introduce subjective bias or measurement error in politically opaque states.
3. Omitted Variable Bias: While capturing 6 core governance dimensions and political structures, unobserved historical factors (e.g., colonial legacy, geography, natural resource endowments) heavily influence long-term national income and are only partially controlled via robust error structures.