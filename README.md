# A proposed invariant subspace counterexample on ℓ²

An exposition of the 2026 paper that constructs a bounded operator on ℓ² with no nontrivial closed invariant subspace, and of its Lean formalization: the problem and its history, the MathDB, paper and Lean statements compared, the finite-dimensional block construction, the tower and limit argument, and the Lean declarations that carry each step.

[Read the article (PDF)](https://github.com/cadamcat/invariant-subspace-exposition/releases/latest/download/invariant-subspace-exposition-article.pdf) · [MathDB problem #315900](https://mathdb.com/p/315900)

- Author: Yao Xu.
- Version: v1.0.0.
- Date: 14 December 2026.

## Status of each part

- **Paper claim:** *A counterexample to the invariant subspace problem on ℓ²* (Theorem 1.1) constructs a bounded operator on ℓ² for which the orbit of every nonzero vector spans a dense subspace, so no nonzero proper closed invariant subspace exists.
- **Lean:** the development `isp-hilbert-spaces` in [anthropics/formal-math](https://github.com/anthropics/formal-math/tree/6bb031d7ecd6f25331359cd20e5d4333f389da9b/isp-hilbert-spaces) (commit `6bb031d7`) proves `onL2`, `not_ISP` and `hilbert_space_form`. We read the statements against MathDB's formulation and the paper, compared where the paper and the Lean source make different constructions, and traced the proof bodies; we have **not yet rebuilt** the development. A later version will report our build.
- **Not established here:** independent refereeing of the paper.

Every paragraph of the article carries one of four labels: **Classical** (established literature, cited), **Paper claim** (asserted in the cited paper, with section and page), **Proved in the Lean source** (a declaration with a proof body in the pinned Lean source, checked by reading the source; we have not yet rebuilt it), and **Interpretation** (our explanation or comparison).

This exposition is our own work and has not been peer reviewed. Our contribution is the explanation, the comparison of the MathDB, paper and Lean statements, and the map from the paper's argument to the Lean declarations. The mathematics is due to the authors cited. Developed with AI assistance.

## Sources

- The paper and the Lean development, both in [anthropics/formal-math](https://github.com/anthropics/formal-math) at commit `6bb031d7ecd6f25331359cd20e5d4333f389da9b` (directory `isp-hilbert-spaces`; Lean v4.34.1).
- The Lean citations in the article link to that commit.

## Build

```bash
cd article
latexmk -xelatex main.tex
```

## Licences

- Article text and figures: [CC BY 4.0](LICENSE-CC-BY-4.0.txt).
- Third-party material keeps its rights: the article quotes verbatim the Lean statements in `article/generated/`. See [THIRD_PARTY.md](THIRD_PARTY.md).
