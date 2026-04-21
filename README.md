# Adversarial Robustness via φ-DRO: Curvature, Calibration, Detectability, and Generalization

> **Master's Thesis — M.Sc. Mathematics**
> Birla Institute of Technology and Science, Pilani — K.K. Birla Goa Campus
> **Chozhan Murugan** | 2021B4A40019G
> Supervised by Mr. Dureen Jayaram & Dr. Anupamma Sharma | April 2026

---

## The Problem in One Sentence

Modern AI systems — image classifiers, speech recognizers, fraud detectors, self-driving perception — can be fooled by tiny, invisible changes to their inputs. This thesis provides mathematical guarantees about when and how to defend against that.

---

## What This Thesis Does

AI models are accurate but fragile. A few altered pixels can turn a correctly classified "7" into a confident "2." These **adversarial examples** are not bugs in any single model — they are a fundamental vulnerability of how modern machine learning works.

This thesis develops a unified mathematical framework based on **φ-divergence regularized Distributional Robust Optimization (φ-DRO)** that answers three foundational questions:

### Q1 — What makes a model robust?

**Answer: Smoothness.** Theorem 3.1 (the φ-Dual Curvature Lemma) proves that φ-DRO implicitly adds a penalty proportional to the squared gradient norm of the model. The strength of this penalty is controlled by a single parameter: **φ″(1)**, the curvature of the divergence generator. This mathematically explains why techniques like gradient penalties, spectral normalization, and Lipschitz constraints all improve robustness — they are all doing the same thing φ-DRO does implicitly.

### Q2 — Can adversarial attacks be detected?

**Answer: Yes — but only above a precise threshold.** Theorem 5.1 (the Detectability Threshold) establishes a critical perturbation radius ρ*. Below ρ*, no threshold-based detector can distinguish clean from adversarial inputs — this is a mathematical impossibility, not a limitation of any particular algorithm. Above ρ*, a detector built from the φ-DRO dual score ψ_η succeeds with provable error guarantees.

### Q3 — How much does robustness cost?

**Answer: A predictable amount.** Theorem 6.1 (Generalization Scaling) shows that the gap between robust and standard accuracy scales as **ρ²/η**, governed by the perturbation radius, regularization strength, and the model's gradient norm. This converts the robustness–accuracy tradeoff from a guessing game into a calculable quantity.

---

## Key Results (Empirical)

The detectability theorem (M2) was validated experimentally on MNIST using a tanh-activated MLP that genuinely satisfies the thesis's smoothness assumptions.

| Attack Radius (ε) | Attack Success Rate | Detection AUC |
|:---:|:---:|:---:|
| 0.01 | 5.3% | 0.611 |
| 0.02 | 14.3% | 0.724 |
| 0.05 | 66.3% | **0.942** |
| 0.10 | 98.7% | **0.997** |
| 0.15 | 100% | **1.000** |
| 0.20 | 100% | **1.000** |
| 0.30 | 100% | **1.000** |

**The punchline:** At ε = 0.05, the attack fools 66% of images — but the detector catches 94% of them. The model fails. The detector succeeds.

### AUC vs Attack Radius

The plot below shows the sigmoidal transition predicted by Theorem M2: detection AUC rises from near-chance (~0.6) to perfect (1.0) as the attack radius crosses the critical threshold ρ* ≈ 0.03–0.04.

![AUC vs Radius](experiment/results/m2_auc_vs_radius.png)

### Clean vs Adversarial Examples

Top row: clean MNIST digits, all correctly classified. Bottom row: the same digits after PGD attack at ε = 0.15. All are misclassified (red labels), yet still recognizable to a human.

![Clean vs Adversarial](experiment/results/m2_examples.png)

---

## Technical Contributions

Seven novel results, each positioned against the existing literature:

| # | Contribution | Status |
|---|---|---|
| 1 | **φ″(1) as the robustness coefficient** — identifies the single parameter controlling penalty strength across the entire φ-divergence family, with uniform O(ρ³) remainder | New |
| 2 | **Multiclass calibration of the φ-DRO surrogate** — minimizing the φ-DRO loss leads to Bayes-optimal decisions (Theorem 3.2) | New |
| 3 | **AL₀₋₁ limit** — φ-DRO recovers the geometry of the known-consistent adversarial surrogate in the small-radius limit (Theorem 3.3) | New |
| 4 | **Detectability threshold** — the first sharp impossible/possible boundary for adversarial detection in the DRO framework (Theorem 5.1) | **Entirely new** |
| 5 | **Empirical detection protocol** — closed-form chi-squared estimator ψ̂_η = mean + var/(2η), validated on MNIST with genuine C¹˙¹ model | New |
| 6 | **Sample-level generalization bound** — separates Rademacher complexity of model class from gradient class using Maurer's vector contraction (Theorem 6.2) | New |
| 7 | **Structural diagnostic via worked example** — exact closed form for chi-squared + linear reveals that curvature term vanishes from detection in linear regime | New insight |

---

## How It Compares to Existing Work

| | **Sinha, Namkoong, Duchi (2018)** | **TRADES (Zhang et al. 2019)** | **Awasthi et al. (2021–23)** | **This Thesis** |
|---|---|---|---|---|
| **Approach** | Wasserstein DRO | Output-distribution regularization | Surrogate loss analysis | φ-divergence DRO |
| **Gradient penalty** | ✅ (via transport cost) | ✅ (via Fisher information) | — | ✅ (via conjugate curvature) |
| **Calibration proof** | ❌ | ❌ | ✅ (for hand-designed losses) | ✅ (automatic from formulation) |
| **Detection threshold** | ❌ | ❌ | ❌ | ✅ |
| **Generalization bound** | Population only | Empirical only | — | Population + sample-level |
| **Parametric family** | Single (per transport cost) | Single algorithm | Analyzes given losses | Family parameterized by φ |

---

## Scope & Honest Limitations

**This framework applies to:**
- Image classifiers (CNNs, Vision Transformers)
- Audio and speech models
- Sensor fusion (self-driving, robotics)
- Tabular neural networks with continuous features
- Scientific ML surrogates
- Recommender systems with dense embeddings

**This framework does NOT apply to:**
- Tree-based models (XGBoost, Random Forests, LightGBM)
- Large language models in the discrete token-attack regime
- Rule-based or symbolic systems
- Non-differentiable models

Being explicit about what the theory covers and what it doesn't is, in research, a contribution in its own right.

---

## Repository Structure

```
Adversarial-Robustness-via--DRO-Thesis/
│
├── README.md                                              # You are here
│
├── experiment/
│   ├── Adversarial_Robustness_via_φ-DRO_example.ipynb     # Full M2 demo notebook
│   │                                                       # (14 cells, fully documented)
│   └── results/
│       ├── m2_auc_vs_radius.png                            # AUC vs attack radius plot
│       ├── m2_examples.png                                 # Clean vs adversarial digits
│       └── Output_for_experiment.jpg                       # Additional experiment output
│
└── (thesis document available upon request)
```

---

## Reproduce the Experiment

### Requirements

```bash
pip install torch torchvision scikit-learn matplotlib numpy scipy
```

Python 3.9+ required. No GPU needed — runs in ~10–15 minutes on a laptop CPU.

### Run

```bash
git clone https://github.com/ChozhanMurugan/Adversarial-Robustness-via--DRO-Thesis.git
cd Adversarial-Robustness-via--DRO-Thesis
jupyter notebook experiment/Adversarial_Robustness_via_φ-DRO_example.ipynb
```

Run all cells top to bottom. The notebook:
1. Trains a tanh MLP on MNIST (~60 seconds)
2. Attacks it with PGD at 7 radii
3. Computes the ψ_η detection statistic on clean and adversarial images
4. Produces the AUC curve, histograms, and example images

### Why Tanh?

The thesis requires the model to be Lipschitz and C¹˙¹ (twice differentiable with Lipschitz gradient). Tanh is C∞ with |tanh′(x)| ≤ 1, so the model genuinely satisfies all theoretical assumptions. ReLU would technically violate C¹˙¹ at zero. Most adversarial robustness papers ignore this; this experiment does not.

---

## Skills Demonstrated

- **Mathematical research:** Proved 7 original theorems in convex analysis, measure theory, and statistical learning theory
- **Experimental design:** Built and validated a detection protocol on real data with honest methodology
- **Scientific computing:** PyTorch, NumPy, SciPy, Matplotlib, Jupyter
- **Technical writing:** 20-page thesis with formal proofs, plain-English explanations, and honest scope delimitation
- **Intellectual honesty:** Explicitly stated what the framework does not cover, diagnosed and fixed an experimental artifact (AUC drop under predicted-label scoring), and distinguished theoretical guarantees from empirical observations

---

## Contact

**Chozhan Murugan**
BITS Pilani — Goa Campus | M.Sc. Mathematics | 2021B4A40019G

---

## References

- Awasthi, P., Frank, N., Mao, A., Mohri, M., and Zhong, Y. (2021). Calibration and consistency of adversarial surrogate losses. *NeurIPS*.
- Bartlett, P., Foster, D., and Telgarsky, M. (2017). Spectrally-normalized margin bounds for neural networks. *NeurIPS*.
- Goodfellow, I., Shlens, J., and Szegedy, C. (2015). Explaining and harnessing adversarial examples. *ICLR*.
- Madry, A., Makelov, A., Schmidt, L., Tsipras, D., and Vladu, A. (2018). Towards deep learning models resistant to adversarial attacks. *ICLR*.
- Maurer, A. (2016). A vector-contraction inequality for Rademacher complexities. *ALT*.
- Sinha, A., Namkoong, H., and Duchi, J. (2018). Certifying some distributional robustness with principled adversarial training. *ICLR*.
- Zhang, H., Yu, Y., Jiao, J., Xing, E., El Ghaoui, L., and Jordan, M. (2019). Theoretically principled trade-off between robustness and accuracy. *ICML*.
