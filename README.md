# Three rectangular cuts of Wigner 6j matrices

**Ali Reza Motavalli** · Independent researcher · Revised unrefereed preprint, 25 December 2026 · [ORCID](https://orcid.org/0009-0002-7640-125X) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

[Read the paper](ThreeCuts-revised.pdf) · [Download the exact LaTeX source and verification archive](ThreeCuts-revised-source-and-checks.zip) · [SHA-256 digests](SHA256SUMS)

Three choices of opposite edges give rectangular cuts of recoupling matrices with possibly different dimensions. After removing the zero and unit eigenvalues, their Gram matrices have a common spectrum with multiplicities. Its size is the least of the twelve triangle slacks. The identity holds for every positive real q, including the ordinary signed Wigner formula at q = 1.

The paper retains complementary finite and hypergeometric proof routes, identifies a singular counting-parameter specialization of the discrete Selberg transformation, and describes a height identity across two distinct weighted hexagon boxes. The revised Theorem 12.1 proves the finite weighted q-Racah counting law directly with actual normalized nonnegative Vandermonde masses and equality of every count probability. The physical Borodin–Gorin–Rains tiling-slice law and conversion to complementary particles remain written arguments, not a machine-checked probability model on tilings.

## Verification

The archive supplies the exact LaTeX manuscript, complete original 50-module Lean presentation and eight additional modules. All 58 sources were freshly strict-compiled and replayed by the native Lean kernel checker (Lean 4.34.1 with pinned Mathlib). The formal results include literal endpoint factorial weights, box support and threshold reconstruction, normalization and nonnegativity, and equality of every weighted finite count probability. The original classical and quantum spectral theorem remains verified. The independent exact box-weight checks were rerun successfully for 18,144 oriented arrays at each of q = 2 and q = 2/3. Historical comparison, the external tiling law, the discrete Selberg/Watson limits and this paper's Heun appendix remain written.

This is the scalar, determinant and weighted-height foundation. The distinct operator extensions are developed in [Joint spectra of Wigner 6j cuts and commuting Heun operators](https://github.com/alirezmota-zo/wigner-6j-joint-heun) and [Elliptic three-cut spectra and a marked Weyl symmetry](https://github.com/alirezmota-zo/elliptic-three-cut-heun). Historical priority is not established by the finite checks or formal proof.

The preceding manuscript and archive remain available at the immutable [prior main commit](https://github.com/alirezmota-zo/wigner-6j-three-cuts/tree/a5b2172b6d687b718e0e290e55352fa834917335).

## Authorship and AI assistance

The author contributed to problem selection, critical interrogation of intermediate arguments and direction of solution strategies. OpenAI ChatGPT and Codex assisted with mathematical development, formalization, calculations and drafting. Google Gemini assisted with mathematical critique of the finite weighted-count theorem and its exposition. This preprint has not undergone independent human peer review.

This work by Ali Reza Motavalli is licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).
