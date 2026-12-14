# Erdős Problem #20 from the fixed-base sunflower theorem

**Credit.** The combinatorial input is OpenAI's: [openai/math](https://github.com/openai/math/tree/0a7d702ba75db81ba09de7600adeefcd637588c1) (commit `0a7d702`) proves the Erdős–Rado sunflower conjecture with a fixed base, `OAI.Combinatorics.Sunflower.erdosRadoSunflower`: for each r ≥ 3 there is C such that every family of more than C^k sets of size k contains r sets with a common pairwise intersection. In the notation below, Erdős and Rado (J. London Math. Soc. 35 (1960)) proved f n k ≤ n!(k − 1)^n + 1 and asked for a bound of the form c_k^n. This repository adds a Lean 4 proof of the formal-conjectures statement from the openai/math theorem.

**Statement.** `f n k` is the least m such that every family of at least m sets of size n contains k sets that form a sunflower. Definitions and statement are from formal-conjectures (`ErdosProblems/20.lean` and `FormalConjecturesForMathlib/Combinatorics/SetFamily/Sunflower.lean`, commit `80b5e12`), verbatim.

| Theorem | Statement | Axioms |
|---|---|---|
| `Erdos20.erdos_20` | there is c : ℕ → ℕ with f n k < (c k)^n for all n > 0 and all k | propext, Classical.choice, Quot.sound |

**Proof.** `Transfer.lean` derives the statement from `FixedBase`, the statement of `erdosRadoSunflower`. For each k it takes C_k from the theorem with r = max k 3 and sets c k = C_k + 2. A family of at least C_k^n + 1 sets of size n is finite; as a family of finite sets it has more than C_k^n members, so it contains max k 3 sets with a common pairwise intersection, and any k of them form a sunflower. Thus f n k ≤ C_k^n + 1 < (C_k + 2)^n. `Solution.lean` applies `erdosRadoSunflower`.

**Files.** `Challenge.lean` (statement), `Solution.lean` (proof), `Defs.lean` (the formal-conjectures definitions, with the text and imports of `Challenge.lean`), `Transfer.lean`, and the import closure of `OAI.Combinatorics.Sunflower.FixedBase`: `OAI/` (7,272 files from openai/math), `Lemmata/` (37 files from ZIB-IOL/lemmata) and `FixedPointTheorems/` (5 files from harfe/fixed-point-theorems-lean4). Each directory has `SHA256SUMS`, `SHA256SUMS.upstream` and its license. `OAI/PATCHES.md` lists the changes for this toolchain: module form for every file, one build option, and proof-only changes to single files. No statement changes.

**Build.** Lean v4.35.0-rc2, Mathlib `065356127b1d`:

    lake exe cache get
    lake build

**License.** Apache-2.0. `OAI/` is Apache-2.0 (`OAI/LICENSE`), `Lemmata/` is CC BY 4.0 (`Lemmata/LICENSE`), `FixedPointTheorems/` is MIT (`FixedPointTheorems/LICENSE`). The definitions and statement in `Challenge.lean` and `Defs.lean` are from formal-conjectures, Apache-2.0.
