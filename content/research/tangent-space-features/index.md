---
title: Explicit Bounds for Tangent-Space Covariance Features of Multivariate Time Series
weight: 4
year: 2026
venue: Under review
authors: "**Daniil Dorin**"
cover: riemann_scheme.png
coverContain: true
summary: Three proved properties of tangent-space covariance features, invariance to channel mixing, explicit two-sided distance bounds, and a distribution-free bound on the estimation error, checked on synthetic data and EEG recordings.
tags: [Riemannian geometry, covariance matrices, time series, EEG]
links:
  - name: Code
    url: https://github.com/DorinDaniil/Tangent-Space-Features
    icon: code
bibtex: |
  @article{dorin2026tangent,
    title  = {Explicit bounds for tangent-space covariance features of multivariate time series},
    author = {Dorin, Daniil},
    year   = {2026}
  }
---

A multivariate time series is described by the covariance matrix of its channels. The covariance is projected onto the tangent space of the manifold of symmetric positive definite matrices at the Riemannian mean of the sample. The coordinates of the projection serve as features for a linear classifier. Three properties of this construction are proved. The features are invariant to the units of measurement and to any nonsingular mixing of the channels. The invariance holds up to an orthogonal rotation, which does not change the output of a regularized logistic regression. Euclidean distances between the features never exceed the geodesic distances between the covariances. They differ from the geodesic distances by at most an explicit factor that depends only on the largest spectral spread of the tangent vectors. This constant is sharp, but it is not attained on any pair of distinct objects. The geodesic error of a covariance estimated from a finite number of samples has a distribution that does not depend on the true covariance. With high probability it is bounded by a quantity proportional to the number of channels and inversely proportional to the square root of the number of samples. Experiments on synthetic data and on public electroencephalographic recordings confirm that the bounds are conservative.

![Projection of covariance matrices from the manifold of symmetric positive definite matrices onto the tangent space at the Riemannian mean.](riemann_scheme.png)
