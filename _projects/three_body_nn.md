---
layout: page_w_pdf
title: Three-Body Problem NN
description: Neural networks for the chaotic three-body problem, in PyTorch.
img: assets/img/three_body_nn_thumb.png
repo: https://github.com/stommen/three-body-nn
category: Personal Projects
display_categories:
horizontal: false
---

<!-- markdownlint-disable MD033 -->

<p>A personal project extending <a href="https://stommen.github.io/reports/project_2_tif285/" target="_blank" rel="noopener noreferrer">Project 2</a> of the <a href="https://stommen.github.io/courses/tif285/" target="_blank" rel="noopener noreferrer">TIF285-course</a> at Chalmers.</p>

<p style="text-align:center; font-size:35px">Neural Networks for the Chaotic Three-Body Problem</p>

<p style="text-align:center; font-size:20px">– Can a neural network replace a numerical integrator, and does adding a physics term to the loss help?</p>

<p style="text-align:center; font-size:18px">Oscar Stommendal</p>

<p style="text-align:center; font-size:18px; font-weight: bold">Summary</p>

<p style="text-align:left; font-size:16px">Following Breen et al. <a href="https://arxiv.org/abs/1910.07291" target="_blank" rel="noopener noreferrer">[1]</a>, I simulate 4000 planar, equal-mass three-body trajectories with REBOUND <a href="https://arxiv.org/abs/1110.4876" target="_blank" rel="noopener noreferrer">[2]</a>, train a dense MLP and an LSTM in PyTorch to map (time, initial condition) to the full state, and add an energy-conservation penalty to the loss, MAE \( + \, \alpha \, \cdot \) energy drift. \( \alpha \) is swept over six values with two seeds each, and everything is evaluated on 550 held-out initial conditions never seen in training.</p>

<p style="text-align:left; font-size:16px">The best model (LSTM, \( \alpha = 0 \)) reaches a test position MAE of <b>0.137</b> (N-body length units, over \( t \in [0, 5] \)). The error stays below 0.03 up to \( t = 1 \), then grows 30–40× from \( t = 0.5 \) to \( t = 5 \), with the biggest jump at the first close encounter. The energy term buys a lot of physics for little accuracy: at the \( \alpha \) chosen on validation (\( \alpha = 0.03 \)) the median energy drift falls <b>3.4×</b> for the MLP and <b>2.7×</b> for the LSTM, at a cost of only +2 % and +4 % in test MAE. A perturbation test shows that the remaining error is mainly model error rather than the chaos limit, and that the networks are about 10× less sensitive to their initial conditions than the true dynamics.</p>

<p style="text-align:center; font-size:18px; font-weight: bold">What is new compared with the TIF285 project</p>

<p style="text-align:left; font-size:16px">The course project (with Jonatan Haraldsson, in Keras) trained dense, Conv1D and LSTM networks on the Brutus data of Breen et al. and added an energy term to the loss with \( \alpha = 0.01 \). The energy term improved energy conservation but made the trajectories visually less similar to the true ones, and the report suggested tuning \( \alpha \) as future work. This project is a fresh re-implementation in PyTorch that does exactly that:</p>

<!-- prettier-ignore-start -->

| | TIF285 (2024) | This project |
|---|---|---|
| Framework | Keras | PyTorch |
| Data | Brutus data from Breen et al. (7623 trajectories) | Own REBOUND/IAS15 simulations (3670 after a quality cut) |
| Split | 90 % train / 10 % validation | 70 / 15 / 15 train / validation / **held-out test** |
| Evaluation | Mainly visual comparison of trajectories | Test MAE, error vs horizon, energy drift, perturbation test |
| Energy term $$\alpha$$ | $$\alpha = 0.01$$, a few values tried | Sweep over 6 values × 2 seeds, chosen on validation |
| Recurrent model | LSTM did worse than the dense network | LSTM did better than the dense MLP |
{: .table .table-sm}

<!-- prettier-ignore-end -->

<p style="text-align:center; font-size:18px; font-weight: bold">Results</p>

<p style="text-align:left; font-size:16px">Position MAE on the test set is 0.01–0.03 up to \( t = 1 \), jumps by ~10× between \( t = 1 \) and \( t = 1.5 \), and then grows steadily. 94 % of the test trajectories have a close encounter (separation \( < 0.1 \)), the first one at a median \( t \approx 1.15 \). The LSTM's spike at \( t = 0 \) is a "cold start": it begins from an empty memory.</p>

<div class="row justify-content-sm-center">
  <div class="col-sm-9 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/three_body_nn/fig_error_vs_horizon.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Prediction error against horizon" %}
  </div>
</div>
<div class="caption">Position error against prediction horizon on the 550 held-out initial conditions.</div>

<p style="text-align:left; font-size:16px">Increasing \( \alpha \) trades accuracy for energy conservation. The table below shows the two models at \( \alpha = 0 \) and at the \( \alpha \) chosen on validation (★, lowest validation drift with at most 5 % higher validation MAE than \( \alpha = 0 \)). The full sweep is in the <a href="https://github.com/stommen/three-body-nn#results" target="_blank" rel="noopener noreferrer">repository</a>.</p>

<!-- prettier-ignore-start -->

| Model | $$\alpha$$ | Test MAE (positions) | Energy drift, median |
|---|---|---|---|
| Dense MLP | 0 | 0.179 ± 0.004 | 0.308 ± 0.014 |
| Dense MLP | 0.03 ★ | 0.185 ± 0.001 | 0.091 ± 0.000 |
| LSTM | 0 | **0.137 ± 0.002** | 0.181 ± 0.002 |
| LSTM | 0.03 ★ | 0.153 ± 0.001 | **0.068 ± 0.002** |
{: .table .table-sm}

<!-- prettier-ignore-end -->

<div class="row justify-content-sm-center">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/three_body_nn/fig_alpha_tradeoff.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Alpha trade-off" %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/three_body_nn/fig_sensitivity.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Chaos vs model error" %}
  </div>
</div>
<div class="caption">Left: the trade-off between test error and energy drift as \( \alpha \) is varied. Right: 100 test initial conditions nudged by \( 10^{-3} \). The true trajectories diverge ~100× by \( t = 5 \), the networks' outputs only ~10× as much, and their actual errors sit 8–20× above the chaotic divergence, so most of the error is model error.</div>

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/three_body_nn/fig_energy_drift.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Energy drift against time" %}
  </div>
</div>
<div class="caption">Relative energy drift against time for each value of \( \alpha \).</div>

<p style="text-align:center; font-size:18px; font-weight: bold">Method in brief</p>

<p style="text-align:left; font-size:16px">The bodies start at rest at \( (1, 0) \), \( (x_2, y_2) \) and \( -(\mathbf{r}_1 + \mathbf{r}_2) \), with \( (x_2, y_2) \) uniform in the left unit half-disc, and are integrated with REBOUND/IAS15 to \( t = 5 \). Trajectories with an integrator energy error above \( 10^{-6} \) are dropped (330 of 4000). The data is split by initial condition, so no time step of a test trajectory is ever trained on. The networks predict the positions and velocities of bodies 1 and 2, and body 3 follows from zero centre of mass and zero total momentum, so those laws hold exactly. Training uses Adam with cosine learning-rate decay, and the best epoch is chosen on validation.</p>

<p style="text-align:left; font-size:16px">This is a study of the method, not a usable replacement for an integrator: positions are only accurate to ~0.01 before the first close encounter, there are only two seeds per setting, and neither architecture was hyperparameter-tuned.</p>

<p style="text-align:left; font-size:14px; font-style: italic">[1] P. G. Breen, C. N. Foley, T. Boekholt, S. Portegies Zwart, "Newton versus the machine: solving the chaotic three-body problem using deep neural networks", MNRAS 494, 2465 (2020). <br>
[2] H. Rein, S.-F. Liu, "REBOUND: an open-source multi-purpose N-body code for collisional dynamics", A&A 537, A128 (2012).</p>

<p style="text-align:left; font-size:16px; font-style: italic; font-weight: bold">You can find the code on GitHub from the icon at the top of this page.</p>
