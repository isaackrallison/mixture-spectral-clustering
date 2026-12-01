# Mixtures & Spectral Clustering Lab

An interactive study guide for §21.4–21.5 of Kevin P. Murphy, *Probabilistic Machine Learning: An Introduction*
(clustering with Gaussian and Bernoulli mixture models, then spectral clustering with normalized cuts and graph Laplacians).

**Live:** https://isaackrallison.github.io/mixture-spectral-clustering/

Every section has an **Explain it** box at four levels (Kid, High school, Undergrad, Grad / MLE), switchable globally from the top bar.

- **21.4–21.4.1 Mixtures of Gaussians:** drag three Gaussian components and watch every point's responsibilities (Eq. 21.23) update, colored soft (blended) or hard (Eq. 21.24). Click a point to see prior × likelihood ÷ evidence worked out. Step EM or fit to convergence.
- **21.4.1.1 K-means is EM:** full EM next to EM with three checkboxes (hard assignments, Σ = I, π = 1/K). Check all three and the right panel is K-means. Datasets with stretched, unequal-size and unequal-spread clusters. Plus Fig. 21.14: K = 3–6 fit with full, tied, diagonal and spherical covariances, with density shading, log likelihood, parameter count and BIC.
- **21.4.1.2 Label switching:** 4 Gibbs chains fit K = 2 to a 1-D stand-in for Fig. 21.15. Traces, pooled bimodal marginals (Fig. 21.16a), and the mirror-symmetric log likelihood surface over (μ₀, μ₁) with every draw on top. Toggle the ordering constraint (Eqs. 21.25–21.26) or a random relabel move.
- **21.4.1.3 Bayesian model selection:** K = 1–6 sampled with the ordering transform in the background. Posterior-mean densities, posterior draws and components vs an adjustable KDE (Fig. 21.17), and a WAIC comparison plot with SEs and SEs of differences (Fig. 21.18). K = 6 wins with K = 5 second, as in the book.
- **21.4.2 Mixtures of Bernoullis:** EM on 300 noisy 10×10 binary digits. Prototypes μ_k emerge from noise; Beta prior slider; responsibilities per image.
- **21.5–21.5.1 Normalized cuts:** a 14-node kNN graph. Click nodes to build S, drag them to change weights, and compare your split with all 8,191 splits on a cut-vs-Ncut scatter. Minimum cut snips off a lone node; minimum Ncut splits the two groups.
- **21.5.2 Laplacian eigenvectors:** three groups with a bridge slider ε. L, L_sym and L_rw as heat maps, the 6 smallest eigenvalues, the bottom 3 eigenvectors (piecewise constant at ε = 0), and the rows u_i / t_i that K-means clusters.
- **21.5.3 Example:** Fig. 21.19 on rings, moons, blobs and spirals: K-means vs the spectral embedding vs spectral clustering, an ARI-vs-σ sweep and the eigenvalue gap.
- **21.5.4 Connections:** kernel PCA (top eigenvectors of W) vs spectral on the same data, and a random walker on the §21.5.1 graph whose crossing frequencies converge to W(S,S̄)/vol(S) and W(S,S̄)/vol(S̄) (Eq. 21.32), with visit frequencies vs π_i = d_i/vol(V).
- A 53-question quiz tagged by level and a cheat sheet.

Single self-contained `index.html`, no build step. Loads Google Fonts and MathJax from cdnjs. All data are synthetic and generated in the page from fixed seeds. Every EM run, Gibbs chain, WAIC, eigendecomposition (Householder + implicit QL), cut search and random walk is computed live in the browser.
