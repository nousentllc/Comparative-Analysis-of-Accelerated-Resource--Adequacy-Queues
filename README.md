# Comparative Analysis of Accelerated Resource-Adequacy Queues (ARQs)

## Research guide

Reviewed 23 December 2026 · [Source revision 51e660aa7](https://github.com/nousentllc/Comparative-Analysis-of-Accelerated-Resource--Adequacy-Queues/tree/51e660aa799c0b66a485b51cd3b63410c1316b73)

### Manuscript and publication

[Comparative analysis of accelerated resource-adequacy queues](Comparative%20Analysis%20of%20Accelerated%20Resource--Adequacy%20Queues.tex) is available as manuscript source. The [catalog](docs/ARTIFACT_CATALOG.md) records the gap in compiled coverage.

### Findings and implications

A faster queue changes the time capital is at risk. Compare the cost of financing that delay alongside the reliability screens each region applies.

### Verification and Lean coverage

The financing scenarios illustrate sensitivity to the assumed cost of capital. This repository contains no Lean proof files.

### Negative results and counterexamples

An earlier queue decision alone establishes neither earlier service nor a cheaper project.

### Open questions

Do financing gains persist when withdrawals and actual commercial-operation dates replace scheduled dates?

### Versions and reproduction

Hold project costs fixed, vary the delay and financing assumptions, then compare the WACC and cost distributions. [Recorded file identities](docs/artifact-manifest-2026-12-13.json)

## Manuscripts and preservation · December 13, 2026

[Manuscript and PDF catalog](docs/ARTIFACT_CATALOG.md) · [File identities and compilation gaps](docs/artifact-manifest-2026-12-13.json).

The committed manuscript sources are indexed with their exact identities. A fresh compiled PDF was not established in this reconciliation; the catalog records the observed dependency or build gap.


> **A first-principles technical analysis of U.S. interconnection queues as financial instruments, quantifying the systemic risks of AI-driven load growth and capital repricing.**

---

## 📄 Overview

This repository contains the technical report **"Comparative Analysis of Accelerated Resource-Adequacy Queues,"** prepared by **Justin Candler** (Nous Enterprises LLC).

The U.S. electrical grid is facing a collision between antiquated interconnection procedures and an exponential rise in demand from AI data centers and electrification. This dissertation-level analysis argues that interconnection queues have evolved from administrative waiting lines into complex **financial instruments** that actively reprice the cost of capital for energy developers.

By analyzing queue designs across major ISOs (SPP, MISO, PJM, CAISO, ERCOT), this report quantifies how administrative choices—such as deposit structures, study cadences, and governance models—directly inflate the Weighted Average Cost of Capital (WACC) and transfer billions in costs to ratepayers.

## 🔑 Key Findings

The analysis moves beyond qualitative policy debate to provide hard numbers on the financial impact of queue design:

* **Capital Cost Repricing:** Fast-track queue designs shift project **WACC by 50–150 basis points**, inflating the Levelized Cost of Energy (LCOE) by **$3–$8/MWh**.
* **Ratepayer Impact:** The present value of systemic ratepayer impacts ranges from **$1.1 billion to $2.7 billion** across different RTOs over a 20-year horizon.
* **The AI-Grid Collision:** With AI data center load projected to grow by **+85% by 2030**, current queue structures risk "locking in" critical infrastructure delays in hubs like Northern Virginia and Texas.
* **Policy Efficiency:** The report identifies a "Pareto Frontier" of design, finding **SPP** and **MISO** models to be the most efficient at balancing speed and cost, while others incur high costs without proportional speed benefits.

## 📊 Methodology

This research employs a mixed-methodological approach bridging financial econometrics, queueing theory, and policy analysis:

1.  **Stochastic Financial Modeling:** Uses Monte Carlo simulations ($10^4$ draws) to model uncertainty in project cash flows, queue delays, and upgrade costs.
2.  **Elasticity-Weighted Divergence Score ($\mathcal{D}_i$):** A novel metric developed to quantify the "structural distance" of any queue program from a normative baseline.
3.  **Entropic Equity Metrics:** Introduces "Queue Survival Entropy" ($S_r$) to measure the fairness of queue access, distinguishing between "lottery-like" queues and deterministic gate-keeping.


Citation

@techreport{Candler2025,
  author      = {Candler, Justin},
  title       = {Comparative Analysis of Accelerated Resource-Adequacy Queues: Comprehensive Analysis \& Policy Roadmap},
  year        = {2025},
  month       = {July},
  day         = {30},
  note        = {Unpublished manuscript},
  type        = {Report}
}


## Source files

The [bibliography](references.bib) and figures sit alongside the TeX. See the [financing sensitivity](delta_wacc_mc.png) and [net present value distribution](npv_mc_distribution.png).
