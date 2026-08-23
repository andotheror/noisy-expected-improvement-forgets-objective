# Noisy Expected Improvement Forgets the Objective

## Abstract

Expected improvement (EI) is commonly applied to noisy Bayesian optimization by inserting the best observed noisy value into the analytic acquisition formula. We characterize the resulting policy under a well-specified continuous Gaussian process prior and Gaussian observation noise. The best observation diverges at the Gaussian extreme-value scale, while all posterior means remain bounded almost surely. A deterministic comparison then shows that EI selects a point whose posterior standard deviation is within $1-O(1/\sqrt{\log t})$ of the maximum. Thus noisy best-observation EI becomes maximum-variance design and asymptotically forgets the objective. This has sharply different implications for bandit and optimization metrics. On any finite domain with a strictly positive-definite prior covariance, every fixed-quality approximate EI policy has linear cumulative regret. Exact EI allocates every point frequency $1/m$. Nevertheless, the posterior-mean recommendation is eventually optimal. On compact domains, we prove the proper simple-regret guarantee $O(\sqrt{\gamma_T\log T/T})$ almost surely, where $\gamma_T$ is maximum information gain, and give a uniform high-probability version after an explicit burn-in. We also show that the raw noisy error used in recent analyses tends to $-\infty$, so its convergence upper bounds do not certify optimization. These results resolve the long-run behavior of a standard noisy EI heuristic and separate observation extremes, cumulative regret, and recommendation quality.

## Contributions

First, we prove a pathwise equivalence between BOI-EI and maximum-variance
reduction (MVR). Every $\eta$-approximate EI maximizer has posterior standard
deviation at least

$$\eta\left(1-O((\log t)^{-1/2})\right)
 \max_x s_t(x).$$

The statement holds on compact domains for any nonzero continuous GP with
continuous paths. We also give a finite-confidence burn-in after which BOI-EI
is uniformly a fixed-factor MVR policy.

Second, we derive opposite consequences for two standard goals. On a finite
$m$-point domain with any strictly positive-definite covariance, every
$\eta$-weak BOI-EI policy assigns each point asymptotic lower frequency
$\eta^2/m$. Its cumulative regret is linear almost surely. Exact BOI-EI
queries every point with limiting frequency $1/m$, so its normalized regret
converges to the uniform average suboptimality. This includes finite
restrictions of squared-exponential and Matern kernels. At the same time, a
posterior-mean recommendation is eventually exactly optimal.

Third, on general compact domains, BOI-EI inherits MVR's posterior contraction.
Under a polynomial metric-entropy condition, its recommendation satisfies

$$f(\widehat x_T)-\min_x f(x)
 =O\\!\left(\sqrt{\frac{\gamma_T\log T}{T}}\right)
 \quad\text{almost surely}.$$

We give the corresponding explicit Matern and squared-exponential rates and
a uniform high-probability guarantee. The proof works directly under the GP
prior and does not assume that a GP sample lies in its covariance RKHS.

Finally, we revisit the metrics in the closest analyses. Their noisy error
$B_T-\min f$ tends to $-\infty$ almost surely. Therefore an upper bound that
tends to zero is true for an uninformative reason. Our proper recommendation
result supplies the missing optimization guarantee, while the finite-domain
theorem shows why BOI-EI is unsuitable when cumulative performance matters.

## Keywords

Bayesian optimization, expected improvement, Gaussian processes, simple regret, cumulative regret, noisy observations, maximum variance design

## Files

- `main_2026-08-11.pdf`, the paper as first published, with its OpenTimestamps proof `main_2026-08-11.pdf.ots`.
- source: `aistats2027.sty`, `main_2026-08-11.tex`, `references.bib`.
- also: `finite_arm.pdf`.
