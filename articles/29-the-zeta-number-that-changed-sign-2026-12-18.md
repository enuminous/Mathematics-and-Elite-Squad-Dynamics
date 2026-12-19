# DISPATCH 29 — THE ZETA NUMBER THAT CHANGED SIGN
## A Black-Hole Calculation, Two Answers, and the Ministry of Please Show Your Work

**Mathematics and Elite Squad Dynamics**  
**December 18, 2026**  
**Matthew Chenoweth Wright**

> The universe may be mysterious. The arithmetic is still expected to balance.

### The scene

Somewhere in the great municipal building known as Theoretical Physics, a black-hole calculation has arrived at the front desk.

It is wearing a very expensive coat. It has a paper with hundreds of equations. It says it has already been checked.

The clerk asks for the number.

The paper says: **+6.65246**.

A second clerk follows the printed instructions, runs the calculation two different ways, and gets: **−3.4767864797**.

The room goes quiet.

“Are those close?” asks the intern.

“No,” says the clerk. “One is above zero. The other is below it. That is not a rounding error. That is a sign change.”

Welcome to QG-043, our investigation of a disagreement in a mathematical calculation used in a study of black holes.

This is not a story about catching famous scientists in a mistake. It is a story about a number that refuses to come out the way the paper says it should—and about the difference between finding a discrepancy and proving who caused it.

### What is a zeta number, and why is it in a black-hole paper?

The paper we examined is by M. S. Volkov and A. Wipf. It studies quantum effects connected with black-hole pair creation in a universe with a positive cosmological constant.

“Pair creation” here is a theoretical process in which a black-hole pair can appear in a quantum description of the universe. The calculation is not a report that anyone watched two black holes pop into existence. It is a mathematical analysis of what the theory predicts.

To make that prediction, physicists have to add up contributions from possible waves or modes of a field. There can be infinitely many of them. Infinity is not especially cooperative when you ask it for a tidy answer.

One tool physicists use is called **zeta-function regularization**. In plain language, it is a carefully defined mathematical way to assign useful finite quantities to certain infinite sums. It is not permission to make up a number. The rules of the continuation have to be stated and followed.

In the paper, one of the relevant quantities is a derivative of a function called Q. The name is less important than the job: it is part of the bookkeeping needed to calculate the quantum contribution.

### The paper's answer versus the reproduced answer

The published paper gives the vector-sector value as approximately:

| Calculation | Reported value |
|---|---:|
| Value printed by Volkov and Wipf | **+6.65246** |
| Direct evaluation of their printed continuation formula | **−3.4767864797** |

The second value was obtained using two numerical approaches: arbitrary-precision integration with mpmath, and an independent adaptive integration using SciPy's QUADPACK routines. The two numerical implementations agreed to the displayed precision.

We also ran a tensor-sector control calculation. That result, approximately **+3.7234414707**, agrees with the paper's published **+3.72344**.

That control matters. It does not prove the vector calculation is correct, but it makes the simple explanation “the computer code is broken everywhere” less convincing.

### The mathematical tripwire

The vector spectrum in the paper begins at j=2. In the notation used there, the sum is:

\[
\zeta_1(s)=\frac{3^s}{2}\sum_{j=2}^{\infty}
\frac{j(j+3)(2j+3)}{[j(j+3)-4]^s}.
\]

The paper's general Q-function notation is:

\[
Q(k,\nu,c\mid s)=\sum_{j=k}^{\infty}
\frac{(2j+3)(j(j+3)+c)}{(j(j+3)+\nu)^s}.
\]

So the displayed vector sum corresponds to Q(2,−4,0|s).

There is a wrinkle: an earlier equation in the paper appears, in the text-extracted version, to use Q(1,−4,0|s). Taken literally, the j=1 term has a zero denominator. Later equations use k=2, which matches the stated positive-mode sum. This may be a typographical issue, a transcription issue, or a clue to a convention that needs checking against the original page and derivation.

The numerical disagreement is not explained by a small change in the phase convention we tested. A principal one-argument arctangent changes the result only by about 1.52 × 10⁻⁵, nowhere near the gap between the two reported values.

That is why this is worth investigating. We have a large mismatch, a control calculation that agrees, and a possible notation snag. We do not yet have the final explanation.

### The Ministry's four suspects

The Ministry of Bad Ideas has opened four folders:

1. **A numerical error in the original calculation.** Possible, but not established.
2. **A typo or transcription problem in the printed formula.** Also possible.
3. **A branch or convention issue.** Complex logarithms and analytic continuation have rules; using the wrong branch can change an answer.
4. **An error in our reconstruction.** The least entertaining suspect, and therefore one we must investigate just as seriously.

The next test is independent analytic continuation directly from the defining spectral sum—not simply another evaluation of the same printed integral. That is the mathematical equivalent of checking the witness against a second camera angle.

### What this does—and does not—tell us about black holes

It tells us that the vector-sector value obtained by directly evaluating the printed continuation formula under the continuous complex-phase convention does not match the value printed in the paper.

It does **not** yet tell us which value should replace the other in the complete physical calculation.

It does **not** establish a corrected black-hole pair-creation rate.

It does **not** show that the paper's whole analysis is wrong.

And it certainly does not mean that black holes have started behaving differently because a number changed its sign in a notebook.

The complete calculation includes other ingredients: mode counting, zero-mode treatment, ghost contributions, normalization choices, and the mathematical prescription used to continue the sums. Those pieces must be checked together before anyone announces a revised physical prediction.

### The rule of the journal

A scientific result is not made reliable by the prestige of the person who wrote it. Nor is it made reliable because a new researcher has produced a dramatic alternative number.

The test is whether another person can follow the definitions, reproduce the steps, and understand every assumption.

That rule applies to Volkov and Wipf. It applies to this investigation. It applies especially to the editor, who is not allowed to award himself a medal for discovering a problem before finishing the check.

The journal's motto remains: **All bullshit is welcome. Unlabeled bullshit is not.**

Here is the label on this one:

> **PRELIMINARY DISCREPANCY — NOT A FINAL CORRECTION.**  
> The printed continuation formula has been numerically evaluated by two methods, producing a vector-sector value inconsistent with the value printed in the source paper. Independent continuation from the defining spectral series remains necessary. Attribution of the discrepancy and its effect on the full physical result are unresolved.

### Sources and research record

- M. S. Volkov and A. Wipf, “Black hole pair creation in de Sitter space: a complete one-loop analysis,” *Nuclear Physics B* **582** (2000), 313–362. [arXiv:hep-th/0003081](https://arxiv.org/abs/hep-th/0003081).
- Monolithic / QG-043, [public preliminary technical note](https://github.com/enuminous/papers/blob/main/QG-043-Vector-Zeta-Discrepancy-Preliminary-Note-2026-12-18.md).
- Reproduction work: [QG-043 research branch](https://github.com/enuminous/papers/tree/research/qg-043-vector-zeta-reproduction).

**Editorial status:** Research satire and accessible technical journalism. The discrepancy is reported; the source of the discrepancy and any corrected physical conclusion remain unresolved.
