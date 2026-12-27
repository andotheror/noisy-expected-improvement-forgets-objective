# When Does Noisy Expected Improvement Forget the Objective?

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/noisy-expected-improvement-forgets-objective.html) | [DOI](https://doi.org/10.5281/zenodo.25678292)

Does expected improvement in noisy Bayesian optimization eventually stop exploiting the objective?

When the incumbent is the best raw observation, Gaussian noise drives the observed minimum downward while posterior means remain bounded. Under a Matérn Gaussian process prior on a compact domain with positive volume and negligible boundary, expected improvement using latent variance spreads its queries uniformly in the limit. Average regret stays strictly positive even though the final recommendations are consistent. Adding a fixed positive variance floor, including observation variance, makes average regret vanish instead. The paper locates the transition for shrinking floors, characterizes the limiting allocation at the critical scale and gives the leading constant in maximum information gain.

Keywords: Bayesian optimization, expected improvement, Gaussian process bandits, Matérn kernels, maximum information gain, cumulative regret

[Supplementary material](supplement.zip)

[First release](main_2026-08-11.pdf) | [Timestamp proof](main_2026-08-11.pdf.ots)

The dated source files and figure in this repository belong to the first release.
