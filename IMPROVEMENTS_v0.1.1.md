# Future Improvements for HBOptimize

This document tracks potential enhancements and extensions for future releases.

---

## High-Priority (Next Release)

### 1. **Visualization Tools**
Add progress tracking and diagnostic plots:
- Convergence plot (best objective vs iteration)
- Acquisition function surface (1D/2D slices)
- Posterior mean/uncertainty visualization
- Parameter importance analysis

**Impact:** Better user insight into optimization progress.

**Effort:** Medium (matplotlib integration)

---

### 2. **Thompson Sampling for Batch Parallelism**
Replace Kriging Believer with proper Thompson Sampling:
1. Sample function from GP posterior
2. Optimize sampled function (cheap)
3. Fantasize as pending with sampled value
4. Repeat for batch size

**Impact:** Better batch diversity, noise-aware parallel suggestions.

**Effort:** Low (GP already has `sample_y()`)

**Reference:** Kandasamy et al. (2018), Hernández-Lobato et al. (2017)

---

### 3. **Early Stopping / Convergence Detection**
Add automatic termination when optimization plateaus:
- Track credible improvement: `P(y_new < y_best - ε | data)`
- Stop if `P < threshold` for K consecutive iterations
- Return convergence diagnostics

**Impact:** Save compute on already-converged runs.

**Effort:** Low (use GP posterior)

---

### 4. **Additional Risk Estimators**
Beyond CV, add:
- **SURE** (Stein's Unbiased Risk Estimator) for linear models
- **GCV** (Generalized Cross-Validation) for fast denoising
- **Bootstrap** for small-sample scenarios
- **Stratified CV** for imbalanced data

**Impact:** Broader applicability.

**Effort:** Medium per estimator

---

## Medium-Priority

### 5. **Mixed-Variable Kernels (Product Kernel)**
Proper handling of categorical + continuous:
```
k((x_c, x_n), (x'_c, x'_n)) = k_Ham(x_c, x'_c) × k_Matern(x_n, x'_n)
```

**Current:** One-hot encoding + Euclidean distance (over-penalizes)

**Solution:** Implement product kernel or switch to GPyTorch

**Impact:** Better performance on mixed spaces (10-20% improvement expected)

**Effort:** High (sklearn limitation, need custom kernel or GPyTorch)

**Reference:** Garrido-Merchán & Hernández-Lobato (2020)

---

### 6. **Cost-Aware Acquisition**
Optimize evaluations per unit cost:
```
α_cost(x) = EI(x) / ĉ(x)
```
where `ĉ(x)` is predicted evaluation cost from a second GP.

**Impact:** Better for multi-fidelity, early stopping, variable-cost models.

**Effort:** Medium (fit second GP to logged times)

**Reference:** Swersky et al. (2013)

---

### 7. **Trust-Region Bayesian Optimization (TuRBO)**
For high-dimensional spaces (≥15 dims):
- Maintain local trust region around best point
- Optimize within region (avoids over-smooth global GP)
- Dynamically expand/contract region

**Impact:** 10-100x sample efficiency in 10-50D spaces.

**Effort:** High (separate trust region manager)

**Reference:** Eriksson et al. (2019)

---

### 8. **Conditional Parameters**
Support parameters that only matter for certain model types:
```python
Space({
    'model': Categorical(('ridge', 'rf')),
    'alpha': Real(1e-4, 1e2, active_when={'model': 'ridge'}),
    'n_estimators': Integer(10, 500, active_when={'model': 'rf'}),
})
```

**Current:** All parameters always active (wastes dimension)

**Impact:** More efficient search, clearer semantics.

**Effort:** High (conditional masks in transforms and kernels)

**Reference:** Hutter et al. (2011) - SMAC

---

### 9. **Multi-Objective Optimization**
Optimize multiple objectives simultaneously:
- Pareto frontier approximation
- Expected Hypervolume Improvement (EHVI)
- Trade-off visualization

**Use Cases:**
- Accuracy vs model size
- Performance vs training time
- Precision vs recall

**Effort:** High (different acquisition functions)

**Reference:** Daulton et al. (2020)

---

### 10. **Warm Starting / Transfer Learning**
Initialize from prior runs:
- Load previous observations
- Use as GP prior or initial data
- Meta-learning across datasets

**Impact:** Faster convergence when you have related past runs.

**Effort:** Medium (data serialization, GP initialization)

---

## Low-Priority / Research

### 11. **PAC-Bayes Objectives**
Minimize PAC-Bayes bounds instead of CV risk:
- Tighter generalization guarantees
- Principled for small sample sizes
- Requires distributional assumptions

**Effort:** High (research-level)

**Reference:** Rivasplata et al. (2020)

---

### 12. **Neural Network Surrogate**
Replace GP with deep kernel learning or neural process:
- Better scalability to 50+ dims
- Learned representations
- Amortized inference

**Effort:** Very High (new backend, GPyTorch or JAX)

**Reference:** Wilson et al. (2016), Garnelo et al. (2018)

---

### 13. **Ensemble Surrogates**
Combine multiple surrogate models:
- GP + Random Forest
- Epistemic uncertainty from ensemble disagreement
- Robustness to model misspecification

**Effort:** Medium

**Reference:** Hutter et al. (2011)

---

### 14. **Asynchronous Parallel Evaluation**
Support truly async workers:
- Submit jobs to queue
- Update model as results arrive
- Fantasize pending with current posterior

**Effort:** Medium (queue management, async API)

---

### 15. **Automatic Hyperparameter Selection**
Meta-optimize BO hyperparameters:
- GP kernel choice
- Acquisition function (EI vs UCB vs PI)
- Exploration parameters (κ, ξ)

**Effort:** Medium (nested optimization)

---

## Infrastructure Improvements

### 16. **Better Logging**
- Structured logs (JSON/CSV export)
- Progress bars (tqdm integration)
- Runtime profiling per component

---

### 17. **Checkpointing**
- Save/resume optimization state
- Periodic snapshots
- Crash recovery

---

### 18. **Hyperparameter Constraints**
Beyond bounds:
- Linear constraints: `α₁ + α₂ ≤ 1`
- Nonlinear constraints
- Integer constraints

---

### 19. **More Model Adapters**
Extend sklearn adapter:
- XGBoost, LightGBM, CatBoost
- PyTorch/TensorFlow neural nets
- Custom model registration API

---

### 20. **GPU Acceleration**
- GPyTorch backend for large GPs
- Batched acquisition optimization on GPU
- Parallel CV folds

---

## Documentation & Usability

### 21. **Tutorials**
- Step-by-step Jupyter notebooks
- Real-world case studies
- Best practices guide

---

### 22. **Benchmarking Suite**
Standard test functions:
- Branin, Hartmann, Ackley
- With noise variants
- Performance baselines

---

### 23. **Interactive Dashboard**
Web UI for monitoring:
- Real-time progress
- Interactive plots
- Parameter suggestion interface

---

## References

- **Eriksson et al. (2019):** Scalable Global Optimization via Local Bayesian Optimization (TuRBO)
- **Swersky et al. (2013):** Multi-Task Bayesian Optimization
- **Kandasamy et al. (2018):** Parallelised Bayesian Optimisation via Thompson Sampling
- **Hutter et al. (2011):** Sequential Model-Based Optimization for General Algorithm Configuration (SMAC)
- **Garrido-Merchán & Hernández-Lobato (2020):** Dealing with Categorical Variables in Bayesian Optimization
- **Daulton et al. (2020):** Differentiable Expected Hypervolume Improvement for Multi-objective BO
- **Wilson et al. (2016):** Deep Kernel Learning
- **Garnelo et al. (2018):** Neural Processes

---

## How to Contribute

If you'd like to work on any of these:

1. **Open an issue** on GitHub discussing the feature
2. **Share your approach** and get feedback
3. **Submit a PR** with implementation + tests
4. **Update docs** with usage examples

---

**Last Updated:** November 5, 2025
