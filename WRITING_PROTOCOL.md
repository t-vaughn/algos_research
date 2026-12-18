# Writing an algorithms paper

Assume the reader knows the standard mathematics of the area and has never seen this algorithm. By the end they should be able to explain why it works, account for its running time and execute it on a new example. Test these separately. A reader can understand every line of a proof and still have no idea how anyone came up with the algorithm.

The input to this procedure is a result and its proof. The [sign descent paper](writing/sign_descent/sign_descent.pdf) is a worked example. It gives a new exposition of [the same algorithm](https://arxiv.org/abs/2611.27907v2). Its [source](writing/sign_descent/sign_descent.tex) and [bibliography](writing/sign_descent/references.bib) are included.

## 1. Recover the reader's questions

Read the theorem first. What would you try? Where would it get stuck? Which part of the running time looks implausible? Save the questions before reading the proof. If you already know the proof, give the statement alone to a fresh reader.

Now read the proof. Pick three questions to use when checking the paper later.

- **Progress.** Give the reader an exact implementation of the most expensive operation for free. What is still hard? What makes the algorithm work even in that idealized setting?
- **Speed.** Price the obvious implementation and the proposed one in the same units. Where does the saving come from?
- **Execution.** Find a state in which two plausible readings of the algorithm lead to different next steps. What would the reader actually do?

In sign descent, even an exact gradient oracle leaves the first question open. Why should following gradient signs ever produce a partial coloring? A good comparison direction would itself solve the problem at the start of a phase. Its existence suffices because the gradient signs do at least as well to first order. That observation gives us a reason to design an objective, and the qualification “to first order” gives us a reason to study the step length.

## 2. Choose what to explain

For each difficult choice, sketch two ways to teach it. Try starting one from a special case and the other from the last calculation in the proof. Which requirement in that calculation would have suggested the construction? Write down the sequence of observations before drafting prose.

For example, suppose we want to estimate a trace involving a matrix power. Section 3.2 of the example starts with a whole family of unbiased estimators. Any two nonnegative integer powers with $a+b=\ell-1$ will do. But we have to pay for the squared lengths of both probe vectors, and we control moments only through degree $\ell$. Thus we want

$$
2a\le\ell,\qquad 2b\le\ell.
$$

For even $\ell$ this leaves just $\ell/2-1$ and $\ell/2$, up to order. A reader who has seen the two requirements can supply the formula.

Choose the better explanation for each decision independently. Before discarding a plan, identify its strongest observation. Try keeping it in the winning plan. If a step is still hard to follow, write it out at whatever length it takes to make it clear. Shorten it only after you know which inferences the reader needs.

## 3. Write the paper

Start with the problem, the definitions needed to state the theorem and the theorem itself. In this collection we omit the abstract and introduction. Use the first section to start solving the problem.

- Before a subroutine, say what its caller needs and how much it can cost. Prove the subroutine later if its guarantee is enough to keep going.
- When a natural approach almost works, follow it to the point where the next requirement matters. Be precise about whether the approach fails or the current estimate is too weak.
- Derive important parameters from their competing uses. Leave constants, rounding and exceptional cases until they affect an argument.
- When the algorithm maintains several related objects, follow one update. Say which objects change and what is still available afterward.
- Give the reader enough intermediate algebra to check the proof on the page. State the hypotheses and the guarantee of each imported result where it is used.

In Section 3.4 the estimate at time 11 uses corrections over $[0,8]$, $[8,10]$ and $[10,11]$. At time 12 we return to the estimate at 8 and add the correction over $[8,12]$. The walk itself has still taken all twelve steps. A single update explains what the algorithm is allowed to forget.

## 4. Read it cold

Give a fresh reader the draft without the plans, earlier versions or intended answers. For a difficult passage, reveal one paragraph at a time. Ask the reader to record what the passage states, what follows immediately, what they supplied themselves and what they expect to learn next. Keep the first answer even if a later paragraph resolves the problem.

After the reading, put the paper away and ask the three questions from the first step. Vary an example so that quoting the text will not suffice. For sign descent, which estimate do we use at time 20? What changes if we put one more power on the longer probe? Which part of the comparison argument would survive a full step?

Separately, have a mathematical reviewer check the claims against the proof. Pay particular attention to conditioning, quantifiers, changes of norm, costs hidden in subroutines and statements that an alternative is impossible. A persuasive explanation can make an incorrect inference unusually easy to miss.

## 5. Revise selectively

Ask each reviewer for one passage the reader could understand perfectly well but has no reason to learn yet. Remove it and read across the gap. If the reader needs it later, try moving it to the first use.

For a difficult sentence, try changing the subject or the order of the operations. Compare the alternatives in their paragraph. Keep a change when you can name the ambiguity it removes, the inference it supplies or the calculation it makes easier to check. Leave good passages alone.

Finally read the complete paper in order, check the algorithms against the proof, and inspect the rendered pages. Preserve the attribution for the mathematics and say who wrote the exposition. The [contribution guide](CONTRIBUTING.md) gives the repository conventions.
