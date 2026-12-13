# AI-assisted algorithms research

AI does most or all of the work here, including checking the arguments for correctness. I haven’t polished the results or carefully checked their correctness myself.

## Drafts

- **Simpler and Faster Deterministic Minimum Cut** gives a deterministic algorithm for exact global minimum cut in undirected graphs with nonnegative capacities. It uses $O((m+n)\log^7 n)$ operations in the exact-arithmetic model, improved to $O((m+n)\log^6 n)$ in the appendix. [PDF](deterministic_near_linear_mincut/deterministic_near_linear_mincut.pdf) · [LaTeX](deterministic_near_linear_mincut/deterministic_near_linear_mincut.tex)
- **A Linear-Time Laplacian Solver by Random Ball Growing** gives a randomized solver for weighted undirected graph Laplacian systems with polynomial weight ratio. It achieves relative squared energy error $\epsilon$ in expected $O(n+m\log(1/\epsilon))$ time in the exact-arithmetic model. [PDF](linear_time_laplacian_solver/laplacian_linear.pdf) · [LaTeX](linear_time_laplacian_solver/laplacian_linear.tex)
- **Deterministic Spectral Sparsification in Almost-Linear Time** gives a deterministic algorithm for spectral sparsification at fixed accuracy. For undirected graphs with polylogarithmic-bit dyadic weights after a common scaling, it runs in $(m+n)^{1+o(1)}$ time and can return a sparsifier with $O(n\log^* n)$ edges. [PDF](deterministic_spectral_sparsification/deterministic_spectral_sparsification.pdf) · [LaTeX](deterministic_spectral_sparsification/deterministic_spectral_sparsification.tex)

## Building the drafts

Each draft has its own directory with the LaTeX source and a PDF. For example, to rebuild the min-cut draft, run this from the repo root with `latexmk` and a LaTeX distribution installed.

```sh
latexmk -pdf -cd deterministic_near_linear_mincut/deterministic_near_linear_mincut.tex
```
