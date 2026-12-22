# Nil versus Nilpotent Evolution Algebras (`arXiv:2610.22248`, Question 15, Lean 4)

[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue.svg)](https://lean-lang.org/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542997.svg)](https://doi.org/10.5281/zenodo.25542997)
[![Dependencies](https://img.shields.io/badge/Dependencies-Init--only-brightgreen.svg)](NilVersusNilpotent.lean)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Unsolved Science PR #4994](https://img.shields.io/badge/Unsolved%20Science-PR%20%234994-purple.svg)](https://github.com/Okidoki9903/unsolved-science/pull/4994)

Machine-checked standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports) resolution of **Question 15 (`q:nil`, Nil versus nilpotent)** from:

> I. Kaygorodov, C. Martín González, and A. Viruel, *Evolution algebras: a survey of results and a list of open problems*, `arXiv:2610.22248` (October 2026; catalog ID `FORM-20857`).

## Problem Statement (Question 15)

> Give a combinatorial characterisation of nil evolution algebras of arbitrary dimension in terms of $\Gamma(A, B)$. Is a finitely generated evolution algebra which is nil of bounded index (with respect to principal powers) necessarily nilpotent?

## Main Results

Let $K$ be any field (more generally, any integral domain), and let $A$ be an evolution $K$-algebra of **arbitrary dimension** (finite or infinite) with natural basis $`B = \{e_i\}_{i \in I}`$ and associated directed graph $\Gamma(A, B)$ (with arrow $i \to j$ whenever $`\omega_{ij} \ne 0`$ in $`e_i^2 = \sum_j \omega_{ij} e_j`$). Principal powers are defined by $x^1 = x$ and $x^{k+1} = x^k x$.

1. **Part 1 — Combinatorial characterization of nil evolution algebras (`nil_iff_acyclic`, `nil_iff_acyclic_field`):**
   $A$ is nil (with respect to principal powers) **if and only if** $\Gamma(A, B)$ contains **no oriented cycles**.
   - Quantitatively (`acyclic_ppow_support_bound`): when $\Gamma(A, B)$ is acyclic, every element $x \in A$ supported on $s$ natural basis vectors satisfies $x^{s+2} = 0$.
   - Conversely (`cycle_implies_not_nil`): if $\Gamma(A, B)$ contains an oriented cycle, the sum $`x = \sum_{t=0}^{r-1} e_{v_t}`$ along any shortest oriented cycle satisfies $x^k \ne 0$ for all $k \ge 1$.

2. **Part 2 — Bounded principal nil index implies nilpotency (`nilOfIndex_tfae`, `nilOfBoundedIndex_iff_nilpotent`, `nilOfIndex_implies_full_nilpotent`):**
   For every integer $m \ge 1$ and every evolution $K$-algebra $A$ of arbitrary dimension (without even requiring finite generation), the following are equivalent:
   - $A$ is nil of bounded principal index $\le m$ ($x^m = 0$ for all $x \in A$);
   - $\Gamma(A, B)$ contains no directed walk of length $m - 1$;
   - $A$ is right (principal) nilpotent of index $\le m$ ($A^{\langle m \rangle} = 0$).

   Consequently, $A$ is nil of bounded principal index **if and only if** $A$ is nilpotent, with the sharp quantitative full nilpotency bound $A^{2^{m-2}+1} = 0$ for $m \ge 2$ (and $A^1 = 0$ for $m = 1$). In particular, the answer to the second part of Question 15 is **YES**.

3. **Companion Sharpness & Separation Results:**
   - **Necessity of bounded index (`rayAlg_one_generated`, `rayAlg_isNil`, `rayAlg_not_nilOfIndex`, `rayAlg_not_nilpotent`):** The infinite-dimensional $1$-generated ray algebra ($`e_n^2 = e_{n+1}`$ for $n \in \mathbb{N}$) is finitely generated and nil, yet neither nil of bounded index nor nilpotent.
   - **Sharpness of $2^{m-2} + 1$ (`chainAlg_nilOfIndex`, `chainAlg_nilpotentOfIndex`, `chainAlg_not_nilpotentOfIndex`):** For every $n \ge 1$ ($m = n + 1$), the $n$-dimensional chain algebra ($`e_i^2 = e_{i+1}`$ for $0 \le i < n - 1$, $`e_{n-1}^2 = 0`$) satisfies $x^{n+1} = 0$ for all $x$, has $A^{2^{n-1}+1} = 0$, and satisfies $A^{2^{n-1}} \ne 0$.

## Repository Contents

- [`NilVersusNilpotent.lean`](NilVersusNilpotent.lean): Standalone pure Lean 4 formalization (1,563 lines, `Init`-only, zero imports, zero warnings, standard axioms `[propext, Classical.choice, Quot.sound]` only on all 13 main/companion theorems).
- [`lean-toolchain`](lean-toolchain): `leanprover/lean4:v4.36.0`.
- [`verify_all.py`](verify_all.py): Portable Python 3 stdlib-only computational, hygiene, and live Lean 4 verification script.
- [`REPORT.md`](REPORT.md): Detailed technical report with proof outlines, theorem inventory, and verification summary.
- [`LICENSE`](LICENSE): MIT License.

## Verification

```bash
lean NilVersusNilpotent.lean
python3 verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542997](https://doi.org/10.5281/zenodo.25542997)
- **Concept DOI (all versions):** [10.5281/zenodo.25542996](https://doi.org/10.5281/zenodo.25542996)
- **Zenodo Record:** https://zenodo.org/record/25542997
