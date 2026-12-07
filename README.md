E-Commerce Checkout & Free-Shipping Threshold A/B Test

An end-to-end experimentation and causal inference project evaluating how dynamic free-shipping thresholds and cart progress nudges impact checkout conversion rate, average order value (AOV), and net contribution profit across 60,000 e-commerce sessions.
1. Business Problem & Hypothesis

Flat-rate shipping (₹69) creates checkout friction for price-sensitive shoppers, while blanket low-threshold free shipping risks eroding gross margin through heavy carrier subsidies.

Hypothesis: Introducing a higher free-shipping threshold (₹1,199) paired with a visual cart progress bar (FreeShip_1199_Bar) will motivate shoppers to add incremental items—lifting both checkout conversion and net contribution profit per user compared to flat-rate shipping (Control_Flat69) and an unguided lower threshold (FreeShip_799).
2. Experiment Design

Sample Size: 60,000 randomized user sessions (checkout_shipping_ab_test.csv)

Traffic Allocation:

Control (Control_Flat69): 34% target split (20,449 observed) — Flat ₹69 shipping fee on all orders.

Treatment A (FreeShip_799): 33% target split (19,868 observed) — Free shipping on orders ≥ ₹799.

Treatment B (FreeShip_1199_Bar): 33% target split (19,683 observed) — Free shipping on orders ≥ ₹1,199 + dynamic cart progress indicator.

Metrics Hierarchy:

Primary Metric: Checkout Conversion Rate (converted)

Guardrail / Financial Metrics: Average Order Value (order_value) and Net Contribution Profit per Session (net_contribution_profit, defined as ~36% product gross margin minus net shipping subsidy absorbed by the business)

Pre-Experiment Covariate: Historical user spend (pre_hist_spend) for balance checks and CUPED variance reduction.

3. Statistical MethodologySample Ratio Mismatch (SRM) Audit: Chi-square goodness-of-fit test comparing observed vs. expected variant counts to verify randomization integrity.Covariate Balance Check: One-way ANOVA across variants on pre_hist_spend to confirm pre-experiment equivalence.
Conversion Rate Inference: Two-proportion z-tests with 95% Wilson score confidence intervals.Unit Economics & Profit Guardrails: Welch's two-sample t-tests (unequal variance) on net contribution profit per session.
CUPED Variance Reduction: Controlled-experiment Using Pre-Experiment Data (pre_hist_spend) to reduce outcome variance and sharpen p-value precision.
Heterogeneous Treatment Effects (HTE): Device-level subgroup testing (Mobile App, Desktop Web, Mobile Web) adjusted with Benjamini-Hochberg (FDR) multiple-testing correction.

4. Key Results & FindingsIntegrity & Balance ChecksSRM Check: $\chi^2 = 1.0426$, $p = 0.5937$ — Traffic split matches expected allocation with zero randomization bias.
   Covariate Balance: $F = 0.5808$, $p = 0.5595$ — Pre-experiment spend is statistically balanced across all arms.
CUPED Variance Reduction: Adjusting contribution profit with pre_hist_spend ($\theta = 0.0128$) reduced variance by 0.40% and tightened the profit p-value from $3.22 \times 10^{-20}$ to $1.57 \times 10^{-20}$.

5. Recommendations & Decision
6. MemoShip FreeShip_1199_Bar to 100% of Mobile App & Desktop Web Traffic: Variant B outperforms both Control and Variant A across conversion (+13.98% relative lift), AOV (+₹120.51), and net contribution profit (+₹7.31 per session, or +33.7%).
7. Hold & Redesign on Mobile Web: Unlike App (+1.67 pp) and Desktop (+1.68 pp), Mobile Web showed flat conversion (-0.17 pp, FDR $p = 0.8113$), indicating UI friction or poor visibility of the cart progress bar on compact mobile browsers. Redesign the progress indicator as a sticky cart header and run a targeted follow-up test.
8. Monitor Post-Launch Guardrails: Track 30-day return rates on orders clustering just above ₹1,199 to confirm basket padding does not inflate return volume.
