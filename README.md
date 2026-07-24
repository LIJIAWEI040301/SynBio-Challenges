# A Multi-Level Rational Design Framework for GFP Stability Optimization While Preserving Fluorescence Function

## Project Overview

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/ba509745-ce25-4540-b5d5-37f80edaf6d2" />

This project focuses on the relationship between protein stability and fluorescence function in GFP mutants. The primary objective is to optimize protein stability while preserving native fluorescence activity as much as possible, and to establish a rational protein design framework integrating:

- Statistical patterns
- Structural stability
- Functional preservation
- Dynamic behavior

The overall workflow consists of four major stages:

1. Global analysis of the relationship between stability and fluorescence using large-scale mutational data
2. Construction of a structurally safe and optimizable local mutational subspace
3. Stability-oriented mutation design
4. Molecular dynamics-based screening and multi-objective ranking to identify mutants with WT-like dynamic behavior

---

# 1. Global Relationship Between FoldX Stability and Fluorescence Function

FoldX energy calculations were first performed on more than 50,000 avGFP mutants provided by the competition organizers, followed by correlation analysis with experimentally measured fluorescence brightness.

## Global Correlation Analysis

Across the full dataset:

- Spearman correlation: ρ = –0.589
- Pearson correlation: r = –0.566
- Coefficient of determination: R² = 0.320
- Spearman 95% CI: [–0.595, –0.583]
- p < 1×10⁻³⁰⁰

These results demonstrate a strong and highly significant negative correlation between FoldX-predicted folding stability and fluorescence brightness. Approximately 32% of brightness variation can be explained by stability changes, indicating that structural destabilization is a major driver of fluorescence loss across the global mutational landscape.

## Binary Functional Retention Analysis

To further evaluate FoldX performance in predicting functional preservation, mutants were binarized using 90% of WT brightness as the threshold.

Results:

- Fraction of mutants retaining ≥90% WT brightness: 48.4%
- Logistic regression energy coefficient: –0.312
- AUC = 0.827

An AUC of 0.83 indicates that FoldX can effectively distinguish whether a mutant preserves near-WT fluorescence function. This further supports the conclusion that overall structural stability is an important prerequisite for maintaining protein function.

---

# 2. Functional Determinants Across Different Stability Regimes

To investigate the hierarchical relationship between stability and function, mutants were divided into different FoldX ddG intervals.

## Stable Regime (ddG < 0)

Within the stabilizing region:

- Spearman correlation approaches 0
- R² approaches 0
- Brightness dynamic range remains approximately 2.7-fold

At the same time, the average brightness difference between the top and bottom 25% mutants within this regime still reaches 1–1.5-fold, with highly significant statistical differences.

These observations indicate that once global folding stability is sufficiently maintained, fluorescence variation is no longer dominated by overall stability. Instead, local structural and functional factors likely become the primary determinants, including:

- Chromophore microenvironment changes
- Local side-chain conformational adjustments
- Charge redistribution
- Solvent accessibility variation

## Moderately Destabilized Regime (ddG 2–10)

In the intermediate destabilization region:

- Spearman correlation increases to approximately –0.20 to –0.24
- R² rises to 3–8%
- Functional retention decreases substantially

This suggests that structural destabilization becomes a major driver of fluorescence loss in this transition regime.

## Highly Destabilized Regime (ddG > 10)

In strongly destabilized mutants:

- Brightness enters a near-collapse functional plateau
- Correlation weakens again

Overall, stability exhibits a layered influence on function:

- Stability is a necessary condition for function preservation
- Stability dominates function mainly within the destabilization transition regime
- In stable regions, fluorescence is primarily controlled by local structural factors

---

# 3. Construction of a Structurally Safe Local Optimization Subspace

Based on the above findings, a structurally safe and functionally tunable mutational subspace was constructed to avoid extensive folding disruption.

## Filtering Strategy

The selection pipeline included:

- Using Consurf to identify 28 least-conserved residues
- Removing buried/internal positions
- Excluding residues near functional core regions
- Removing positions with high deleterious probability according to organizer-provided data

This process resulted in a restricted subspace containing 471 mutants.

## Statistical Properties of the Local Subspace

Within this subspace:

- Spearman correlation: ρ = –0.243
- R² = 0.047
- Fraction retaining ≥90% WT brightness: 91%

These results indicate that the explanatory power of global folding stability is substantially weakened in this local region, while most mutants retain good fluorescence function. This suggests that overall structural stability has already been largely secured.

Further analysis showed:

- WT brightness ranks 137th (~top 29%)
- Approximately 28.9% of mutants are brighter than WT
- Only 1.7% and 0.21% exceed WT brightness by >5% and >10%, respectively

This suggests that optimization potential still exists, although the achievable improvement is limited.

## High-Brightness Mutants Do Not Show Enhanced Stability

Interestingly, brighter mutants did not exhibit lower FoldX energies.

Instead:

- Top 5% brightness mutants: mean ddG = 0.81
- Top 1% brightness mutants: mean ddG = 2.84
- Significant difference from overall energy distribution: p = 0.0416

These results suggest that fluorescence enhancement does not arise from improved global stability and may instead involve a mild stability tradeoff.

Therefore, this subspace can be viewed as a:

> “Structurally tolerant but functionally fine-tuned” region.

---

# 4. Stability-Oriented Mutation Design

Based on the safe subspace, thermostability optimization was further performed.

## Mutation Library Construction

FoldX calculations were carried out for all single and double mutants of sfGFP. A combinatorial mutation library containing up to seven mutation sites was then constructed.

The top 1500 candidates with the largest predicted energy reductions were selected for downstream combination design.

## Multi-Objective Screening Using Pareto Ranking

To balance stability enhancement and functional preservation, a naive Pareto ranking strategy was employed.

This approach avoids manually assigning weights to different objectives and instead identifies candidates that do not exhibit clear disadvantages across multiple criteria.

Finally:

- Top 30 candidate mutants were selected for molecular dynamics validation.

---

# 5. Molecular Dynamics Simulation and WT Similarity Analysis

To further identify mutants with WT-like dynamic behavior, molecular dynamics (MD) simulations were performed using GROMACS.

## Simulation Settings

- Force field: CHARMM36
- Water model: TIP3P

The goal of this stage was not to further enhance fluorescence, but rather to preserve WT-like conformational and dynamic behavior while improving structural stability.

---

# 6. Multi-Metric Dynamic Screening

After MD simulations, trajectories were analyzed using two primary metrics:

## RMSD

Used to measure overall structural deviation from WT.

## JSD (Jensen–Shannon Divergence)

Used to quantify differences in conformational distributions relative to WT.

Because different cutoff choices may influence results, both RMSD and JSD rankings were computed under multiple cutoff conditions.

Subsequently:

- Rankings across all cutoffs were aggregated
- Average rankings were calculated

To avoid manually assigning metric weights, naive Pareto ranking was again applied for multi-objective optimization.

Finally:

- Six stabilized mutants with dynamic behavior most similar to WT were automatically identified.

---

# 7. Overall Design Logic

This study establishes a multi-level rational protein design framework integrating:

- Statistical analysis
- Stability optimization
- Functional preservation
- Dynamic validation

The workflow progressively narrows the candidate space from global statistical relationships to fine-grained dynamic screening.

First, large-scale mutational analysis established the global relationship between stability and function, demonstrating that stability is an essential prerequisite for fluorescence preservation.

Next, a structurally safe local mutational space was constructed to minimize large-scale folding disruption, shifting the optimization focus from:

> “Avoiding destabilization”

to:

> “Fine-tuning local functional properties”.

Subsequently, FoldX-based stability design and Pareto multi-objective optimization were applied to reduce bias introduced by single-metric selection.

Finally, molecular dynamics simulations combined with RMSD/JSD-based dynamic analysis enabled further screening of mutants with WT-like conformational behavior.

Overall, this project presents a hierarchical protein engineering framework that simultaneously considers:

- Statistical regularities
- Structural stability
- Functional retention
- Dynamic similarity to WT

thereby providing a comprehensive strategy for rational GFP optimization.


