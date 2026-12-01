---
layout: page
title: Budget-Aware Neural Topology Optimization
description: Physics-informed reliability assessment and adaptive allocation of finite-element analyses. · individual research paper · UB, 2026
img: assets/img/projects/neural_topo/examples.png # thumbnail
importance: 1
category: AI
related_publications: false
---

Individual research project · University at Buffalo · 2026<br>
Sole author: method, experiments, and writing. Started as a course project in High Performance Computing II.

<!-- prettier-ignore-start -->

> ##### Summary
>**Research question:** given a limited computational budget, how should (relatively expensive) finite-element analyses be allocated to make neural topology optimization reliable?<br><br>
> Every deployed design is checked by at least one finite-element analysis (FEA), so I evaluate neural topology
> optimization by **what it delivers per analysis**, at equal material. With the check alone, the network output
> matches about **10** plain SIMP steps; spending two more analyses on SIMP steps from it matches **33 to over 50**.
> The check also shows which designs need those steps: escalating only the flagged ones, with conformal risk control,
> keeps designs with more than 10% error below **5%** at an average of **1.11–1.23 analyses per problem**.
{: .block-tip style="font-size: 1rem; --global-tip-block: #116679; --global-tip-block-bg: #91bed644; --global-tip-block-text: var(--global-text-color); --global-tip-block-title: #116679" }

<!-- prettier-ignore-end -->

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/neural_topo/examples.png" caption="Test problems (red arrow: load, green: supports).<br>Rows: references and results after allocated FEA budgets<br>CE: compliance error." class="img-fluid rounded z-depth-1" %}
    </div>
</div>

### Heavy-tail

Neural networks such as NITO [1] and OAT [2] predict a near-optimal structural layout in one forward pass instead of the
hundreds of FEA that classical topology optimization (SIMP) needs. Their median error is below **1%**, but one to two
percent of their designs miss a member and are **more than twice** as compliant as the optimum. In structural design,
**that tail is what matters.**

### An FEA-budget protocol

Five rules for comparing models fairly: every design black and white at **exactly its target volume** (extra material
alone lowers compliance); **every analysis counted**, the final check included; the **error tail** (p90, failure rate)
reported at budgets of one to four analyses against plain SIMP, summarized as **plain-SIMP-equivalent steps**;
differences read against the **noise of the reference designs**; and a **risk-controlled operating point** chosen on
unseen validation problems.

### The check finds the bad designs

The share of strain energy carried by void elements in the check analysis detects designs with more than 10% error
(AUROC **0.95–0.97**) and failures (**0.99–1.00**), better than the network's own uncertainty. Spending further SIMP
steps only on flagged designs, with the threshold set by conformal risk control [3], keeps the test risk below the target
in every feasible case. On problems unlike the training data, the escalation rate jumps from 3–6% to 60–68% and serves as
an alarm.

<div class="row">
    <div class="col-sm-8 mt-3 mt-md-0" style="margin: 0 auto">
        {% include figure.liquid path="assets/img/projects/neural_topo/adaptive.png" caption="Error tail vs mean analyses per problem: escalating the designs flagged by the check comes close to an oracle that knows the true error; random escalation does not help." class="img-fluid rounded z-depth-1" %}
    </div>
</div>

### What a few analyses buy

- **Check only (1 FEA):** with a skeleton-guided cut that reconnects weak members at constant volume, every model matches
  **8–10** plain SIMP steps; the cut lowers the error tail of NITO models by **41–57%**.
- **2–3 FEA:** SIMP steps started from the NITO output match **33 to over 50** plain SIMP steps; fine-tuning no longer matters.
- **A good design is not a good start:** OAT, a latent diffusion model, gives better typical designs, but its almost
  binary output gives SIMP a weak start (three steps match only 20 plain steps).

<div class="row">
    <div class="col-sm-7 mt-3 mt-md-0" style="margin: 0 auto">
        {% include figure.liquid path="assets/img/projects/neural_topo/fea_budget.png" caption="Error tail vs FEA per problem: plain SIMP vs SIMP steps started from the network output, at equal material." class="img-fluid rounded z-depth-1" %}
    </div>
</div>

### Acknowledgments

I thank Prof. Matthew G. Knepley for his helpful feedback on this project in the High Performance Computing II course.

### Manuscript

```bibtex
@unpublished{huang2026spending,
  author = {Huang, Yixiao},
  title  = {Spending the First Finite-Element Analyses: A Budget-Aware Protocol for Evaluating and Deploying Neural Topology Optimization},
  year   = {2026},
  note   = {Manuscript in preparation}
}
```

### References

1. A. H. Nobari, G. Giannone, L. Regenwetter, F. Ahmed. NITO: Neural Implicit Fields for Resolution-Free and Domain-Adaptable
   Topology Optimization. _Transactions on Machine Learning Research_ (2025). [arXiv:2402.05073](https://arxiv.org/abs/2402.05073)
2. A. H. Nobari, L. Regenwetter, C. Picard, L. Han, F. Ahmed. Optimize Any Topology (OAT). [arXiv:2510.23667](https://arxiv.org/abs/2510.23667)
3. A. N. Angelopoulos, S. Bates, A. Fisch, L. Lei, T. Schuster. Conformal Risk Control. _ICLR 2024_. [arXiv:2208.02814](https://arxiv.org/abs/2208.02814)