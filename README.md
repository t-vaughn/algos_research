# Algorithms

A collection of simple, fast algorithms and their proofs.

Some papers present new results. Others simplify existing algorithms or improve their exposition. The goal is to give the best treatment we can of each problem.

[Graph algorithms](#graph-algorithms) · [Algebraic algorithms](#algebraic-algorithms) · [Additive](#additive) · [Discrepancy](#discrepancy) · [Optimization](#optimization) · [Data structures](#data-structures)

## Graph algorithms

[Shortest paths](#shortest-paths) · [Flows](#flows) · [Cuts](#cuts) · [Decompositions](#decompositions) · [Spectral graph theory](#spectral-graph-theory)

### Shortest paths

| Problem | Approach | Files |
| --- | --- | --- |
| [Single-source shortest paths with negative weights](graph_algorithms/shortest_paths/negative_weight_sssp/negative_weight_sssp.pdf) | A deterministic algorithm merges potentials on overlapping subgraphs to find distances or a negative cycle. | [LaTeX](graph_algorithms/shortest_paths/negative_weight_sssp/negative_weight_sssp.tex) · [BibTeX](graph_algorithms/shortest_paths/negative_weight_sssp/references.bib) |
| [All-pairs shortest paths](graph_algorithms/shortest_paths/all_pairs_shortest_paths/all_pairs_shortest_paths.pdf) | Random sampling and [selected-entry matrix multiplication](algebraic_algorithms/selected_entry_matrix_multiplication/selected_entry_matrix_multiplication.pdf) give a truly subcubic expected running time for real weights and no negative cycles. | [LaTeX](graph_algorithms/shortest_paths/all_pairs_shortest_paths/all_pairs_shortest_paths.tex) · [BibTeX](graph_algorithms/shortest_paths/all_pairs_shortest_paths/references.bib) |

### Flows

| Problem | Approach | Files |
| --- | --- | --- |
| [Congestion approximators and approximate maximum flow](graph_algorithms/flows/congestion_approximators/congestion_approximators.pdf) | A tree of $O(n)$ cuts estimates the congestion needed to route a demand and supports approximate maximum flow in undirected graphs. | [LaTeX](graph_algorithms/flows/congestion_approximators/congestion_approximators.tex) · [BibTeX](graph_algorithms/flows/congestion_approximators/references.bib) |

### Cuts

| Problem | Approach | Files |
| --- | --- | --- |
| [Undirected minimum cut · deterministic](graph_algorithms/cuts/minimum_cut/deterministic_mincut/deterministic_mincut.pdf) | A single vertex order lets us recover a minimum cut in near-linear time. | [LaTeX](graph_algorithms/cuts/minimum_cut/deterministic_mincut/deterministic_mincut.tex) · [BibTeX](graph_algorithms/cuts/minimum_cut/deterministic_mincut/references.bib) |
| [Undirected minimum cut · randomized](graph_algorithms/cuts/minimum_cut/randomized_mincut/randomized_mincut.pdf) | Searching intervals in Euler tour orders finds a minimum cut in $O(m\log n)$ time with high probability. | [LaTeX](graph_algorithms/cuts/minimum_cut/randomized_mincut/randomized_mincut.tex) · [BibTeX](graph_algorithms/cuts/minimum_cut/randomized_mincut/references.bib) |
| [Directed minimum cut](graph_algorithms/cuts/minimum_cut/directed_mincut/directed_mincut.pdf) | A randomized reduction to maximum flow gives almost-linear time for polynomially bounded positive integer weights. | [LaTeX](graph_algorithms/cuts/minimum_cut/directed_mincut/directed_mincut.tex) · [BibTeX](graph_algorithms/cuts/minimum_cut/directed_mincut/references.bib) |
| [Fair cuts](graph_algorithms/cuts/fair_cuts/fair_cuts.pdf) | A congestion approximator helps find a cut and a flow that nearly saturates every crossing edge. The algorithm repairs the accumulated flow error once at the end. | [LaTeX](graph_algorithms/cuts/fair_cuts/fair_cuts.tex) · [BibTeX](graph_algorithms/cuts/fair_cuts/references.bib) |
| [Isolating cuts, Steiner cuts, and Gomory–Hu trees](graph_algorithms/cuts/gomory_hu_trees/gomory_hu_trees.pdf) | Multicommodity flow yields approximate isolating and Steiner cuts. Fair isolating cuts give approximate Gomory–Hu trees. | [LaTeX](graph_algorithms/cuts/gomory_hu_trees/gomory_hu_trees.tex) · [BibTeX](graph_algorithms/cuts/gomory_hu_trees/references.bib) |

### Decompositions

| Problem | Approach | Files |
| --- | --- | --- |
| [Expander decompositions](graph_algorithms/decompositions/expander_decompositions/expander_decompositions.pdf) | A cut–matching game that tolerates unmatched vertices decomposes directed and undirected graphs in $O(n+m\log n/\phi)$ time for expansion $\Omega(\phi)$. | [LaTeX](graph_algorithms/decompositions/expander_decompositions/expander_decompositions.tex) · [BibTeX](graph_algorithms/decompositions/expander_decompositions/references.bib) |
| [Directed low-diameter decomposition](graph_algorithms/decompositions/directed_low_diameter_decomposition/directed_low_diameter_decomposition.pdf) | Recursive ball growing achieves $O(\log n\log\log n)$ loss in $O((m+n\log\log n)\log n)$ expected time for polynomially bounded integer lengths. | [LaTeX](graph_algorithms/decompositions/directed_low_diameter_decomposition/directed_low_diameter_decomposition.tex) · [BibTeX](graph_algorithms/decompositions/directed_low_diameter_decomposition/references.bib) |
| [Arboricity](graph_algorithms/decompositions/arboricity/arboricity.pdf) | A maximum flow and a [directed minimum cut](graph_algorithms/cuts/minimum_cut/directed_mincut/directed_mincut.pdf) test whether a graph can be covered by $k$ forests. | [LaTeX](graph_algorithms/decompositions/arboricity/arboricity.tex) · [BibTeX](graph_algorithms/decompositions/arboricity/references.bib) |

### Spectral graph theory

| Problem | Approach | Files |
| --- | --- | --- |
| [Explicit expanders](graph_algorithms/spectral_graph_theory/explicit_expander/explicit_expander.pdf) | Shifts and XORs on five binary words yield a linear-time construction for every $n\ge2$, with maximum degree at most ten and conductance at least $1/13$. | [LaTeX](graph_algorithms/spectral_graph_theory/explicit_expander/explicit_expander.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/explicit_expander/references.bib) |
| [Laplacian systems](graph_algorithms/spectral_graph_theory/laplacian_solver/laplacian_solver.pdf) | A reweighted spanning forest gives a randomized solver with expected running time $O(n+m\log(1/\epsilon))$ for polynomially bounded positive integer weights. | [LaTeX](graph_algorithms/spectral_graph_theory/laplacian_solver/laplacian_solver.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/laplacian_solver/references.bib) |

#### Sparsification

| Problem | Approach | Files |
| --- | --- | --- |
| [Almost-linear-time spectral sparsification](graph_algorithms/spectral_graph_theory/sparsification/deterministic_spectral_sparsification/deterministic_spectral_sparsification.pdf) | Deterministic partial signings give $O(n\log^* n)$ edges at fixed accuracy. | [LaTeX](graph_algorithms/spectral_graph_theory/sparsification/deterministic_spectral_sparsification/deterministic_spectral_sparsification.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/sparsification/deterministic_spectral_sparsification/references.bib) |
| [Linear-size spectral sparsification](graph_algorithms/spectral_graph_theory/sparsification/linear_size_sparsification/linear_size_sparsification.pdf) | A greedy partial coloring gives a deterministic polynomial-time construction. A subspace walk extends it to linear constraints. | [LaTeX](graph_algorithms/spectral_graph_theory/sparsification/linear_size_sparsification/linear_size_sparsification.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/sparsification/linear_size_sparsification/references.bib) |
| [Unit-circle sparsification](graph_algorithms/spectral_graph_theory/sparsification/unit_circle_sparsification/unit_circle_sparsification.pdf) | A discrepancy walk preserves degrees and approximates both the Laplacian and the signless Laplacian. | [LaTeX](graph_algorithms/spectral_graph_theory/sparsification/unit_circle_sparsification/unit_circle_sparsification.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/sparsification/unit_circle_sparsification/references.bib) |

## Algebraic algorithms

| Problem | Approach | Files |
| --- | --- | --- |
| [Matrix multiplication](algebraic_algorithms/matrix_multiplication/matrix_multiplication.pdf) | A simpler proof of the $9/4$ exponent bound uses polynomial interpolation to multiply square matrices over the rationals or complex numbers. | [LaTeX](algebraic_algorithms/matrix_multiplication/matrix_multiplication.tex) · [BibTeX](algebraic_algorithms/matrix_multiplication/references.bib) |
| [Selected-entry matrix multiplication](algebraic_algorithms/selected_entry_matrix_multiplication/selected_entry_matrix_multiplication.pdf) | A grid of shared block products and checksums computes only the requested entries. The [APSP reduction](graph_algorithms/shortest_paths/all_pairs_shortest_paths/all_pairs_shortest_paths.pdf) uses the square-output case. | [LaTeX](algebraic_algorithms/selected_entry_matrix_multiplication/selected_entry_matrix_multiplication.tex) · [BibTeX](algebraic_algorithms/selected_entry_matrix_multiplication/references.bib) |

## Additive

| Problem | Approach | Files |
| --- | --- | --- |
| [Integer 3SUM](additive/integer_3sum/integer_3sum.pdf) | Hashing and subset convolution answer all target queries in $O(n^{1.965})$ expected time for polynomially bounded integers, with one-sided error. | [LaTeX](additive/integer_3sum/integer_3sum.tex) · [BibTeX](additive/integer_3sum/references.bib) |
| [Subset sum](additive/subset_sum/subset_sum.pdf) | For $n$ positive integers at most $\Delta$, short integer relations let us find all attainable sums in an interval of width $\Delta$ in deterministic $O(n)+\Delta^{1+o(1)}$ time. | [LaTeX](additive/subset_sum/subset_sum.tex) · [BibTeX](additive/subset_sum/references.bib) |

## Discrepancy

| Problem | Approach | Files |
| --- | --- | --- |
| [Komlós problem](discrepancy/komlos/komlos.pdf) | A near-linear-time random walk rounds a fractional coloring to signs with discrepancy at most 64. | [LaTeX](discrepancy/komlos/komlos.tex) · [BibTeX](discrepancy/komlos/references.bib) |
| [Spencer’s theorem](discrepancy/spencer/spencer.pdf) | Coordinate sign descent achieves Spencer’s discrepancy bound in near-linear time. | [LaTeX](discrepancy/spencer/spencer.tex) · [BibTeX](discrepancy/spencer/references.bib) |

## Optimization

| Problem | Approach | Files |
| --- | --- | --- |
| [Box–simplex games](optimization/box_simplex/box_simplex.pdf) | A simpler deterministic solver matches the running time of Jambulapati and Tian. | [LaTeX](optimization/box_simplex/box_simplex.tex) · [BibTeX](optimization/box_simplex/references.bib) |
| [Positive SDP packing](optimization/positive_sdp_packing/positive_sdp_packing.pdf) | A fixed-step algorithm uses Gaussian probes to find primal and dual solutions within a factor $1+\varepsilon$ of each other in $\widetilde O(S/\varepsilon^{7/2})$ work for $S$ input nonzeros. | [LaTeX](optimization/positive_sdp_packing/positive_sdp_packing.tex) · [BibTeX](optimization/positive_sdp_packing/references.bib) |

## Data structures

| Problem | Approach | Files |
| --- | --- | --- |
| [Integer priority queues](data_structures/integer_priority_queues/integer_priority_queues.pdf) | A simpler version of Thorup’s linear-space queue supports find-min, insert, and decrease-key in constant time and deletion in $O(\log\log n)$ time, all in the worst case. | [LaTeX](data_structures/integer_priority_queues/integer_priority_queues.tex) · [BibTeX](data_structures/integer_priority_queues/references.bib) |

## Contributing

If you can improve a running time, simplify an algorithm or proof, or make the exposition clearer, open a pull request. See [Citing another note](CONTRIBUTING.md#citing-another-note) for the citation format.
