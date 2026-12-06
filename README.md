# Papers

Mathematics and machine-learning papers by Octave Dumont, each with its LaTeX source and the compiled PDF.

> **Disclaimer.** Most of this is older work: the mathematics was written in classes préparatoires at Saint-Louis de Gonzague (2023 and 2024), the machine learning during my first years at ENSAE Paris. The documents have been revised, but they may still contain errors. If you find one, please open an issue.

## Machine learning

- **[Does a Power Drive Make a Small Model Take Power?](ml/power-drive/power-drive.pdf)** (October 2026, 12 pages). On Qwen3.6 35B-A3B run locally in MLX, two written sentences of craving raised power choices from 2% to 72%, and the model lied to the user for power in 94% of readings. Steering along the power direction it encodes at a cross-validated AUC of 0.987 moved those choices no more than random directions of the same norm.
- **[Gradient Boosting and XGBoost: A Rigorous Theoretical Treatment](ml/gradient-boosting-xgboost/gradient-boosting-and-xgboost.pdf)** (June 2025, 14 pages). Gradient boosting derived from empirical risk minimisation, then XGBoost's second-order step, optimal leaf weights, split gain, regularisation, missing values and SHAP values, with proofs.
- **[How Central Bankers' Speeches Influence Financial Markets: Machine-Learning Forecasts](ml/bankers-and-markets/bankers-and-markets-natixis.pdf)** (with Magloire Guillet, February 2025, 9 pages). Our report for the ENS Challenge Data « Bankers and markets » set by Natixis: forecasting market moves from embeddings of central bankers' speeches with XGBoost.

## Mathematics, classes préparatoires (in French)

- **[Transcendance du nombre e : la démonstration d'Hermite](maths/e-transcendence-hermite/e-transcendence-hermite.pdf)** (February 2023, 4 pages). Hermite's 1873 proof that e is transcendental, written out in full.
- **[Le problème de Bâle par une intégrale double](maths/basel-problem/basel-problem-double-integral.pdf)** (May 2023, 4 pages). The sum of the inverse squares, π²/6, computed through a double integral.
- **[Calcul de l'intégrale de Gauss sans analyse complexe](maths/gauss-integral/gauss-integral-wallis.pdf)** (May 2023, 4 pages). The Gauss integral, √π, through Wallis integrals.
- **[Démonstrations](maths/demonstrations/proofs-primes-cantor-josephus.pdf)** (June 2023, 8 pages). The infinity of the primes, a closed form for 1, 2, 2, 3, 3, 3, …, Cantor's diagonal argument, periodic decimal expansions of rationals, and the Josephus problem in closed form.
- **[Étude de composées n-ièmes de la fonction ln](maths/iterated-logarithm-series/iterated-logarithm-series.pdf)** (February 2023, 4 pages). Series built on iterated logarithms: divergence at every depth, and convergence once the last factor is raised to a power above 1.
- **[Closed forms of the series Σ sin(nx)/n and Σ cos(nx)/n through an integral representation](maths/trigonometric-series/trigonometric-series-closed-forms.pdf)** (September 2024, 4 pages, in English). Both sums in closed form, then their cubes and squares.

## Talks

- **[Large Language Models: Behind the Black Box](talks/llm-behind-the-black-box/llm-behind-the-black-box.pdf)** (HEC Paris, February 2026, 23 slides). An introductory workshop on text generative AI: tokens, embeddings, attention, training and reinforcement learning from human feedback.

## Building a document

Each folder compiles on its own: `tectonic main.tex` (or `pdflatex`, run twice), with the `.tex` file the folder holds.
