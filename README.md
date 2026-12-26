# Joanna Yu, PhD

**Quantitative Research | OTC Derivatives & FICC Strats | Model Risk & Market Risk**

[ORCID](https://orcid.org/0009-0001-1831-4302) · [LinkedIn](https://www.linkedin.com/in/jia-joanna-yu-phd-59a63a288/)

I build pricing, funding and capital frameworks for OTC derivatives, and validate market-risk models against full revaluation.

## OTC Derivatives Working Paper

Pricing, funding and capital allocation for OTC derivatives, with local Greeks compared against full revaluation.

- **Market validation** · Across two dates, 1,278 of 1,299 held-out SPXW call prices (**98.4%**) fell within the quoted bid–ask spread.
- **Pricing accuracy** · Interpolating implied volatility reduced mean absolute pricing error by **56–65%** relative to direct price interpolation.
- **Model risk** · Compared local Greeks with full revaluation on a synthetic portfolio; 30 Greeks-selected portfolios breached full-revaluation limits, with zero economic regret across 123 feasible portfolios.
- **Reproducibility** · All **28 baseline tests passed**. Regenerated files matched byte for byte in an internal check using the original licensed data.

[Two-page brief](https://github.com/Joannahenrydi/otc-derivatives-working-paper/blob/main/research_report/executive_research_brief.pdf) · [Working paper](https://github.com/Joannahenrydi/otc-derivatives-working-paper/blob/main/research_report/working_paper.pdf) · [Replication code](https://github.com/Joannahenrydi/otc-derivatives-working-paper/tree/main/replication) · [Release v0.9.0](https://github.com/Joannahenrydi/otc-derivatives-working-paper/releases/tag/v0.9.0) · [Figshare DOI](https://doi.org/10.6084/m9.figshare.35304436.v1)

## Market Risk & Model Validation

- **VaR / Expected Shortfall** · Kupiec, Christoffersen and joint VaR–ES backtests; finite-sample calibration and statistical power across 180,000 simulated sequences.
- **Empirical risk** · Five models across 4,762 one-day ETF forecasts; GARCH(1,1)-Student-t led joint scoring but failed finite-sample-calibrated 99% VaR coverage and independence tests.
- **Nonlinear derivatives risk** · Full option revaluation vs sensitivity approximations; Gamma reduced synthetic ES error by ~94%, with residual model risk under extreme joint shocks.
- **FRTB** · Illustrative liquidity-horizon aggregation and stressed ES based on selected Basel III MAR33 methodologies. Not a production regulatory calculation.

[Quantitative Risk Modeling & Validation](https://github.com/Joannahenrydi/quantitative-risk-modeling-and-validation)

## Systematic research and portfolio construction

**[Defensive TSMOM v19 · 2021–2024 locked test](https://github.com/Joannahenrydi/defensive-tsmom-v19-locked-test)** passed the minimum criteria with 0.51% net CAGR, but net Sharpe fell from 0.927 to **0.150** and a later start-date stability test failed. Trading remains disabled.

**[Cross-asset trend v33 T1](https://github.com/Joannahenrydi/cross-asset-tsmom)** returned 5.31% net annualized with a 1.076 net Sharpe and 7.33% maximum drawdown on reused 2017–2020 development data. Repeated model selection can inflate Sharpe. The [validation audit](https://github.com/Joannahenrydi/cross-asset-tsmom/tree/main/validation) reports no independent observations for v33. The 2021–2024 holdout tested v19 only.

**[Portfolio construction](https://github.com/Joannahenrydi/multi-strategy-portfolio-v1)** · Over the same period, a 50/50 mix of dual momentum and trend reduced maximum drawdown from 17.28% for dual momentum alone to 10.35%. Trend alone had a 7.33% drawdown.

[Selected version history](#cross-asset-trend-research-history) · [Rejected models and research decisions](#validation-results-and-research-decisions) · [Frozen protocol](https://github.com/Joannahenrydi/cross-asset-tsmom/blob/main/docs/TSMOM_V33_T1_PROTOCOL.md)

## Featured repositories

| Research Area | Featured Repository |
| --- | --- |
| Derivatives Pricing | [OTC Derivatives Working Paper](https://github.com/Joannahenrydi/otc-derivatives-working-paper) |
| Quantitative Risk | [Quantitative Risk Modeling](https://github.com/Joannahenrydi/quantitative-risk-modeling-and-validation) |
| Systematic Investment | [Cross-Asset TSMOM](https://github.com/Joannahenrydi/cross-asset-tsmom) |
| Portfolio Construction | [Multi-Strategy Portfolio](https://github.com/Joannahenrydi/multi-strategy-portfolio-v1) |
| Statistical Arbitrage | [Equity Stat Arb](https://github.com/Joannahenrydi/portfolio-statistical-arbitrage) |

### Derivatives, execution and risk

- **[FCN/TRS structural economics](https://github.com/Joannahenrydi/fcn-trs-structural-economics)** — Estimated fair financing spreads for total return swaps and reconciled P&L in a historical replay. Tested how funding costs and partial closeouts affect the economics of hedging fixed coupon notes.
- **[Snowball and FCN hedging](https://github.com/Joannahenrydi/structured-products-pricing-and-hedging)** — Daily delta hedging reduced issuer P&L dispersion for both products across 1,024 paired simulated paths. The tests included trading costs and a volatility mismatch.
- **[C++20 matching engine](https://github.com/Joannahenrydi/cpp-limit-order-book)** — Implemented price–time priority, partial fills and cancellations. Checked the engine against a Python reference using 20,000 generated commands and 1,440 market snapshots.
- **[VaR and expected shortfall validation](https://github.com/Joannahenrydi/quantitative-risk-modeling-and-validation)** — Compared five models across 4,762 one-day ETF forecasts using joint VaR/ES scores, coverage tests and tests for clustering of exceptions.

## Further research

- [**Market microstructure**](https://github.com/Joannahenrydi/market-microstructure-research) · A one-day ETHUSDT study contrasts short-horizon queue signals with adverse selection under simulated passive execution.
- [Dual momentum](https://github.com/Joannahenrydi/dual-momentum-multi-strategy) · Compare asset selection with the consolidated portfolio.
- [OTC derivatives working paper](https://doi.org/10.6084/m9.figshare.35304436.v1) · [Two-page brief](https://github.com/Joannahenrydi/otc-derivatives-working-paper/blob/main/research_report/executive_research_brief.pdf) · [Research release](https://github.com/Joannahenrydi/otc-derivatives-working-paper/releases/tag/v0.9.0)

### Derivatives pricing and structural economics

- [**FCN/TRS Structural Economics**](https://github.com/Joannahenrydi/fcn-trs-structural-economics) studies pricing equivalence, fair TRS financing spreads and residual risk. The [v0.5.6 release](https://github.com/Joannahenrydi/fcn-trs-structural-economics/releases/tag/v0.5.6) freezes the historical replay, independently reconciled P&L, Treasury funding, legal-entity stress and partial closeout experiments. Subsequent v0.6 experiments compare GBM, synthetic Heston and Worst-of dependence.
- [**Volatility and hedge attribution**](https://github.com/Joannahenrydi/structured-products-pricing-and-hedging/tree/main/results/volatility) compares VIX with subsequent realized volatility across 108 monthly windows and separates modeled call P&L into Greeks, hedge timing and costs.
- [**Structured Products Pricing & Hedging**](https://github.com/Joannahenrydi/structured-products-pricing-and-hedging) prices path-dependent Snowballs and FCNs, checks Monte Carlo convergence and Greeks stability, and tests issuer-side Delta hedging under explicit costs and a volatility mismatch. Daily hedging reduced simulated P&L dispersion for both notes across 1,024 paired synthetic paths.

### Financial and regulatory economics

- **OTC Derivatives Regulation and Firm Performance** is an ongoing research direction covering institutional decisions, capital allocation, product substitution and policy counterfactuals. Empirical causal validation remains open. [Public working paper and research artifacts](https://github.com/Joannahenrydi/otc-derivatives-working-paper).

### Quantitative risk and model validation

- [**Quantitative Risk Modeling & Validation**](https://github.com/Joannahenrydi/quantitative-risk-modeling-and-validation) covers formal Kupiec and Christoffersen tests, joint VaR/ES calibration and scoring, finite-sample test power, and nonlinear option stress against full revaluation.

## Research practice

My projects use version-controlled experiments, explicit funding and execution assumptions, numerical convergence checks, and independent benchmarks where available. I distinguish market observations from model estimates and synthetic policy counterfactuals, and publish negative results alongside favorable ones. Independent research uses public information and independently constructed models.

<details>
<summary>Validation results, rejected models and version history</summary>

### Validation results and research decisions

| Research question | Evidence | Decision |
| --- | --- | --- |
| [What does combining two momentum strategies buy?](https://github.com/Joannahenrydi/multi-strategy-portfolio-v1) | On reused 2017–2020 data, the 50/50 mix had a 10.35% drawdown versus 17.28% for dual momentum and 7.33% for trend. | Freeze the weights. The first formal review requires 252 new sessions. |
| [When do local Greeks misstate portfolio risk?](https://github.com/Joannahenrydi/otc-derivatives-working-paper) | I compare sensitivities with full revaluation on a synthetic book and check pricing against 1,299 held-out SPXW call quotes across two dates. | Separate observed pricing errors from hypothetical funding and capital scenarios. |
| [Did cross-asset trend survive a holdout?](https://github.com/Joannahenrydi/defensive-tsmom-v19-locked-test) | Net Sharpe fell from 0.927 in development to 0.150 in 2021–2024. Doubling costs on the same trades reduced it to 0.147. | Keep trading disabled. The strategy failed a subsequent start-date stability test. |
| [Can softer factor limits rescue relative value?](https://github.com/Joannahenrydi/portfolio-statistical-arbitrage) | Development net Sharpe fell from −0.141 with exact neutrality to −0.652 with soft penalties. A separate incremental cost test admitted 0 of 201 decisions. | Reject v13. [A separate fundamental study](https://github.com/Joannahenrydi/fundamental-alpha-ml/tree/main/reports/predictability_b) found no clear 21-session edge for the blended score (rank IC −0.0040 across 35 dates). |

- [**Machine learning for stock ranking**](https://github.com/Joannahenrydi/fundamental-alpha-ml) · Five estimators across 35 expanding-window folds. No model reliably improved on a fixed fundamental and momentum blend.
- [Kalman ETF pairs](https://github.com/Joannahenrydi/kalman-pairs-trading) · No candidate passed the frozen cost screen. The simulated account stayed in cash.
- The synthetic 99% VaR benchmark recorded 13 exceptions across 1,250 observations. The public ETF study evaluated five models on 4,762 sequential one-day forecasts. GARCH–Student-t led joint scoring, while its 99% VaR failed the finite-sample-calibrated coverage and independence tests.

### Cross-asset trend research history

The holdout result belongs to **v19**. Each version below answers a different question.

- **[v19 and v19.1](https://github.com/Joannahenrydi/defensive-tsmom-v19-locked-test)** · Test a frozen rule, then measure how entry dates affect 21-session returns. Mean returns were negative for starts in 2021 and 2022.
- **[v29.4 drawdown experiments](https://github.com/Joannahenrydi/defensive-tsmom-v29-4-drawdown-overlay) and [v32 position stops](https://github.com/Joannahenrydi/defensive-tsmom-v32-development)** · Compare drawdown controls and examine how the acceptance criteria affect interpretation.
- **[v33 multi-horizon trend](https://github.com/Joannahenrydi/cross-asset-tsmom)** · Combine 63-, 126- and 252-session signals. On reused 2017–2020 development data, net CAGR was 5.31%, net Sharpe 1.076 and maximum drawdown 7.33%. Independent validation is pending.

</details>

## Experience and qualifications

- **Securities and derivatives** · Trade-level P&L, equity derivatives, structured products, fixed income, funding analysis and reconciliation
- **Big Four** · Financial audit, internal controls, reporting and analytics automation
- **Education** · PhD, The Hong Kong Polytechnic University · Master's degree, Waseda University · ACCA Affiliate
- **Programming** · Python, R, SQL, VBA
