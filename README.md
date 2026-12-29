# When Does Noisy Expected Improvement Forget the Objective?

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/noisy-expected-improvement-forgets-objective.html) | [DOI](https://doi.org/10.5281/zenodo.25741248)

When does expected improvement in noisy Bayesian optimization stop exploiting the objective?

With the best raw observation as incumbent, Gaussian noise drives the observed minimum down even as posterior means remain bounded. For a Matérn Gaussian process on a regular compact domain, using latent variance sends the empirical query distribution toward normalized volume and leaves positive average regret. Predictive variance instead gives vanishing average regret. A variance floor based on information accumulated at the sampled points gives almost sure cumulative regret O(√(T(1 + γ_T) log(2T))), where T is the horizon and γ_T is maximum information gain. On finite domains the analysis also identifies the leading cost of sampling each suboptimal arm with a fixed positive floor.

Keywords: Bayesian optimization, noisy expected improvement, Gaussian process bandits, Matérn kernels, information gain, cumulative regret

[Supplementary material](supplement.zip)
