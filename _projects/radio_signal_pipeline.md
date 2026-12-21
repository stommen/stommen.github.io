---
layout: page_w_pdf
title: Radio Signal Pipeline
description: Physics vs ML vs hybrid models for LTE signal strength.
img: assets/img/radio_signal_pipeline_thumb.png
repo: https://github.com/stommen/radio-signal-pipeline
category: Personal Projects
display_categories:
horizontal: false
---

<!-- markdownlint-disable MD033 -->

<p style="text-align:center; font-size:35px">Radio Signal-Strength Pipeline</p>

<p style="text-align:center; font-size:20px">– Physics vs ML vs hybrid models for predicting LTE signal strength from drive-test data.</p>

<p style="text-align:center; font-size:18px">Oscar Stommendal</p>

<p style="text-align:center; font-size:18px; font-weight: bold">Summary</p>

<p style="text-align:left; font-size:16px">A small, end-to-end data pipeline for LTE drive-test measurements: raw CSV files are ingested and validated into an SQLite database, features are built with SQL queries, and three models predicting the received signal strength (RSRP, dBm) are compared using spatial-block cross-validation.</p>

<!-- prettier-ignore-start -->

| Model | Idea |
|---|---|
| **Physics** | Log-distance path loss, $$\text{RSRP} = A - 10 \, n \log_{10}(d)$$, with $$A$$ and the exponent $$n$$ fitted per cell by least squares |
| **ML** | Gradient-boosted trees on distance, frequency, direction and position |
| **Hybrid** | The physics model + the same gradient-boosting model trained only on the **residual** the physics model leaves |
{: .table .table-sm}

<!-- prettier-ignore-end -->

<p style="text-align:left; font-size:16px">The models are scored on held-out 150 m × 150 m spatial blocks rather than random rows, so a model is always tested on streets it has never seen. On real drive-test data from DTU <a href="https://doi.org/10.21227/1xf4-eg98" target="_blank" rel="noopener noreferrer">[1]</a>, the physics model gives an RMSE of <b>9.8 dB</b>, gradient boosting <b>5.7 dB</b> and the hybrid <b>5.8 dB</b>. Learning from data cuts the error by about 40 % compared with the fitted path-loss model, and a naive random-row split would have reported half the true error (2.9 dB). The physics-informed idea follows the hybrid modelling in my earlier <a href="https://stommen.github.io/projects/ml_stat/" target="_blank" rel="noopener noreferrer">TIF285 projects</a>.</p>

<p style="text-align:center; font-size:18px; font-weight: bold">Data</p>

<p style="text-align:left; font-size:16px">The main dataset is <i>Mobile Communication System Measurements and Satellite Images</i> by J. Thrane and H. L. Christiansen (Technical University of Denmark, CC BY 4.0) <a href="https://doi.org/10.21227/1xf4-eg98" target="_blank" rel="noopener noreferrer">[1]</a>: LTE-A drive-test measurements around the DTU campus in Lyngby from three cells (two at 811 MHz, one at 2630 MHz), with position and distance to the serving cell. A synthetic generator writes files in the same format, so the same code runs on both. The synthetic "truth" is deliberately richer than the physics baseline: 3GPP TR 38.901 Urban Macro path loss, a sector antenna pattern, spatially correlated shadowing and residual fading. The synthetic data only shows that the pipeline and evaluation work, and says nothing about real networks.</p>

<p style="text-align:left; font-size:16px">The SQL step estimates each cell's position from its measurements, bins the samples into 10 m cells, averages power in linear units (mW, not dB) per cell and bin, and computes \( \log_{10}(d) \), bearing and the hold-out block id for each bin.</p>

<p style="text-align:center; font-size:18px; font-weight: bold">Results</p>

<p style="text-align:left; font-size:16px">Real DTU data: 57,586 samples, 57,238 after validation, giving 3,483 bins of 10 m in 79 blocks. 5-fold cross-validation, mean ± std over folds:</p>

<!-- prettier-ignore-start -->

| Model | RMSE, spatial-block CV [dB] | RMSE, random-row CV [dB] |
|---|---|---|
| Physics (log-distance, per cell) | **9.84 ± 1.73** | 9.27 ± 0.13 |
| ML (gradient boosting) | **5.69 ± 0.69** | 2.90 ± 0.08 |
| Hybrid (physics + ML on residual) | **5.76 ± 1.54** | 2.85 ± 0.10 |
{: .table .table-sm}

<!-- prettier-ignore-end -->

<div class="row justify-content-sm-center">
  <div class="col-sm-9 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/radio_signal_pipeline/rsrp_vs_distance.png" class="img-fluid rounded z-depth-1" zoomable=true alt="RSRP against distance with log-distance fits" %}
  </div>
</div>
<div class="caption">Bin-averaged RSRP against distance for the three cells, with the fitted log-distance models. Fitted path-loss exponents: \( n = 2.05 \) and \( 2.96 \) at 811 MHz and \( n = 3.40 \) at 2630 MHz.</div>

<p style="text-align:left; font-size:16px"><b>ML and hybrid beat physics clearly</b> (5.7 vs 9.8 dB). A single log-distance slope cannot capture the antenna pattern, buildings and terrain that a drive route crosses.</p>

<p style="text-align:left; font-size:16px"><b>The random split hides half the error.</b> On random rows ML scores 2.9 dB, and on unseen blocks 5.7 dB. Neighbouring 10 m bins share their shadowing, so with random rows the model can copy from the next bin along the street. The physics model has only two parameters per cell, so it cannot do that, and its score barely changes.</p>

<p style="text-align:left; font-size:16px"><b>The hybrid did not beat pure ML overall.</b> It had a lower error in 4 of 5 folds and in 7 of 8 distance bins, but it is much worse close to the mast (25–190 m: 9.8 vs 6.0 dB). There, the log-distance line extrapolates to a very strong signal, while in reality the receiver sits below the main beam of the antenna. On this data the two are tied.</p>

<p style="text-align:left; font-size:16px"><b>No "hybrid wins when data is scarce" effect.</b> On the learning curve, the hybrid and ML models stay within each other's error bars at every training size. With about 160 training bins, the two-parameter physics model is as good as either.</p>

<div class="row justify-content-sm-center">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/radio_signal_pipeline/error_vs_distance.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Error against distance" %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/radio_signal_pipeline/learning_curve.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Learning curve" %}
  </div>
</div>
<div class="caption">Left: held-out error against distance to the cell. Right: learning curve, training on random subsets of whole blocks.</div>

<p style="text-align:left; font-size:14px; font-style: italic">[1] J. Thrane and H. L. Christiansen, "Mobile Communication System Measurements and Satellite Images", IEEE DataPort (2019), doi:10.21227/1xf4-eg98, CC BY 4.0. Used in Thrane, Zibar & Christiansen, <i>IEEE Access</i> 8 (2020).</p>

<p style="text-align:left; font-size:16px; font-style: italic; font-weight: bold">You can find the code on GitHub from the icon at the top of this page.</p>
