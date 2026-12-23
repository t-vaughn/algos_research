# Contributing

## Paper structure

The [writing protocol](WRITING_PROTOCOL.md) develops these guidelines using [sign descent](writing/sign_descent/sign_descent.pdf) as an example.

Start with the main theorem. Give the problem and any definitions needed
to read the statement first. Skip the abstract and introduction.

Develop the algorithm in the order a reader could discover it. Before a
nonobvious choice, show what the next step needs to accomplish. If a
natural alternative almost works, show where it falls short. Derive a
parameter from the bounds it must satisfy, and show which cost the faster
algorithm avoids. Keep enough algebra to check the argument on the page.

Give a returning reader one place to recover the procedure, including the
order of updates and the treatment of ties, failures and restarts. For a
first reading, explain the constraints that led to those choices. Link the
two passages when they are far apart.

Test the derivation, running time and execution separately. Change an
input so that two plausible readings give different intermediate values.
When comparing revisions, check that a preference survives reversing
the order of the drafts. Keep the existing passage on a tie.

Include the paper's specific AI credit in an unnumbered AI Methodology
section before the references.

## Paper length and formatting

Keep citations and bibliography entries at the normal text size. Let the
references run onto another page as needed. Judge length by how much the
reader has to read. Keep the usual margins, type size and spacing even
when the last page is short.

## Citing another note

Name the result you use, cite its theorem or section, and state the assumptions and bound your argument needs. A reader should be able to follow the argument with only the current PDF open.

For example, the [all-pairs shortest paths note](graph_algorithms/shortest_paths/all_pairs_shortest_paths/all_pairs_shortest_paths.tex) states the square-output bound with $\tau=1/8$ and directs readers to Theorem 1 of [Selected-Entry Matrix Multiplication](algebraic_algorithms/selected_entry_matrix_multiplication/selected_entry_matrix_multiplication.pdf) for the proof.

    We use the square-output case of Theorem~1 in
    \emph{Selected-Entry Matrix Multiplication}~\cite{selected_entry_matrix_multiplication},
    with $\tau=1/8$.

Add an `@misc` entry to the citing paper’s own bibliography so each paper builds independently. Use the cited paper’s filename without the extension as the key. Include the author, title, collection and year. Link the title to the PDF on GitHub with an absolute URL so the link works from a downloaded paper.

See the [APSP bibliography](graph_algorithms/shortest_paths/all_pairs_shortest_paths/references.bib) for a complete example.

Credit the original research separately. Cite the collection note when you rely on its particular proof, formulation or improvement.

When moving a paper or renumbering a result, search the repository for its citation key and old path. Update the affected citations and rebuild the citing PDFs. If an argument depends on a specific revision, use a GitHub permalink to that revision.
