# Writing an algorithms paper

Write for someone who knows the mathematics of the area and has never seen this algorithm. Can they explain why it works, account for its running time and execute it on a new input? Test each separately.

[Spectral sparsification by sign descent](writing/sign_descent/sign_descent.pdf) is a worked example. It gives a new exposition of [the original algorithm](https://arxiv.org/abs/2611.27907v2). The [source](writing/sign_descent/sign_descent.tex) and [bibliography](writing/sign_descent/references.bib) are included.

## 1. Start from the theorem

Read just the problem and the guarantee. What would you try first? Where would you get stuck? Which part of the running time seems implausible? Write these questions down before reading the proof. If you know it already, give the statement to a fresh reader.

After reading the proof, pick three questions to check at the end.

- **Progress.** Suppose the most expensive operation were free. What would still be hard?
- **Speed.** Price the obvious implementation and the proposed one in the same units. Where does the saving come from?
- **Execution.** Find a state where two plausible readings give different next steps. Which step does the algorithm take, and what would go wrong with the other one?

In sign descent, even an exact gradient oracle leaves a puzzle. Why should following gradient signs ever produce a partial coloring? A good comparison vector would itself solve the problem at the beginning of a round. Its existence suffices because the signs do at least as well to first order. That gives us a reason to design an objective. The qualification “to first order” gives us a reason to study step length.

## 2. Decide how to teach the hard choice

Start with a complete draft in the order a reader could discover the algorithm. At a difficult choice, try another explanation. Show the invariant, the construction or one decisive calculation early. Does seeing the object help the reader understand what led to it? An entire second draft is useful when the change affects how several parts fit together. Otherwise ask a second writer to work on the difficult passage. Keep the existing manuscript in the comparison.

For example, a trace involving a matrix power has many unbiased estimators. The two probe vectors can use any nonnegative powers with $a+b=\ell-1$. We pay for their squared lengths and control moments only through degree $\ell$, so we want

$$
2a\le\ell,\qquad 2b\le\ell .
$$

For even $\ell$ the reader can now supply the powers $\ell/2-1$ and $\ell/2$, up to order. A formula that seemed arbitrary has become the only choice.

### Read once, then return to the algorithm

Decide what the reader should be able to derive on a first reading. Then identify what someone will come back to look up. In a long proof those may be different passages. Give each procedure one home. Put the order of operations, the state still available, the stopping rule and the handling of failures together. Link to the argument that justifies each unusual step.

In [the Komlós algorithm](discrepancy/komlos/komlos.pdf), a skipped draw counts toward the limit. Repeating the draw until it passes would change the distribution used in the proof. That distinction belongs where the reader decides what to do with a bad draw. In [matrix multiplication](algebraic_algorithms/matrix_multiplication/matrix_multiplication.pdf), giving the input and output orders of a transpose at the call saves the reader from deriving two reversals a second time.

### Test the choice of draft

Name the disputed task before comparing the versions. Predict which explanation will help and why. Give both versions the same assumptions and the same chance to be revised. Hide authorship and which version is current. Ask separately which one is easier to learn from and which is easier to use again.

Check whether the judgment follows presentation order or labels. Exchange them separately. If a vote reverses, try the disputed operation on a changed input. A concrete error is often more informative than another ranking. When comparing editorial methods across papers, also check how often simply keeping the original or always choosing one writer would have done as well. Count good passages displaced as well as weak ones improved.

Keep a sound existing passage on a tie. Choose one explanation for each step. Import a second observation only if it resolves a remaining difficulty. Read across both joins. A shorter argument that adds two endpoints and a second telescoping sum may cost the reader more.

## 3. Write the paper

Open with the problem, the definitions needed to read the main theorem and the theorem itself. Omit the abstract and introduction in this collection. Begin solving the problem immediately. If the connection between two parts is elusive, draft an abstract privately. Move its most useful sentence to the first place the reader can use it. In sign descent the short steps needed for progress also let us afford the estimates.

- Before a subroutine, say what its caller needs and how much it can cost. If the guarantee suffices to continue, defer its proof.
- Follow a natural attempt far enough to explain a requirement. Distinguish a counterexample to the method from a limitation of the estimate.
- Derive a parameter from the competing inequalities that constrain it. Delay rounding and large constants until they affect an argument.
- When several objects evolve, follow one update. Say what changes and what survives. Reuse the same example if it explains a later choice.
- Give enough intermediate algebra to check the proof on the page. State the hypotheses and precise guarantee of each imported result where it is used.

For example, the estimate at time 11 in sign descent uses corrections over $[0,8]$, $[8,10]$ and $[10,11]$. At time 12 we go back to the estimate at 8 and add a single correction over $[8,12]$. The walk itself has taken all twelve steps. This tells the reader what the algorithm is allowed to forget.

## 4. Try the proof on a new input

Give a fresh reader the draft without the plans, earlier versions or intended answers. Pause before a difficult choice. Ask what follows from the preceding paragraph and what remains to be shown. Keep the first response even if the next page resolves the question.

Put the paper away and try the three questions from step 1. Change an input so that quoting the text will not suffice. Which estimate does the walk use at time 20? What breaks if the longer probe takes one more power? Which part of the comparison argument survives a full step?

For a close comparison, give each reader one version. Specify the decisive steps of a correct solution in advance. Check intermediate values against an independently worked answer. Two valid methods may agree on the output. Try a perturbation that changes their intermediate values differently. Ask where the first changed decision occurs and how long the change persists. Distinguish an arithmetic slip, an incorrect rule and a valid alternative proof. If every reader succeeds, the test confirms that operation and leaves the choice of prose open.

Have a separate mathematical reviewer check quantifiers, conditioning, changes of norm, pricing of subroutines and the assumptions of cited results. Check any new proof on its own merits. A persuasive explanation can make an incorrect inference unusually easy to miss.

## 5. Revise selectively

Find a passage the reader can understand but has no reason to learn yet. Remove it and read across the gap. If it is needed later, try moving it to the first use. For a difficult sentence, change the subject or the order of operations and compare in context. Keep a change when you can name the ambiguity it removes, the inference it supplies or the calculation it makes easier to check.

Read the complete paper in order. Check each algorithm against its proof, rebuild from the source and inspect the rendered pages. Preserve attribution for the mathematics and say who wrote the exposition. Follow the [contribution guide](CONTRIBUTING.md) for formatting and references between papers.
