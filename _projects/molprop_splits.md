---
layout: page_w_pdf
title: Molecular Property Splits
description: Random vs scaffold vs cluster splits for molecular property prediction.
img: assets/img/molprop_splits_thumb.png
repo: https://github.com/stommen/molprop-splits
category: Personal Projects
display_categories:
horizontal: false
---

<!-- markdownlint-disable MD033 -->

<p style="text-align:center; font-size:35px">Honest Splits for Molecular Property Prediction</p>

<p style="text-align:center; font-size:20px">– How much of a model's apparent skill at predicting a molecular property survives a harder train/test split?</p>

<p style="text-align:center; font-size:18px">Oscar Stommendal</p>

<p style="text-align:center; font-size:18px; font-weight: bold">Summary</p>

<p style="text-align:left; font-size:16px">I predict aqueous solubility (ESOL, 1117 molecules) and lipophilicity (logD at pH 7.4, 4200 molecules) from RDKit Morgan fingerprints plus eight descriptors, and fit the same four regressors – a train-mean baseline, ridge regression, a random forest and gradient boosting – under three splits: <b>random</b>, <b>Bemis–Murcko scaffold</b> and a <b>Butina fingerprint-cluster</b> split, with five seeds each. That is 120 fits, and the only thing that changes between the columns of the results tables is the split.</p>

<p style="text-align:left; font-size:16px">The headline is that <b>the penalty for a harder split is large, and the two datasets disagree about which split is harder.</b> For gradient boosting, going from a random to a scaffold split costs <b>+42 % RMSE on ESOL</b> but only <b>+8 % on Lipophilicity</b>, while a cluster split costs <b>+9 % on ESOL</b> and <b>+21 % on Lipophilicity</b>. Reporting one number from one split therefore says little about how a model will behave on the next compound. What does generalise is the <b>domain of applicability</b>: the error falls steadily with how similar a test molecule is to its nearest training molecule, from 0.95 to 0.59 log units on ESOL and from 0.98 to 0.48 on Lipophilicity.</p>

<p style="text-align:left; font-size:16px">This is the cheminformatics version of the spatial-block cross-validation in my <a href="https://stommen.github.io/projects/radio_signal_pipeline/" target="_blank" rel="noopener noreferrer">radio signal-strength pipeline</a>: the same question in a different domain. Neighbouring rows in a drive test, like molecules on the same scaffold, are not independent, and a split that ignores that reports an error roughly half the real one.</p>

<p style="text-align:center; font-size:18px; font-weight: bold">Results</p>

<p style="text-align:left; font-size:16px">Test fraction 0.2, five seeds, mean ± standard deviation over seeds. The split groups (scaffolds, clusters) are fixed per dataset, and the seed shuffles which whole groups go to the test set, so every seed is a genuinely different split.</p>

<p style="text-align:left; font-size:16px"><b>ESOL solubility</b> (n = 1117), RMSE in log mol/L:</p>

<!-- prettier-ignore-start -->

| Model | Random | Scaffold | Cluster | Scaffold vs random | Cluster vs random |
|---|---|---|---|---|---|
| Train-mean baseline | 2.123 ± 0.103 | 2.395 ± 0.416 | 2.018 ± 0.192 | +13 % | −5 % |
| Ridge regression | 1.023 ± 0.041 | 1.410 ± 0.085 | 1.208 ± 0.092 | +38 % | +18 % |
| Random forest | 0.781 ± 0.085 | 1.304 ± 0.181 | 1.001 ± 0.142 | +67 % | +28 % |
| **Gradient boosting** | **0.624 ± 0.044** | **0.884 ± 0.095** | **0.678 ± 0.026** | **+42 %** | **+9 %** |
{: .table .table-sm}

<!-- prettier-ignore-end -->

<p style="text-align:left; font-size:16px"><b>Lipophilicity</b> logD at pH 7.4 (n = 4200), RMSE in log units:</p>

<!-- prettier-ignore-start -->

| Model | Random | Scaffold | Cluster | Scaffold vs random | Cluster vs random |
|---|---|---|---|---|---|
| Train-mean baseline | 1.205 ± 0.031 | 1.193 ± 0.065 | 1.213 ± 0.069 | −1 % | +1 % |
| Ridge regression | 0.808 ± 0.036 | 0.861 ± 0.033 | 0.980 ± 0.020 | +7 % | +21 % |
| Random forest | 0.770 ± 0.022 | 0.833 ± 0.051 | 0.930 ± 0.037 | +8 % | +21 % |
| **Gradient boosting** | **0.671 ± 0.031** | **0.723 ± 0.031** | **0.814 ± 0.037** | **+8 %** | **+21 %** |
{: .table .table-sm}

<!-- prettier-ignore-end -->

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/molprop_splits/fig_rmse_by_split.png" class="img-fluid rounded z-depth-1" zoomable=true alt="RMSE by model and split" %}
  </div>
</div>
<div class="caption">RMSE for each model under the three splits. For the three real models, every increase is significant at p &lt; 0.05 (Welch t-test over the five seeds), except ESOL gradient boosting on the cluster split (p = 0.051).</div>

<p style="text-align:left; font-size:16px"><b>The model ranking is stable; the numbers are not.</b> Gradient boosting wins all six dataset × split combinations, and the random forest beats ridge in all six. If you only want to know which model to use, any split will do. If you want to know how well it will work, the split is most of the answer.</p>

<p style="text-align:left; font-size:16px"><b>On Lipophilicity, a scaffold split is barely harder than a random one.</b> The mean Tanimoto similarity from a test molecule to its nearest training molecule is 0.647 under a random split, only drops to 0.566 under a scaffold split, but falls to 0.404 under the cluster split. Lipophilicity has 2408 distinct scaffolds for 4200 molecules, and 44 % of the molecules sit in a scaffold group of one, so removing a scaffold removes almost nothing: a near-identical analogue with a different ring system stays in training.</p>

<p style="text-align:left; font-size:16px"><b>On ESOL, the scaffold split is harder than the cluster split even at the same distance.</b> Both put the test set at almost identical mean similarity (0.434 vs 0.433), yet gradient boosting scores 0.884 on the scaffold split and 0.678 on the cluster split. ESOL's scaffold groups are chemically coherent classes (the largest "scaffold" is the empty one: 316 acyclic molecules, 28 % of the set), so removing one removes a whole region of the target distribution, not just of the feature space.</p>

<p style="text-align:center; font-size:18px; font-weight: bold">Domain of applicability</p>

<p style="text-align:left; font-size:16px">For each test molecule I take the Tanimoto similarity to its nearest training molecule, on the same fingerprints the model sees, and bin the test set by it. Rows from all splits and seeds are pooled, giving one curve over 3345 (ESOL) and 12 600 (Lipophilicity) test predictions.</p>

<!-- prettier-ignore-start -->

| Similarity to nearest training molecule | ESOL: molecules | ESOL: RMSE | Lipo: molecules | Lipo: RMSE |
|---|---|---|---|---|
| < 0.3 | 567 | 0.946 | 1536 | 0.975 |
| 0.3 – 0.4 | 714 | 0.831 | 2759 | 0.834 |
| 0.4 – 0.5 | 616 | 0.729 | 1691 | 0.797 |
| 0.5 – 0.6 | 640 | 0.574 | 1440 | 0.711 |
| 0.6 – 0.8 | 601 | 0.603 | 3716 | 0.604 |
| > 0.8 | 207 | 0.588 | 1458 | 0.483 |
{: .table .table-sm}

<!-- prettier-ignore-end -->

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/molprop_splits/fig_error_vs_similarity.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Error against similarity to the training set" %}
  </div>
</div>
<div class="caption">Gradient-boosting error against the Tanimoto similarity to the nearest training molecule, per split, with the number of test molecules in each bin below.</div>

<p style="text-align:left; font-size:16px"><b>A single number hides a factor of two.</b> A chemist bringing a molecule with no close analogue in the training set should be told 0.95 log units, not the headline 0.67, while one working inside a known series can be told 0.5. The model is also slightly optimistic about dissimilar molecules: it shrinks its predictions towards the training mean.</p>

<p style="text-align:center; font-size:18px; font-weight: bold">How much does the cluster cutoff matter?</p>

<p style="text-align:left; font-size:16px">A cluster split has a free parameter that the scaffold split does not: the Butina distance cutoff. Too tight a cutoff gives mostly singleton clusters, and the split collapses towards a random one. Sweeping it shows that Lipophilicity responds as expected (coarser clusters, lower test-set similarity, higher error), while <b>ESOL does not respond at all</b>: with 1117 molecules there is not enough chemistry for a fingerprint-cluster split to bite.</p>

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/molprop_splits/fig_cutoff_sensitivity.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Cutoff sensitivity" %}
  </div>
</div>
<div class="caption">Gradient-boosting RMSE (left) and mean similarity to the nearest training molecule (right) against the Butina cutoff. The dotted line marks the cutoff (0.65) used in the tables above.</div>

<p style="text-align:center; font-size:18px; font-weight: bold">Which split would I trust before a wet-lab experiment?</p>

<p style="text-align:left; font-size:16px"><b>The cluster split, and I would quote the applicability curve rather than any single RMSE.</b> A project team asking whether to synthesise a compound is asking how far that molecule sits from anything the model has seen. The random split measures interpolation inside a series. The scaffold split is the field's default and is cheap and interpretable, but it can be nearly as optimistic as random when a dataset has many small scaffold groups (Lipophilicity), and pessimistic for reasons unrelated to distance when it removes a whole chemical class (ESOL). The cluster split measures what it claims to in both datasets, at the cost of a cutoff you have to defend.</p>

<p style="text-align:center; font-size:18px; font-weight: bold">Method in brief</p>

<p style="text-align:left; font-size:16px">SMILES are canonicalised with RDKit, and duplicate molecules are collapsed to their mean target <i>before</i> splitting, so that copies of one molecule cannot land in both train and test. The features are a 2048-bit Morgan fingerprint (radius 2) concatenated with eight descriptors (molecular weight, Crippen logP, TPSA, rotatable bonds, H-bond donors and acceptors, ring count and fraction of sp³ carbons). Nothing is tuned per split, since that would confound split difficulty with search effort. For the grouped splits, whole groups are shuffled and poured into the test set until it reaches 20 %.</p>

<p style="text-align:left; font-size:16px">Limitations: five seeds on two small, curated MoleculeNet datasets, so the spreads describe how much the split choice wobbles, not how the result transfers to another assay. Nearest-neighbour Tanimoto is the simplest possible applicability measure; conformal prediction or an ensemble-variance interval would give calibrated per-molecule intervals.</p>

<p style="text-align:left; font-size:14px; font-style: italic">Data: Z. Wu et al., "MoleculeNet: a benchmark for molecular machine learning", Chem. Sci. 9, 513 (2018), <a href="https://arxiv.org/abs/1703.00564" target="_blank" rel="noopener noreferrer">arXiv:1703.00564</a>; J. S. Delaney, "ESOL: estimating aqueous solubility directly from molecular structure", J. Chem. Inf. Comput. Sci. 44, 1000 (2004); the Lipophilicity set is curated from ChEMBL. <br>
Methods: G. W. Bemis and M. A. Murcko, J. Med. Chem. 39, 2887 (1996) (scaffolds); D. Butina, J. Chem. Inf. Comput. Sci. 39, 747 (1999) (clustering); D. Rogers and M. Hahn, J. Chem. Inf. Model. 50, 742 (2010) (fingerprints). The full reference list is in the repository.</p>

<p style="text-align:left; font-size:16px; font-style: italic; font-weight: bold">You can find the code on GitHub from the icon at the top of this page.</p>
