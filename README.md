# A proposed invariant subspace counterexample on ℓ²

An exposition of the 2026 paper that constructs a bounded operator on ℓ² with no nontrivial closed invariant subspace, and of its Lean formalization: the problem and its history, the MathDB, paper and Lean statements compared, the finite-dimensional block construction, the tower and limit argument, and the Lean declarations that carry each step.

[Read the article (PDF)](https://github.com/cadamcat/invariant-subspace-exposition/releases/latest/download/invariant-subspace-exposition-article.pdf) · [MathDB problem #315900](https://mathdb.com/p/315900)

- Author: Yao Xu.
- Version: v1.2.0.
- Date: 25 December 2026.

## Changes in v1.2.0

- The article (version 1.2) is rewritten without evidence labels. The text itself says where a statement comes from, and Section 6 says once what the authors report and what we checked.
- Short explanations in words come before the hard steps: why the paper couples finite blocks, how the short chains are joined into one long chain, what Reach and Split are for, why the operators are repeated in every copy, how Fibers and Splitting move through the tower, and what stays fixed in the limit. They follow the paper's own words where it explains a step, cited by section and page; where a picture is ours, the text says so.
- Credits that the paper gives and the article had left unnamed are added: OpenAI's construction on hyperinvariant subspaces and Xie's summary of it, which inspired the block construction, and the 2023 preprints of Enflo and Neville are now in the references.
- A typing error in the displayed formula for Split (Section 4.4) is corrected.
- The version number skips 1.1 to match our other expositions.

## Status

The paper *A counterexample to the invariant subspace problem on ℓ²* (Theorem 1.1) constructs a bounded operator on ℓ² for which the orbit of every nonzero vector spans a dense subspace, so no nonzero proper closed invariant subspace exists. The Lean development `isp-hilbert-spaces` in [anthropics/formal-math](https://github.com/anthropics/formal-math/tree/6bb031d7ecd6f25331359cd20e5d4333f389da9b/isp-hilbert-spaces) (commit `6bb031d7`) proves `onL2`, `not_ISP` and `hilbert_space_form`. We read the statements against MathDB's formulation and the paper, compared where the paper and the Lean source make different constructions, and traced the proof bodies. We have not built the Lean development, and as of 25 December 2026 we know of no independent refereeing of the paper.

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
