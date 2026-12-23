# Algorithms

Algorithms, simpler proofs and worked expositions. Each paper includes a PDF, its LaTeX source and a bibliography.

[Results](#results) · [Simplifications](#simplifications) · [Expositions](#expositions) · [Writing protocol](WRITING_PROTOCOL.md)

Start with **Results** for algorithmic guarantees, **Simplifications** for shorter routes to known bounds, or **Expositions** to learn a technique. Each paper describes how AI contributed to the work.

## Results

### Laplacian solvers

| Problem | Approach | Files |
| --- | --- | --- |
| [Laplacian systems](graph_algorithms/spectral_graph_theory/laplacian_solver/laplacian_solver.pdf) | For polynomially bounded positive integer weights, a solver linear in the load for fixed randomness attains the requested squared energy error in expectation. A second solver certifies the error for each load. Both take expected $O(n+m\log(1/\epsilon))$ time in exact arithmetic. | [LaTeX](graph_algorithms/spectral_graph_theory/laplacian_solver/laplacian_solver.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/laplacian_solver/references.bib) |
| [Eulerian Laplacian systems](graph_algorithms/spectral_graph_theory/eulerian_laplacian_solver/eulerian_laplacian_solver.pdf) | Near-linear preprocessing gives a linear map using $O(n)$ space and $O(n)$ time per solve at fixed accuracy for polynomial arc count and weight ratio. | [LaTeX](graph_algorithms/spectral_graph_theory/eulerian_laplacian_solver/eulerian_laplacian_solver.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/eulerian_laplacian_solver/references.bib) |

### Sparsification

| Problem | Approach | Files |
| --- | --- | --- |
| [Spectral sparsification with polyloglog overhead](graph_algorithms/spectral_graph_theory/sparsification/polyloglog_sparsification/polyloglog_sparsification.pdf) | A random walk gives $O(n/\epsilon^2)$ edges in expected $O(n+m\log\log n\,(\log\log n+\epsilon^{-2}))$ time for polynomially bounded positive integer weights. | [LaTeX](graph_algorithms/spectral_graph_theory/sparsification/polyloglog_sparsification/polyloglog_sparsification.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/sparsification/polyloglog_sparsification/references.bib) |
| [Deterministic spectral sparsification in almost-linear time](graph_algorithms/spectral_graph_theory/sparsification/deterministic_spectral_sparsification/deterministic_spectral_sparsification.pdf) | Partial signings give $O(n\log^* n)$ edges at fixed accuracy. | [LaTeX](graph_algorithms/spectral_graph_theory/sparsification/deterministic_spectral_sparsification/deterministic_spectral_sparsification.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/sparsification/deterministic_spectral_sparsification/references.bib) |
| [Optimal condition numbers for ultrasparsifiers](graph_algorithms/spectral_graph_theory/sparsification/ultrasparsification/ultrasparsification.pdf) | With $k$ edges beyond a spanning forest, the worst-case condition number is $\Theta((n/k)\log(2n/k))$ for $\log n\le k\le n$. The construction is deterministic and polynomial-time. | [LaTeX](graph_algorithms/spectral_graph_theory/sparsification/ultrasparsification/ultrasparsification.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/sparsification/ultrasparsification/references.bib) |
| [Eulerian and singular-value sparsification](graph_algorithms/spectral_graph_theory/sparsification/eulerian_sparsification/eulerian_sparsification.pdf) | Sign descent preserves net flow at every vertex and keeps $O(n/\epsilon^2)$ arcs in randomized $\widetilde O((m+n)/\epsilon^4)$ time for polynomial weight ratio and arc count. A bipartite graph gives the singular-value guarantee. | [LaTeX](graph_algorithms/spectral_graph_theory/sparsification/eulerian_sparsification/eulerian_sparsification.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/sparsification/eulerian_sparsification/references.bib) |
| [Universal directed sparsification](graph_algorithms/spectral_graph_theory/sparsification/universal_directed_sparsification/universal_directed_sparsification.pdf) | One support of $O((n+k)/\epsilon^2)$ edges works for every later split into arc directions. Each split admits a representation preserving net flows and $k$ prescribed linear measurements exactly, with $O(\epsilon)$ spectral error. | [LaTeX](graph_algorithms/spectral_graph_theory/sparsification/universal_directed_sparsification/universal_directed_sparsification.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/sparsification/universal_directed_sparsification/references.bib) |
| [Terminal flow sparsification and oblivious routing](graph_algorithms/flows/terminal_flow_sparsification/terminal_flow_sparsification.pdf) | For $k$ terminals in an undirected graph, near-linear time gives an $O(\log^2 k)$-quality flow sparsifier stored in $\widetilde O(k)$ space and a $(2\ln k+o(1))$-competitive oblivious router. For any fixed $\epsilon>0$, listing a terminal graph of quality $O_\epsilon(\log^2 k)$ takes $\widetilde O(m+k^{1+\epsilon})$ time. | [LaTeX](graph_algorithms/flows/terminal_flow_sparsification/terminal_flow_sparsification.tex) · [BibTeX](graph_algorithms/flows/terminal_flow_sparsification/references.bib) |

### Changing graphs

| Problem | Approach | Files |
| --- | --- | --- |
| [Online spectral sparsification](graph_algorithms/spectral_graph_theory/sparsification/online_sparsification/online_sparsification.pdf) | A deterministic algorithm assigns each arriving edge an irrevocable weight. For $m$ unweighted insertions it keeps $O((n/\epsilon^2)\log(1+m\epsilon^2/n))$ edges. | [LaTeX](graph_algorithms/spectral_graph_theory/sparsification/online_sparsification/online_sparsification.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/sparsification/online_sparsification/references.bib) |
| [Incremental spectral sparsification](graph_algorithms/spectral_graph_theory/sparsification/incremental_sparsification/incremental_sparsification.pdf) | Maintain $O(n/\epsilon^2)$ edges with two old weight changes per insertion, or one for unweighted graphs. Both bounds are tight at fixed accuracy. | [LaTeX](graph_algorithms/spectral_graph_theory/sparsification/incremental_sparsification/incremental_sparsification.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/sparsification/incremental_sparsification/references.bib) |
| [Fault-tolerant spectral sparsification](graph_algorithms/spectral_graph_theory/sparsification/fault_tolerant_sparsification/fault_tolerant_sparsification.pdf) | For simple graphs with polynomially bounded positive integer weights, $\widetilde O(m+n)$ time gives one reweighting that survives all sets of at most $f$ edge failures with high probability. The optimal worst-case size is $\Theta(\min\{n^2,n/\epsilon^2+nf/\epsilon\})$. | [LaTeX](graph_algorithms/spectral_graph_theory/sparsification/fault_tolerant_sparsification/fault_tolerant_sparsification.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/sparsification/fault_tolerant_sparsification/references.bib) |

### Cuts and expansion

| Problem | Approach | Files |
| --- | --- | --- |
| [Undirected minimum cut · deterministic](graph_algorithms/cuts/minimum_cut/deterministic_mincut/deterministic_mincut.pdf) | A single vertex order lets us recover a minimum cut in near-linear time. | [LaTeX](graph_algorithms/cuts/minimum_cut/deterministic_mincut/deterministic_mincut.tex) · [BibTeX](graph_algorithms/cuts/minimum_cut/deterministic_mincut/references.bib) |
| [Isolating cuts, Steiner cuts, and Gomory–Hu trees](graph_algorithms/cuts/gomory_hu_trees/gomory_hu_trees.pdf) | Multicommodity flow yields approximate isolating and Steiner cuts. Fair isolating cuts give approximate Gomory–Hu trees. | [LaTeX](graph_algorithms/cuts/gomory_hu_trees/gomory_hu_trees.tex) · [BibTeX](graph_algorithms/cuts/gomory_hu_trees/references.bib) |
| [Directed Cheeger inequalities](graph_algorithms/spectral_graph_theory/directed_cheeger/directed_cheeger.pdf) | Every directed graph of conductance $\phi$ contains an Eulerian subgraph with spectral gap $\Omega(\phi^2)$ measured against the original degrees. The vertex version loses only a logarithm in the maximum degree. | [LaTeX](graph_algorithms/spectral_graph_theory/directed_cheeger/directed_cheeger.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/directed_cheeger/references.bib) |
| [Explicit expanders](graph_algorithms/spectral_graph_theory/explicit_expander/explicit_expander.pdf) | Shifts and XORs on five binary words yield a linear-time construction for every $n\ge2$, with maximum degree at most ten and conductance at least $1/13$. | [LaTeX](graph_algorithms/spectral_graph_theory/explicit_expander/explicit_expander.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/explicit_expander/references.bib) |

### Discrepancy

| Problem | Approach | Files |
| --- | --- | --- |
| [Komlós problem](discrepancy/komlos/komlos.pdf) | A near-linear-time random walk rounds a fractional coloring to signs with discrepancy at most 64. | [LaTeX](discrepancy/komlos/komlos.tex) · [BibTeX](discrepancy/komlos/references.bib) |
| [Spencer’s theorem](discrepancy/spencer/spencer.pdf) | Coordinate sign descent achieves Spencer’s discrepancy bound in near-linear time. | [LaTeX](discrepancy/spencer/spencer.tex) · [BibTeX](discrepancy/spencer/references.bib) |
| [Matrix Spencer problem](discrepancy/deterministic_matrix_spencer/deterministic_matrix_spencer.pdf) | A deterministic polynomial-time walk signs $m$ symmetric contractions of order $n$ with discrepancy $O(\sqrt{m\log(2+n/m)})$. | [LaTeX](discrepancy/deterministic_matrix_spencer/deterministic_matrix_spencer.tex) · [BibTeX](discrepancy/deterministic_matrix_spencer/references.bib) |

### Additive algorithms

| Problem | Approach | Files |
| --- | --- | --- |
| [Subset sum](additive/subset_sum/subset_sum.pdf) | For $n$ positive integers at most $\Delta$, short integer relations let us find all attainable sums in an interval of width $\Delta$ in deterministic $O(n)+\Delta^{1+o(1)}$ time. | [LaTeX](additive/subset_sum/subset_sum.tex) · [BibTeX](additive/subset_sum/references.bib) |
| [Output-sensitive subset sum](additive/output_sensitive_subset_sum/output_sensitive_subset_sum.pdf) | For $n$ nonnegative integers, compute all $s$ distinct subset sums up to a target in deterministic $\widetilde O(n+s^{5/4})$ time. | [LaTeX](additive/output_sensitive_subset_sum/output_sensitive_subset_sum.tex) · [BibTeX](additive/output_sensitive_subset_sum/references.bib) |

## Simplifications

### Graph algorithms

| Problem | Approach | Files |
| --- | --- | --- |
| [Single-source shortest paths with negative weights](graph_algorithms/shortest_paths/negative_weight_sssp/negative_weight_sssp.pdf) | For integral weights at least $-W$, a staged merge of potentials gives Duong's deterministic $O((m+n\log\log n)\log^2 n\log(nW))$ bound for finding distances or a negative cycle. | [LaTeX](graph_algorithms/shortest_paths/negative_weight_sssp/negative_weight_sssp.tex) · [BibTeX](graph_algorithms/shortest_paths/negative_weight_sssp/references.bib) |
| [Undirected minimum cut · randomized](graph_algorithms/cuts/minimum_cut/randomized_mincut/randomized_mincut.pdf) | Searching intervals in Euler tour orders finds a minimum cut in $O(m\log n)$ time with high probability. | [LaTeX](graph_algorithms/cuts/minimum_cut/randomized_mincut/randomized_mincut.tex) · [BibTeX](graph_algorithms/cuts/minimum_cut/randomized_mincut/references.bib) |
| [Arboricity](graph_algorithms/decompositions/arboricity/arboricity.pdf) | A maximum flow and a [directed minimum cut](graph_algorithms/cuts/minimum_cut/directed_mincut/directed_mincut.pdf) test whether a graph can be covered by $k$ forests. | [LaTeX](graph_algorithms/decompositions/arboricity/arboricity.tex) · [BibTeX](graph_algorithms/decompositions/arboricity/references.bib) |
| [Directed low-diameter decomposition](graph_algorithms/decompositions/directed_low_diameter_decomposition/directed_low_diameter_decomposition.pdf) | Growing in-balls and out-balls together gives $O(\log n\log\log n)$ loss in $O((m+n\log\log n)\log n)$ time in expectation and with high probability for polynomially bounded integer lengths. | [LaTeX](graph_algorithms/decompositions/directed_low_diameter_decomposition/directed_low_diameter_decomposition.tex) · [BibTeX](graph_algorithms/decompositions/directed_low_diameter_decomposition/references.bib) |
| [Expander decompositions](graph_algorithms/decompositions/expander_decompositions/expander_decompositions.pdf) | A cut–matching game that tolerates unmatched vertices decomposes directed and undirected graphs in $O(n+m\log n/\phi)$ time for expansion $\Omega(\phi)$. | [LaTeX](graph_algorithms/decompositions/expander_decompositions/expander_decompositions.tex) · [BibTeX](graph_algorithms/decompositions/expander_decompositions/references.bib) |
| [Congestion approximators and approximate maximum flow](graph_algorithms/flows/congestion_approximators/congestion_approximators.pdf) | A tree of $O(n)$ cuts estimates the congestion needed to route a demand and supports approximate maximum flow in undirected graphs. | [LaTeX](graph_algorithms/flows/congestion_approximators/congestion_approximators.tex) · [BibTeX](graph_algorithms/flows/congestion_approximators/references.bib) |
| [Fair cuts](graph_algorithms/cuts/fair_cuts/fair_cuts.pdf) | A congestion approximator helps find a cut and a flow that nearly saturates every crossing edge. The algorithm repairs the accumulated flow error once at the end. | [LaTeX](graph_algorithms/cuts/fair_cuts/fair_cuts.tex) · [BibTeX](graph_algorithms/cuts/fair_cuts/references.bib) |

### Algebra and optimization

| Problem | Approach | Files |
| --- | --- | --- |
| [Matrix multiplication](algebraic_algorithms/matrix_multiplication/matrix_multiplication.pdf) | A simpler proof of the $9/4$ exponent bound uses polynomial interpolation to multiply square matrices over the rationals or complex numbers. | [LaTeX](algebraic_algorithms/matrix_multiplication/matrix_multiplication.tex) · [BibTeX](algebraic_algorithms/matrix_multiplication/references.bib) |
| [Box–simplex games](optimization/box_simplex/box_simplex.pdf) | A simpler deterministic solver matches the running time of Jambulapati and Tian. | [LaTeX](optimization/box_simplex/box_simplex.tex) · [BibTeX](optimization/box_simplex/references.bib) |
| [Positive SDP packing](optimization/positive_sdp_packing/positive_sdp_packing.pdf) | A fixed-step algorithm uses Gaussian probes to find primal and dual solutions within a factor $1+\varepsilon$ of each other in $\widetilde O(S/\varepsilon^{7/2})$ work for $S$ input nonzeros. | [LaTeX](optimization/positive_sdp_packing/positive_sdp_packing.tex) · [BibTeX](optimization/positive_sdp_packing/references.bib) |

### Data structures

| Problem | Approach | Files |
| --- | --- | --- |
| [Integer priority queues](data_structures/integer_priority_queues/integer_priority_queues.pdf) | A simpler version of Thorup’s linear-space queue supports find-min, insert, and decrease-key in constant time and deletion in $O(\log\log n)$ time, all in the worst case. | [LaTeX](data_structures/integer_priority_queues/integer_priority_queues.tex) · [BibTeX](data_structures/integer_priority_queues/references.bib) |

## Expositions

### Spectral sparsification

| Problem | Approach | Files |
| --- | --- | --- |
| [Spectral sparsification by sign descent](writing/sign_descent/sign_descent.pdf) | A worked example of the [writing protocol](WRITING_PROTOCOL.md). A partial coloring that would be expensive to find certifies progress for a cheap step. | [LaTeX](writing/sign_descent/sign_descent.tex) · [BibTeX](writing/sign_descent/references.bib) |
| [Linear-size spectral sparsification](graph_algorithms/spectral_graph_theory/sparsification/linear_size_sparsification/linear_size_sparsification.pdf) | A greedy partial coloring gives a deterministic polynomial-time construction. A subspace walk extends it to linear constraints. | [LaTeX](graph_algorithms/spectral_graph_theory/sparsification/linear_size_sparsification/linear_size_sparsification.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/sparsification/linear_size_sparsification/references.bib) |
| [Unit-circle sparsification](graph_algorithms/spectral_graph_theory/sparsification/unit_circle_sparsification/unit_circle_sparsification.pdf) | A discrepancy walk preserves degrees and approximates both the Laplacian and the signless Laplacian. | [LaTeX](graph_algorithms/spectral_graph_theory/sparsification/unit_circle_sparsification/unit_circle_sparsification.tex) · [BibTeX](graph_algorithms/spectral_graph_theory/sparsification/unit_circle_sparsification/references.bib) |

### Cuts, shortest paths and algebraic algorithms

| Problem | Approach | Files |
| --- | --- | --- |
| [Directed minimum cut](graph_algorithms/cuts/minimum_cut/directed_mincut/directed_mincut.pdf) | A randomized reduction to maximum flow gives almost-linear time for polynomially bounded positive integer weights. | [LaTeX](graph_algorithms/cuts/minimum_cut/directed_mincut/directed_mincut.tex) · [BibTeX](graph_algorithms/cuts/minimum_cut/directed_mincut/references.bib) |
| [All-pairs shortest paths](graph_algorithms/shortest_paths/all_pairs_shortest_paths/all_pairs_shortest_paths.pdf) | Random sampling and [selected-entry matrix multiplication](algebraic_algorithms/selected_entry_matrix_multiplication/selected_entry_matrix_multiplication.pdf) give a truly subcubic expected running time for real weights and no negative cycles. | [LaTeX](graph_algorithms/shortest_paths/all_pairs_shortest_paths/all_pairs_shortest_paths.tex) · [BibTeX](graph_algorithms/shortest_paths/all_pairs_shortest_paths/references.bib) |
| [Selected-entry matrix multiplication](algebraic_algorithms/selected_entry_matrix_multiplication/selected_entry_matrix_multiplication.pdf) | A grid of shared block products and checksums computes only the requested entries. The [APSP reduction](graph_algorithms/shortest_paths/all_pairs_shortest_paths/all_pairs_shortest_paths.pdf) uses the square-output case. | [LaTeX](algebraic_algorithms/selected_entry_matrix_multiplication/selected_entry_matrix_multiplication.tex) · [BibTeX](algebraic_algorithms/selected_entry_matrix_multiplication/references.bib) |
| [Integer 3SUM](additive/integer_3sum/integer_3sum.pdf) | Hashing and subset convolution answer all target queries in $O(n^{1.965})$ expected time for polynomially bounded integers, with one-sided error. | [LaTeX](additive/integer_3sum/integer_3sum.tex) · [BibTeX](additive/integer_3sum/references.bib) |

## Contributing

If you can improve a running time, simplify an algorithm or proof, or make the exposition clearer, open a pull request. See [Citing another note](CONTRIBUTING.md#citing-another-note) for the citation format.
