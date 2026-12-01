# DECO: Directional Evidence–Constrained Optimization for DAG Estimation

DECO is a hybrid framework for learning directed acyclic graphs (DAGs) from observational data. It combines nonparametric directional evidence with integer programming to reduce the candidate search space before optimizing a decomposable Bayesian network score.

The implementation accompanies the paper:

> **Directional Evidence–Constrained Optimization for DAG Estimation**  
> [Authors — UPDATE]  
> [Journal/preprint link — UPDATE]

## Overview

Exact score-based DAG learning becomes computationally expensive as the number of variables and candidate parent sets increases. DECO reduces this search space in two stages:

1. **Directional-evidence preprocessing**
   - Constructs a candidate skeleton using pairwise mutual information (MI).
   - Reconnects nodes isolated by the original MI threshold using a relaxed threshold.
   - Computes Maximized Conditional Divergence (MCD) using Hellinger distance.
   - Constructs normalized MCD (NMCD) and asymmetric directional scores.
   - For high-confidence directional evidence, removes only the unsupported reverse direction.
   - Retains both directions when the evidence is ambiguous.

2. **Restricted score-based optimization**
   - Enumerates candidate parent sets from the restricted skeleton.
   - Calculates local discrete BIC scores.
   - Selects exactly one parent set for each node through mixed-integer programming.
   - Adds cycle-elimination constraints iteratively until the selected structure is acyclic.

The optimization is exact **within the directionally restricted candidate space**. Directional evidence restricts admissible parent sets but does not force an edge to appear in the final DAG.

## Method Summary

For variables \(X_i\) and \(X_j\), DECO first retains their adjacency when

\[
I(X_i;X_j) > \delta_I.
\]

For nodes detached by this threshold, candidate adjacencies are reconsidered using a relaxed threshold \(\delta_I^{\mathrm{relaxed}}\).

Directional divergence is calculated using the Hellinger distance between the marginal distribution \(P(Y)\) and conditional distributions \(P(Y\mid X=x)\):

\[
\operatorname{MCD}(X\rightarrow Y)
=
\max_{x:P(x)\geq p_{\min}}
H\left(P(Y\mid X=x),P(Y)\right).
\]

The directional score matrices are

\[
S = M-M^\top,
\qquad
NS = NM-NM^\top,
\]

where \(M\) and \(NM\) denote the MCD and row-normalized MCD matrices.

When the evidence confidently supports \(X_i\rightarrow X_j\), the reverse candidate \(X_j\rightarrow X_i\) is removed. Otherwise, both directions remain admissible.

## Repository Structure

```text
DECO/
├── README.md
├── requirements.txt
├── src/
│   ├── deco.py                  # Main DECO implementation
│   ├── directional_evidence.py  # MI, MCD, and NMCD calculations
│   ├── optimization.py          # BIC parent-set optimization and cycle cuts
│   └── metrics.py               # DAG and CPDAG evaluation
├── experiments/
│   ├── benchmark_networks.py
│   ├── synthetic_discrete.py
│   ├── synthetic_continuous.py
│   └── ablation_studies.py
├── configs/
│   └── [configuration files]
├── data/
│   └── README.md
└── results/
    └── [generated outputs]
