---
layout: page
title: Budget-Aware Neural Topology Optimization
description: Physics-based reliability assessment and adaptive allocation of finite-element analyses. · individual research paper · UB, 2026
img: assets/img/projects/neural_topo/examples.png # thumbnail
importance: 1
category: AI
related_publications: false
---

Individual research project · University at Buffalo · 2026<br>
Sole author: method, experiments, and writing. Started as a course project in High Performance Computing II.

<!-- prettier-ignore-start -->

> ##### Summary
>**Research question:** How should a limited budget of expensive finite-element analyses (FEA) be allocated at deployment to make neural topology optimization reliable?<br><br>
> Every deployed design is checked by at least one FEA. I propose a pipeline to identify unreliable designs and adaptively allocate FEA budget, achieving statistical control over tail error with an amortized cost of **only ~ 1 FEA per problem**.<br>
> With four analyses (three iterations plus the check), designs started from the network are as accurate as 100–200 iterations of the classical optimizer, **25–50× fewer analyses**.
> Most designs do not even need that: the check flags the bad ones, and extra analyses are spent only on these 
> escalated cases.<br>With conformal risk control, this adaptive allocation keeps designs with more than 10% error below **5%** at an average of
> **1.1–1.2 analyses per problem**.
{: .block-tip style="font-size: 1rem; --global-tip-block: #116679; --global-tip-block-bg: #91bed644; --global-tip-block-text: var(--global-text-color); --global-tip-block-title: #116679" }

<!-- prettier-ignore-end -->

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/neural_topo/examples.png" caption="4 Worst Test Problems (largest compliance error).<br>Rows: references and results after allocated FEA budgets.<br>red arrow: load, green: supports.<br>CE: compliance error." class="img-fluid rounded z-depth-1" %}
    </div>
</div>

### Heavy-tail

Neural networks such as NITO [1] and OAT [2] predict a near-optimal structural layout in one forward pass instead of the
hundreds of FEA that classical topology optimization (SIMP) needs. Their median error is below **1%**, but one to two
percent of their designs miss a member and are **more than twice** as compliant as the optimum. In structural design,
**that tail is what matters.**

### An FEA-budget protocol

**Five rules for fair, deployment-oriented evaluation:**

- **Equal material.** Evaluate all binary designs at exact target volume, eliminating the unfair advantage of adding extra material.
- **Full FEA accounting.** Count every analysis, including the mandatory final verification.
- **Tail performance under fixed budgets.** Report p90 compliance error and failure rate at fixed FEA budgets, benchmarked against plain SIMP and represented as plain-SIMP-equivalent steps.
- **Reference noise floor.** Interpret performance differences relative to the numerical variability of the reference solutions.
- **Risk-controlled deployment.** Calibrate the escalation threshold on unseen validation problems to minimize the expected FEA budget while meeting a prescribed risk tolerance.

### The check finds the bad designs

The share of strain energy carried by void elements in the check analysis detects designs with more than 10% error
(AUROC **0.95–0.97**) and failures (**0.99–1.00**) for both NITO and OAT, better than the network's own uncertainty. Spending further SIMP
steps only on flagged designs, with the threshold set by conformal risk control [3], keeps the test risk below the target
in every case tested. On problems unlike the training data, the escalation rate jumps from 3–6% to 60–68% and serves as
an alarm.

<div class="row">
    <div class="col-sm-8 mt-3 mt-md-0" style="margin: 0 auto">
        {% include figure.liquid path="assets/img/projects/neural_topo/adaptive.png" caption="Error tail vs. mean analyses per problem: escalating the designs flagged by the check is close to an oracle that knows the true error." class="img-fluid rounded z-depth-1" %}
    </div>
</div>

### What a few analyses buy

- **1 FEA (check only):** a skeleton-guided cut that reconnects weak members at constant volume lowers the error tail of
  NITO models by **41–57%**.
- **4 FEA (3 iterations + check):** as accurate as a converged classical run of 100–200 iterations; from here on,
  fine-tuning the network provides little additional benefit.
- **21 FEA:** only **1.8%** of designs are more than 1% worse than the reference, against **13.8%** after 201 FEA
  without the network.
- **A good design is not a good start:** OAT, a latent diffusion model, gives better typical designs, but its almost
  binary output gives the optimizer a weak start: after 4 FEA its error tail is still twice that of NITO, an earlier model with a simpler architecture and a lower training cost.

<div class="row">
    <div class="col-sm-7 mt-3 mt-md-0" style="margin: 0 auto">
        {% include figure.liquid path="assets/img/projects/neural_topo/fea_budget.png" caption="Error tail (p90 of CE) vs. FEA steps per problem:<br>plain SIMP vs. SIMP steps started from the network output, at equal material." class="img-fluid rounded z-depth-1" %}
    </div>
</div>

### Acknowledgments

I thank Prof. Matthew G. Knepley for his helpful feedback on this project in the High Performance Computing II course.

### Manuscript

```bibtex
@unpublished{huang2026budget,
  author = {Huang, Yixiao},
  title  = {Budget-Aware Neural Topology Optimization: Physics-Based Checks and Risk-Controlled Allocation of Finite-Element Analyses},
  year   = {2026},
  note   = {Manuscript in preparation}
}
```

### References

1. A. H. Nobari, G. Giannone, L. Regenwetter, F. Ahmed. NITO: Neural Implicit Fields for Resolution-Free and Domain-Adaptable
   Topology Optimization. _Transactions on Machine Learning Research_ (2025). [arXiv:2402.05073](https://arxiv.org/abs/2402.05073)
2. A. H. Nobari, L. Regenwetter, C. Picard, L. Han, F. Ahmed. Optimize Any Topology (OAT). [arXiv:2510.23667](https://arxiv.org/abs/2510.23667)
3. A. N. Angelopoulos, S. Bates, A. Fisch, L. Lei, T. Schuster. Conformal Risk Control. _ICLR 2024_. [arXiv:2208.02814](https://arxiv.org/abs/2208.02814)
