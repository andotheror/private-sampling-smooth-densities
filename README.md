# The Privacy Cost of One Sample from a Smooth Density

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/the-privacy-cost-of-one-sample-from-a-smooth-density.html) | [DOI](https://doi.org/10.5281/zenodo.25673915)

How many private records are needed to release one new record from an unknown smooth density under differential privacy?

The law of the released record must be within total variation α of the unknown density, which has β derivatives on the d-dimensional torus. For densities bounded below by a constant and small ε, the answer is of order α^(-d/β)/ε records. Learning the density with the same privacy and accuracy needs α^(-1-d/β)/ε + α^(-2-d/β) records, so one private sample is cheaper by a factor of at least 1/α. If the smallest density value is b ≥ α, the cost is of order α^(-d/β)/(bε).

Keywords: differential privacy, private sampling, synthetic data, nonparametric density estimation, smooth densities, sample complexity
