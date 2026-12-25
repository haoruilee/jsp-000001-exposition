# The Riemann Hypothesis, Prime Numbers, and Levent Alpöge’s Machine-Verified Proof (JSP-000001)

**A Committee-Grade, Lean-Aligned Exposition for the MathDB Pilot Track**

- **JSP Identifier:** `JSP-000001` ([catalog-0001-0100.md#JSP-000001](https://github.com/TheJustinSunPrize/awards/blob/main/problems/catalog-0001-0100.md#JSP-000001))
- **MathDB Problem:** [MathDB #315854 — Riemann hypothesis](https://mathdb.com/p/315854/riemann-hypothesis)
- **Process Track:** MathDB Cooperation Pilot — Exposition category (20% share under [`docs/award-process-mathdb.md`](https://github.com/TheJustinSunPrize/awards/blob/main/docs/award-process-mathdb.md))
- **Exposition Author / Editor:** `@haoruilee` (prepared with disclosed AI assistance; see [Section 9](#9-authorship-and-ai-assistance-disclosure))
- **Snapshot Date:** 2026-12-25 UTC
- **License for Original Exposition Text:** CC BY 4.0 (see [`LICENSE`](LICENSE))

> **Attribution & Scope Notice.** No original mathematical theorem or Lean formalization is claimed by `@haoruilee`. The mathematical proof and original Lean formalization of the Riemann Hypothesis and the Generalized Riemann Hypothesis for Dirichlet $L$-functions are due to **Levent Alpöge**, who credits **Claude** with assisting in both the discovery and formalization (`alpo.ge/remark.pdf`, 2026-11-20). The streamlined readable and compact Lean rewritings (`lsernau/grh-lean`, 2026-11-25) are Copyright 2026 Anthropic, PBC (Apache-2.0). Independent verification logs are due to Andrew V. Sutherland (with Claude Code), the Lean FRO, the Mathlib Initiative, and the Lean community.

---

## 1. Executive Summary and Verification Status

On **November 20, 2026**, Levent Alpöge announced a proof of the **Riemann Hypothesis (RH)** and the **Generalized Riemann Hypothesis (GRH) for Dirichlet $L$-functions**—co-developed and formalized in Lean 4 with Claude—releasing a four-page remark ([`alpo.ge/remark.pdf`](https://alpo.ge/remark.pdf)) and a 14-part Lean source archive (`alpo.ge/lean.tar.gz.part01`–`part14`, 239,275,554 bytes, 175,187 modules, 17,374,215 lines). On **November 21, 2026**, the Lean FRO and the Mathlib Initiative issued a [joint statement](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) certifying that the library proves Mathlib’s `RiemannHypothesis` (and four companion statements covering GRH for Dirichlet $L$-functions) and passed independent kernel checks.

Five days later, on **November 25, 2026**, a dramatically condensed rewriting appeared at [`lsernau/grh-lean`](https://github.com/lsernau/grh-lean) (commit `72fead102f663d5c7a407964a13dc0cf9d977207`, Apache-2.0), shrinking the source from 15,531,759 code lines (zero comments) to **299,902 code lines** in the readable edition (`grh/`, 803 files) and **76,149 code lines** in the compact edition (`grh-compact/`, 794 files). The community-maintained repository [`leanprover-community/riemann-hypothesis`](https://github.com/leanprover-community/riemann-hypothesis) (originally created as `Deicyde/riemann-hypothesis`) moved its `main` branch to this readable edition on November 25, 2026, while retaining the original release on the `original` branch and earlier cleanup work on the `alpoge` branch. On **December 24, 2026**, Andrew Sutherland completed a fresh two-machine clean-rebuild verification of both Nov 25 editions ("`VERDICT: all 15 checks exit 0`"), reproducing the November export hashes byte-for-byte ([`math.mit.edu/~drew/shortgrh/`](https://math.mit.edu/~drew/shortgrh/)).

**Status at a glance (as of 2026-12-25 UTC):**

| Dimension | Status | Evidence / Key Caveat |
| --- | --- | --- |
| **Withdrawal or retraction?** | **None found** | `alpo.ge/remark.pdf`, Lean blog, `drew/grh/`, and `drew/shortgrh/` show no retraction or invalidation as of 2026-12-25 UTC. |
| **RH (`Mathlib.RiemannHypothesis`)** | **Machine-verified** | Proved from `[propext, Classical.choice, Quot.sound]` only; checked by Lean’s default and paranoid kernels, `nanoda`, `con-leche`, `con-ron`, and `lean4lean`. |
| **GRH for Dirichlet $L$-functions** | **Machine-verified** | All moduli $N \ge 1$ and all Dirichlet characters $\chi$ mod $N$ (primitive and imprimitive). |
| **Dedekind, Hecke, and automorphic $L$-functions; ERH** | **Not checked / not claimed here** | Explicitly outside the verified statements in `drew/grh/`; Alpöge describes ERH only as an expectation ("with more time") in `remark.pdf`. |
| **Human comprehension & classical peer review** | **In progress** | As Sutherland’s `shortgrh/` caveats emphasize, machine verification establishes derivability in the kernels from Mathlib’s definitions and says nothing about whether mathematicians have yet read or understood the whole argument. |
| **JSP-000001 catalog & pilot register** | **Catalog flag updated; pilot claims blank** | `problems/catalog-0001-0100.md` records `Current status: Open` and `Lean proof: Yes` (PR `#5624`, 2026-11-22), pinning `ad608225…`; `problems/mathdb-pilot.md` shows blank Solution, Lean, and Exposition claim-status columns. Open issue `#5651` tracks linking the maintained edition. |

This exposition serves three purposes for a review committee and mathematical audience: (1) to place RH and its consequences for prime numbers in precise classical form; (2) to map the architecture of Alpöge’s proof directly onto actual verified Lean modules—covering **both** the catalog-pinned original commit `ad608225ea416789df8583671cebd3abd7eb9cb1` and the streamlined readable edition where the mathematical interfaces are documented; and (3) to separate rigorously what is machine-proved from what remains under broader mathematical scrutiny or outside scope.

---

## 2. Historical Context and Precise Problem Statement

In his 1859 memoir *Über die Anzahl der Primzahlen unter einer gegebenen Grösse* (*Monatsberichte der Königlichen Preußischen Akademie der Wissenschaften zu Berlin*, pp. 671–680), Bernhard Riemann studied the analytic continuation of the Dirichlet series

$$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s} \qquad (\operatorname{Re} s > 1)$$

to a meromorphic function on $\mathbb{C}$ with a single simple pole at $s = 1$ (residue $1$). Defining the completed zeta function

$$\Lambda(s) = \pi^{-s/2}\,\Gamma\!\left(\frac{s}{2}\right)\zeta(s),$$

Riemann established the functional equation $\Lambda(1 - s) = \Lambda(s)$. Because $\Gamma(s/2)$ has simple poles at $s = 0, -2, -4, -6, \dots$ and $\Lambda(s)$ has simple poles only at $s = 0$ and $s = 1$, $\zeta(s)$ vanishes at the negative even integers $s = -2, -4, -6, \dots$ (the **trivial zeros**), while $\zeta(0) = -1/2 \neq 0$.

Combined with the Euler product $\zeta(s) = \prod_p (1 - p^{-s})^{-1}$ for $\operatorname{Re} s > 1$ (and the Hadamard–de la Vallée Poussin nonvanishing theorem on $\operatorname{Re} s = 1$), all remaining zeros—the **nontrivial zeros**—lie in the **critical strip** $0 < \operatorname{Re} s < 1$, arranged symmetrically about the real axis and the **critical line** $\operatorname{Re} s = 1/2$.

> **Classical Riemann Hypothesis (1859).** Every nontrivial zero $\rho \in \mathbb{C}$ of $\zeta(s)$ satisfies $\operatorname{Re} \rho = \frac{1}{2}$.

In 2000, the Clay Mathematics Institute selected the Riemann Hypothesis as one of the seven Millennium Prize Problems (historical bounty USD 1,000,000; [claymath.org/millennium/riemann-hypothesis](https://www.claymath.org/millennium/riemann-hypothesis/)). In The Justin Sun Prize catalog it is **`JSP-000001`**, approximately 167 years after Riemann posed it.

### Generalized Riemann Hypothesis (Dirichlet $L$-functions)

For any integer modulus $N \ge 1$ and any Dirichlet character $\chi : (\mathbb{Z}/N\mathbb{Z})^\times \to \mathbb{C}^\times$ (extended by $0$ on integers not coprime to $N$), the Dirichlet $L$-function is defined for $\operatorname{Re} s > 1$ by

$$L(s, \chi) = \sum_{n=1}^{\infty} \frac{\chi(n)}{n^s} = \prod_{p} \left(1 - \frac{\chi(p)}{p^s}\right)^{-1}$$

and analytically continued to all of $\mathbb{C}$ (entire when $\chi$ is non-principal; meromorphic with a single simple pole at $s = 1$ when $\chi$ is principal). For $N = 1$, the unique character recovers $L(s, 1) = \zeta(s)$.

**GRH for Dirichlet $L$-functions** asserts that for every $N \ge 1$ and every Dirichlet character $\chi$ modulo $N$, every zero $s$ of $L(s, \chi)$ in the critical strip $0 < \operatorname{Re} s < 1$ satisfies $\operatorname{Re} s = 1/2$. Because inducing a primitive character $\chi_0$ modulo its conductor to a multiple $N$ multiplies $L(s, \chi_0)$ only by finitely many Euler factors $1 - \chi_0(p)p^{-s}$—none of which vanish in $\operatorname{Re} s > 0$—the statement for all characters is equivalent to the statement for primitive characters, and by the functional equation relating $L(s, \chi_0)$ and $L(1-s, \chi_0^{-1})$ it is equivalent to nonvanishing in the right half-plane $\operatorname{Re} s > 1/2$ (away from the pole $s = 1$ of a principal character).

> **Scope Distinction.** In number theory, "GRH" sometimes denotes the analogous conjecture for Dedekind zeta functions $\zeta_K(s)$ of number fields (often called the **Extended Riemann Hypothesis**, ERH), Hecke $L$-functions, or general automorphic $L$-functions. As documented verbatim on Sutherland’s verification page ([`drew/grh/`](https://math.mit.edu/~drew/grh/)): *"‘GRH’ here means Dirichlet L-functions: all moduli and all characters. Dedekind zeta functions, Hecke L-functions and automorphic L-functions in general are not among the statements that were checked."*

---

## 3. Why RH Controls Prime Distribution: Explicit Formula and Equivalent Bounds

The link between zeros of $\zeta(s)$ and the primes runs through the logarithmic derivative

$$-\frac{\zeta'(s)}{\zeta(s)} = \sum_{n=1}^{\infty} \frac{\Lambda(n)}{n^s} \qquad (\operatorname{Re} s > 1),$$

where the **von Mangoldt function** is $\Lambda(n) = \log p$ if $n = p^k$ is a prime power ($k \ge 1$) and $0$ otherwise. Its partial sum is the **Chebyshev function** $\psi(x) = \sum_{n \le x} \Lambda(n)$, which counts prime powers weighted by $\log p$ and satisfies $\psi(x) \sim \pi(x)\log x$ by partial summation.

Applying Perron’s contour-integral inversion to $-\frac{\zeta'(s)}{\zeta(s)}\frac{x^s}{s}$ and shifting the contour to the left picks up residues at:
1. $s = 1$: $+x$ (the main term, coming from the simple pole of $\zeta$);
2. each nontrivial zero $\rho$: $-x^\rho / \rho$ (the oscillatory terms);
3. $s = 0$: $-\zeta'(0)/\zeta(0) = -\log(2\pi)$;
4. the trivial zeros $s = -2k$ ($k \ge 1$): $+\sum_{k=1}^\infty \frac{x^{-2k}}{2k} = -\frac{1}{2}\log(1 - x^{-2})$.

For $x > 1$ not a prime power (or setting $\psi_0(x) = \frac{1}{2}(\psi(x^+) + \psi(x^-))$ in general), this yields **von Mangoldt’s explicit formula**:

$$\psi_0(x) = x - \sum_{\rho} \frac{x^{\rho}}{\rho} - \log(2\pi) - \frac{1}{2}\log\!\left(1 - x^{-2}\right),$$

where the sum over nontrivial zeros is taken symmetrically as $\lim_{T \to \infty} \sum_{|\operatorname{Im}\rho| \le T} x^\rho / \rho$.

The magnitude of each term $x^\rho / \rho$ is $|x^\rho|/|\rho| = x^{\operatorname{Re}\rho}/|\rho|$. Consequently, the supremum $\Theta = \sup\{\operatorname{Re}\rho : \zeta(\rho) = 0\}$ governs the size of the error $\psi(x) - x$: every zero at $\operatorname{Re}\rho = \frac{1}{2} + \delta$ injects a wave of amplitude $x^{1/2 + \delta}$ on the logarithmic scale $\log x$. RH ($\Theta = 1/2$) is therefore the statement that prime powers exhibit optimal, square-root-scale cancellation around $x$.

### Elementary and Explicit Arithmetic Equivalents Verified Alongside the Proof

A particularly illuminating check—because it eliminates dependence on the analytic definition of $\zeta(s)$ in the final statement—is to derive classical arithmetic inequalities known to be equivalent to RH:

1. **Schoenfeld’s explicit Chebyshev bound (1976).** Lowell Schoenfeld (*Math. Comp.* **30** (1976), 337–360, Theorem 10) proved that RH implies
   $$\left|\psi(x) - x\right| < \frac{\sqrt{x}\,\log^2 x}{8\pi} \qquad \text{for all } x \ge 73.2,$$
   and the converse also holds. Andrew Sutherland’s [`schoenfeld-rh-lean`](https://github.com/AndrewVSutherland/schoenfeld-rh-lean) (commit `0e52d7b1`) formalized this equivalence in Lean and combined it with the compact edition of `lsernau/grh-lean` to obtain `schoenfeld_strict_bound` unconditionally; both passed `lake comparator --paranoid` on Lean `v4.35.0` ([`drew/shortgrh/`](https://math.mit.edu/~drew/shortgrh/)).

2. **Robin’s inequality (1984).** Guy Robin (*J. Math. Pures Appl.* **63** (1984), 187–213) proved that RH is equivalent to
   $$\sigma(n) < e^{\gamma}\, n \log\log n \qquad \text{for all integers } n > 5040,$$
   where $\sigma(n) = \sum_{d \mid n} d$ and $\gamma$ is the Euler–Mascheroni constant.

3. **Lagarias’s inequality (2002).** Jeffrey C. Lagarias (*Amer. Math. Monthly* **109** (2002), 534–543) proved that RH is equivalent to
   $$\sigma(n) \le H_n + e^{H_n} \log H_n \qquad \text{for all integers } n \ge 1,$$
   where $H_n = \sum_{j=1}^n \frac{1}{j}$ is the $n$-th harmonic number.

4. **Cyclotomic corrected ideal Robin inequality.** Combining GRH for Dirichlet $L$-functions (`LFunction_eq_zero_re`) with [`kimihiro64/Robin1984`](https://github.com/kimihiro64/Robin1984) (commit `5ce18bf3`, 2026-11-23) yields `cyclotomic_corrected_ideal_robin` unconditionally: for every modulus $m \ge 1$ and $K = \mathbb{Q}(\zeta_m)$, there is a cutoff beyond which every nonzero ideal $\mathfrak{a} \subset \mathcal{O}_K$ satisfies
   $$\frac{\sigma_K(\mathfrak{a})}{N\mathfrak{a}} \le e^\gamma \kappa_K \left(\log\log N\mathfrak{a} + \frac{12 + 3\log|D_K|}{\sqrt{\log N\mathfrak{a}}}\right),$$
   where $\kappa_K = \operatorname{Res}_{s=1}\zeta_K(s)$ and $D_K$ is the discriminant of $K$.

### The Crucial Twist: Why a *One-Sided* Prime Sum Suffices

Traditional explicit-formula proofs demand *two-sided* bounds $|\psi(x) - x| \ll x^{1/2+\varepsilon}$. Alpöge’s proof instead exploits a **one-sided** upper bound on a smoothed, residue-class-filtered, quadratically weighted prime sum:

$$R_{q_0}(x) = \sum_{\substack{n \le x \\ n \equiv 1 \pmod{q_0}}} \Lambda(n)\bigl(1 - \chi_K(n)\bigr)\left(\frac{1}{n} - \frac{1}{x}\right) - \frac{\log x}{\varphi(q_0)} - c_{q_0} \le C\, x^{-1/2 + \varepsilon},$$

where $K = \mathbb{Q}(\sqrt{-d})$ for primes $d \equiv q_0/2 - 1 \pmod{q_0}$ (so $d \equiv 7 \pmod 8$ when $16 \mid q_0$), $\chi_K(n) = \left(\frac{n}{d}\right)$ is the Legendre symbol modulo $d$, and $c_{q_0}$ is the constant making $R_{q_0}(x) \to 0$.

> **Intuition Box — Why One-Sided Bounds Eliminate Zeros.**
> The Mellin transform of $R_{q_0}(e^v)$ has poles at the zeros of $L(s, \psi)$ (with *negative* sign in the residue) and at the zeros of $L(s, \psi\chi_K)$ (with *positive* sign). If a candidate zero $\rho$ with $\operatorname{Re}\rho > \beta > 1/2$ lies in a box where the *twisted* functions $L(s, \psi\chi_K)$ have no zeros (secured by choosing $d$ via a zero-density estimate from Pólya–Vinogradov), then the residue on the real interval $(\beta, 1)$ is nonnegative. **Landau’s lemma** for nonnegative transforms forces the abscissa of convergence to be bounded by the rightmost real singularity—contradicting the upper bound $R_{q_0}(x) \le A x^{\beta - 1}$ unless the untwisted zero multiplicity at $\rho$ vanishes too. (See `New.LFunction_ne_zero_of_primeRemainder_le` in `src/New/Reduction/Zeros/Criterion.lean`, which cites Suzuki 2024, arXiv:2411.07436, and Landau 1905.)

---

## 4. Proof Architecture Mapped to the Lean Module Graph

Because the proof evolved across **two distinct Lean layouts** between November 20 and November 25, 2026, a precise exposition must keep both straight:

1. **The JSP-catalog-pinned original release** (`Deicyde/riemann-hypothesis`, redirected to `leanprover-community/riemann-hypothesis`, commit `ad608225ea416789df8583671cebd3abd7eb9cb1`, 2026-11-21T02:59:53Z): Lean `v4.33.1`, Mathlib `0df444a360eaa60ab8c11dca51a86af692955474`, 175,187 modules, 17,374,215 lines (15,531,759 code lines, zero comments). Byte-identical to Alpöge’s 14-part archive apart from the added Comparator files (`src/Challenge.lean`, `comparator.json`, `export-targets.txt`).
2. **The streamlined readable edition** (`lsernau/grh-lean` `grh/` at `72fead102f663d5c7a407964a13dc0cf9d977207`, 2026-11-25, Lean `v4.35.0`, Mathlib `56a00585`; adopted on `main` of `leanprover-community/riemann-hypothesis`, inspected at `cd181234705059a5719c24808d66945e79a23cab`, 2026-12-21, Lean `v4.38.0-rc2`, Mathlib `3b556f815b813d7d43e156c4ffc2c07abb413ce0`): structured into `src/Lib` (495 files, background theory missing from Mathlib, importing nothing from `src/New`) and `src/New` (308 files including `Main` and `Statements`, the proof’s main argument), accompanied by `GUIDE.md`, `INDEX.md`, `CONTENTS.md`, and `REFERENCES.md`.

### 4.1 High-Level Dependency Architecture (Mermaid)

```mermaid
flowchart TD
    subgraph Classic["Inputs & Background Infrastructure (src/Lib)"]
        L1["Class field theory, CM Chowla-Selberg, Heights"]
        L2["Adelic reduction, Siegel-Weil, Rallis, Trace formula"]
        L3["Discrete series, Bessel functions, Weil/Fock spaces"]
        L4["Galois reps, Shimura varieties, p-adic Hodge & Kisin modules"]
        L5["PNT in progressions, Landau lemma, Polya-Vinogradov twist choice"]
    end

    subgraph Setup["Admissible Data & Arithmetic Framework (src/New/Reduction)"]
        P1["Parameters (q0 div by 18480, d = q0/2 - 1 mod q0) & Data (x, x1, b, m, r, k, t, M, N)"]
        P2["TwistedLattice: index, covolume, heights (TwistedLattice.lean)"]
        P3["PrimeSums: s_fin, s_inf, mainAmount, totalRemainder_eq"]
    end

    subgraph Three["Three Core Theorems"]
        TA["Theorem A: Short Forms (ShortAndEnough.lean)\nIterated theta lifts U(X0)->...->U(Xm), m ~ sqrt(x)\nSeesaw identity + CM theta derivatives + MarkOperator"]
        TB["Theorem B: Enough Forms (ShortAndEnough.lean)\nSecond moment (Spanning/), Siegel lemma, corank count\n<= 5 d_T log(1+2b^2) translates cover (1-4/b^2) d_T"]
        TC["Theorem C: Long Forms (LongForms.lean)\nProduct formula + auxiliary forms + m^2 exchange turns\nRegular anticyclotomic twists + Selmer / Kisin lifting"]
    end

    subgraph Core["Main Inequality & Analytic Reduction"]
        MI["star_inequality (MainInequality.lean)\nm * totalRemainder <= f * a * log^5(b)"]
        OS["eventually_primeRemainder_le_mul_rpow (OneSidedBound.lean)\nR_q0(y) <= (128 phi(q0) + 32) y^(-1/2 + eps)"]
        CR["LFunction_ne_zero_of_primeRemainder_le (Criterion.lean)\nNew.grh: DirichletLNonvanishingRightOfHalf"]
    end

    subgraph Heads["Exported Headline Theorems (Statements.lean / Main.lean)"]
        M1["riemannHypothesis (Mathlib.RiemannHypothesis)"]
        M2["riemannZeta_eq_zero_re"]
        M3["LFunction_ne_zero_of_half_lt_re"]
        M4["LFunction_eq_zero_re"]
        M5["LFunction_eq_zero_re_of_isPrimitive"]
    end

    L1 --> P1
    L2 --> TA
    L2 --> TC
    L3 --> TB
    L4 --> TC
    L5 --> OS
    L5 --> CR

    P1 --> P2
    P1 --> P3
    P2 --> TA
    P2 --> TC
    P3 --> MI

    TA --> MI
    TB --> MI
    TC --> MI
    MI --> OS
    OS --> CR
    CR --> M3
    M3 --> M4
    M4 --> M5
    M3 --> M1
    M1 --> M2
```

### 4.2 Exact Module Map: Pinned Release (`ad608225…`) vs. Readable Edition (`main`)

In the **pinned original release** (`ad608225ea416789df8583671cebd3abd7eb9cb1`), `src/Main.lean` is only 12 lines long and dispatches straight to `Supplements/Kernels/MainTheorems.lean`:

| Exported Theorem (`src/Main.lean`) | Pinned `ad608225…` Definition | Readable Edition `main` (`cd181234…`) Definition |
| --- | --- | --- |
| `riemannHypothesis` | `rhOfAll` (`Formalism.VW.rh_of_every allChi`, `CritLine.lean`) | `New.zeta_zeros_on_line New.grh` (`src/New/Main.lean:44`) |
| `riemannZeta_eq_zero_re` | `rhOfAll` | `riemannHypothesis` |
| `LFunction_ne_zero_of_half_lt_re` | `allChi` (`UpperTheory.FinalTheorems.everyCharacter`, `MainConclusion.lean`) | `New.grh` (`src/New/Reduction/OneSidedBound.lean:174`) |
| `LFunction_eq_zero_re` | `claimAll.2.1` (`Claim.strip allChi`, `ClaimStrip.lean`) | `New.zeros_on_line New.grh` (`src/New/Main.lean:35`) |
| `LFunction_eq_zero_re_of_isPrimitive` | `critAll` (`Formalism.VW.critLine allChi`, `CritLine.lean`) | `fun N _ χ _ ↦ LFunction_eq_zero_re N χ` |

In the pinned release, `lakefile.toml` declares ten libraries under `src/`: `BuildAid`, `CompanionTheory`, `Development`, `Formalism`, `GroundTheory`, `GroundTheoryFields` (splitting `GroundTheory.LocalFields` and `GroundTheory.GlobalFields`), `Lemmata`, `PositivityTheory`, `ReciprocityTheory`, `Supplements`, plus `Main` and the Comparator-added `Challenge`. Directly inspected entry modules trace:
- `src/Main.lean` → `src/Supplements/Kernels/MainTheorems.lean`
- `src/Development/AutomorphicArithmetic/CharacterBoxes/MainConclusion.lean` (`everyCharacter_of_row` applied to `UpperTheory.Gal.Int.galoisLocalGlobalStrong_recParameter`, using `UpperTheory.One.vwin_of_row` and `UpperTheory.Zero.LLC.recTExists`)
- `src/Development/AutomorphicArithmetic/CharacterBoxes/EveryCharacter.lean` (`plugWin`, `plugAll`, combining `GlobalTheory.Fc.shape_of`, `GlobalTheory.GLq.Green`, `UpperTheory.Top.shapeWin`, `UpperTheory.Top.supplyChi`, and `UpperTheory.Top.imprimitive`)
- `src/Development/AutomorphicArithmetic/CharacterBoxes/ClaimStrip.lean` (`prim_zero`, `prim_reflect`, `strip`)
- `src/Formalism/GammaFactorNonvanishing/CritLine.lean` (`gammaFactor_ne_zero`, `critLine`, `rh_of_every`)

*(GitHub’s recursive tree API truncates `ad608225…` at 45,137 items out of 175,187 modules; the module names above are exclusively those directly fetched and inspected via `gh api`.)*

### 4.3 Deep Dive: The Eight Mathematical Steps of Alpöge’s Proof

In `alpo.ge/remark.pdf`, Alpöge candidly describes his argument as *"a descendant of Stepanov’s"* proof of RH over function fields, adding in Footnote 4 that parts of his 20-item timeline paraphrase a Claude summary he had not yet fully mastered. Below we follow the **verified Lean interfaces** of the readable edition (`GUIDE.md`, `MainInequality.lean`, `OneSidedBound.lean`, `Criterion.lean`, `PrimeSums.lean`, `ShortAndEnough.lean`, `LongForms.lean`, `TwistedLattice.lean`), noting where each concept aligns with `remark.pdf`.

#### Step 1 — Reduction from the Critical Line to the Right Half-Plane
Both `Formalism.VW.critLine` / `Claim.strip` (pinned) and `New.zeros_on_line` / `New.zeta_zeros_on_line` (readable) use only elementary facts from Mathlib:
- If $L(s, \chi) = 0$ with $0 < \operatorname{Re} s < 1$, passing to the primitive character $\chi_0$ preserves the zero (`Claim.prim_zero`), because each stripped Euler factor $1 - \chi_0(p)p^{-s}$ satisfies $\|\chi_0(p)p^{-s}\| \le p^{-\operatorname{Re} s} < 1$ for $\operatorname{Re} s > 0$.
- If $\operatorname{Re} s < 1/2$, the gamma factor $\gamma(\chi_0, s)$ has no zero for $\operatorname{Re} s > 0$, so the completed function $\Lambda(s, \chi_0) = 0$. The functional equation sends this to $\Lambda(1 - s, \chi_0^{-1}) = 0$, hence $L(1 - s, \chi_0^{-1}) = 0$ with $\operatorname{Re}(1 - s) > 1/2$, contradicting `DirichletLNonvanishingRightOfHalf`.
- Specializing $N = 1$, $\chi = 1$ via `LFunction_modOne_eq` yields `RiemannHypothesis`.

#### Step 2 — One-Sided Prime-Remainder Criterion (`Criterion.lean`)
To prove `New.grh` for any character $\chi$ modulo $q$ and any $\rho \neq 1$ with $\operatorname{Re}\rho > 1/2$, pass to the induced modulus $q_0 = 18480 q$ (note $18480 = 16 \cdot 3 \cdot 5 \cdot 7 \cdot 11$), pick $d_0 = q_0/2 - 1 = 9240q - 1$ (so $d_0 \equiv 7 \pmod 8$ and $\gcd(d_0, q_0) = 1$), and choose $\beta \in (1/2, \operatorname{Re}\rho)$. The theorem `New.LFunction_ne_zero_of_primeRemainder_le` asks only that for **each** prime $d \equiv d_0 \pmod{q_0}$, there exists $A$ (allowed to depend on $d$) such that eventually
$$R_{q_0}(x) \le A\, x^{\beta - 1}.$$
It then selects a prime $d \equiv d_0 \pmod{q_0}$ whose quadratic twists $L(s, \psi \cdot (\cdot/d))$ are zero-free in the box $\{\beta \le \operatorname{Re} s,\ |\operatorname{Im} s| \le |\operatorname{Im}\rho|\}$ (`exists_entireL_legendreTwist_ne_zero`, derived from a Pólya–Vinogradov zero-density estimate in `Lib/Analytic/QuadraticTwist`), constructs the polar function $E(v) = R_{q_0}(e^v)$ with residues $r(s) = \frac{\text{untwisted}(s) - \text{twisted}(s)}{\varphi(q_0)s(1-s)}$, and applies `polar.landau` (`Lib/Analytic/Landau`) to conclude that the untwisted multiplicity at $\rho$ equals the twisted multiplicity $0$.

#### Step 3 — Two Cutoffs, CM Field, and Sparse $b$-Places (`PrimeSums.lean`, `OneSidedBound.lean`)
Fix $q_0$ (a multiple of $18480$) and a prime $d \equiv q_0/2 - 1 \pmod{q_0}$. Let $K = \mathbb{Q}(\sqrt{-d})$ (since $d \equiv 7 \pmod 8$, primes dividing $q_0$ split in $K$, and every non-split prime is at least $13$; `Parameters.thirteen_le_of_chiK_ne_one`). Let $E = K(\zeta_{q_1})$ be the CM field with $q_1 = q_0 T$, where $T = 3 l_0 2^s$ and $5040 = 7! \mid q_1$ (making $E/E^+$ stably unramified at all finite places).

The infinite places $\Phi$ of $E$ (identified with $(\mathbb{Z}/q_1\mathbb{Z})^\times$, cardinality $f = T\varphi(q_0)$) carry two distinguished subsets:
- **$a$-places** $\Phi_a$: places $\equiv 1 \pmod{q_0}$ (cardinality $T$).
- **$b$-places** $\Phi_b$: a **Behrend-type sparse** subset (`Parameters.IsSparse`) of places $\equiv -1 \pmod{q_0}$ (cardinality $\ge T/\log b$). Sparsity forbids triples $\sigma, \pm \ell^i \sigma, \pm \ell^j \sigma$ for primes $\ell \le kt$ and $0 < i < j < l_0$ (modulo the prime-to-$\ell$ part of $q_1$).

Assign weight $\kappa(\tau) = b = a/x$ for $\tau \in \Phi_b$, and $\kappa(\tau) = a/x_1$ elsewhere, where $a = xb$. Define the prime sum at each place $\tau$:
$$s_{\mathrm{fin}}(y, \tau) = \sum_{n \le a} \Lambda_K(n)\left(\frac{y}{n} - \kappa(-n\tau)\right)_+, \qquad \Lambda_K(n) = \Lambda(n)\bigl(1 - \chi_K(n)\bigr).$$
Replacing the cutoff $x_1$ by $x$ whenever $-n\tau \in \Phi_b$ isolates the congruence class $n \equiv 1 \pmod{q_0}$ precisely $\#\Phi_b$ times and zero times otherwise (`card_filter_mem_bPlaces`). Combining with the main inequality `star_inequality` ($m \cdot \mathrm{rem} \le f a \log^5 b$) gives `Data.primeRemainder_le`:
$$R_{q_0}(x) \le \frac{\varphi(q_0)\log^6 b}{m} + |R_{q_0}(x_1)| + \log b \cdot |R_1(x_1)|.$$
At the much larger cutoff $x_1 \ge x^{1000}$, the classical prime number theorem in progressions (`eventually_abs_primeRemainder_exp_le_inv_pow`) crushes both $|R_{q_0}(x_1)|$ and $|R_1(x_1)|$ below any inverse power $(\log x_1)^{-B}$, leaving the exponent $-1/2 + 6\delta$ from $\log^6 b / m$ (since $m \ge \sqrt{x}$ and $\log b \le x^\delta + 1$). Interpolating from integers to real $y \ge 2$ yields:
$$R_{q_0}(y) \le \bigl(128\,\varphi(q_0) + 32\bigr)\, y^{-1/2 + \varepsilon} \qquad \text{for all sufficiently large } y \in \mathbb{R}.$$

#### Step 4 — The Scale Hierarchy and the $\sqrt{X}$ Lift Chain (`GUIDE.md` §3)
For $0 < \delta < 1/100$ and large $x$, admissible data satisfy $(\log b)^{100} \le x$, $x^{1000} \le x_1$, $x_1^{100} \le b$, $(\log x_1)^6 \le \log b$, and $\log\log b \ge 100 \cdot \mathrm{constantBound}$:

| Parameter | Role | Asymptotic Size |
| --- | --- | --- |
| $m$ | Number of iterated theta lifts (power of $2$) | $[\sqrt{x},\, 2\sqrt{x}]$ |
| $r, k, t$ | Ranks ($r$ power of $3$, $k = r + 1 - m$, $t = 5r$) | $r \in [x^5, 3x^5]$, $k \in [r/2, r]$ |
| $s, l_0, T$ | Iwasawa/cyclotomic tower ($2^s = m^{22}$, $l_0 > 27s$, $T = 3l_0 2^s$) | $T \in [x^{11},\, x^{11}(\log b)^{1/5}]$ |
| $f$ | Number of infinite places of $E$ | $T\varphi(q_0)$ |
| $\Delta$ | Weight gap between consecutive lifts | $2r^8$ |
| $a$ | Derivative order at the $a$-places | $xb$ |
| $M = p_0 p_1$ | Auxiliary level primes ($\equiv 1 \pmod{q_2^2}$) | $[b^{20},\, b^{22}]$ |
| $N$ | Prime level ($\equiv 1 \pmod{q_2^2}$) | $\log N \in [m\log b,\, 30 m\log b]$ |
| `errorUnit` | Loss unit for errors and budgets | $f a \log^3 b$ |

> **Intuition Box — Stepanov Multiplicity Over $\mathbb{Z}$ via $\sqrt{X}$ Theta Lifts.**
> In Stepanov’s proof of RH (Hasse–Weil bound) for curves over $\mathbb{F}_q$, one constructs an auxiliary polynomial vanishing to high multiplicity $m$ at every $\mathbb{F}_q$-point—using derivatives $D^a$—and compares its degree against $m \cdot \#C(\mathbb{F}_q)$. Over $\mathbb{Z}$, ordinary differentiation does not preserve integers with exact $p$-adic divisibility. On a CM curve, however, the invariant derivation $D$ satisfies $D_p \equiv 0$ for inert $p$, giving exact divisibility in $D^a \theta(0)/\Omega^a$ (`New/Derivatives`). Alpöge’s central breakthrough—highlighted on page 1 of `remark.pdf`—was replacing high-order differentiation over $\mathbb{Z}$ by a **chain of $m \asymp \sqrt{x}$ theta lifts** between definite unitary groups $U(X_0) \to U(X_1) \to \dots \to U(X_m)$ (and matching chains $U(Y_0) \to \dots \to U(Y_m)$ on target forms), where each lift adds multiplicity while preserving automorphy and arithmetic integrality.

#### Step 5 — Upper Bound: Theorem A (`ShortAndEnough.lean`, `New/UpperBound`, `New/Derivatives`)
Define algebraic modular forms on definite unitary groups over $E$:
- **Source forms** `D.SourceForm` on $U(X_0)$ of rank $k$, weight $(a, 0, \dots, 0)$ at the $a$-places and $0$ elsewhere, principal level at the chosen primes dividing $\pi_M$, and last row $\equiv (0,\dots,0,1) \pmod{\pi_N}$; **ramified** source forms `D.ramifiedSourceForms` have mean $0$ under scalings at $\pi_N$.
- **Target forms** `D.targetForms` (of dimension $d_T = \mathrm{targetDim}$) are "good forms" on $U(Y_0)$ (where $Y_0$ is $X_0$ plus $\varrho$ hyperbolic planes and a line of norm $-N$, with $m = 2\varrho + 2$), projected by `D.e₀` via Green’s character idempotents for `GL_r` labels avoiding $q_2$-th roots of unity and containing a primitive polynomial above each of $p_0, p_1$.

The **iterated seesaw identity** (`D.seesaw_identity`) equates the chain of $m$ lifts `D.lowerChain` applied to a Poincaré series on $Y_0$ (for a ramified source form) with a nonzero constant $c_{\mathrm{ss}}$ (independent of the twist $\vartheta$) times `D.compositeLift`: a finite combination of chains $X_0 \to \dots \to X_m$ restricted to $Y_m \subset X_m$ and scaled by conjugates of $\bar{\pi}_N$.
- **Divisibility (Index bound, Theorem A(b)):** For small non-split primes $p < x_1$, CM theta derivatives give high $p$-adic divisibility (`New/Derivatives`). At **exceptional** inert primes ($p \not\equiv \pm 1 \pmod m$ with $-p^e \in \Phi_a$ for odd $e$, $p^{e-1} < m$), `MarkOperator` and `HeckeEdges` construct a compatible Frobenius cycle so that a scaled Hecke operator is "onto up to colength" (`ColengthDvd`), yielding `exists_colengthDvd_gaugeLe_compositeLift`. Dividing by the rational inverse gain factor $c_B = \prod \ell^{-g_\ell}$ (with $g_\ell = \lfloor \mathrm{gain}_\ell - \mathrm{err}_\ell \rfloor$) trades guaranteed $p$-adic divisibility for smaller archimedean norm!
- **Archimedean size (Theorem A(a)):** `span_short_integralRamified_eq_top` shows that integral ramified source forms whose normalized Poincaré translates `D.normalizedPoincare g φ` have lifts `Θ₁` of squared norm $\le \exp(B)$ (with $B = \mathrm{mainAmount} - m\cdot\mathrm{rem} + f a \log^4 b$) span all of `ramifiedSourceForms`, while `indexLe_normalizedPoincare` bounds the index loss by $2 \cdot \mathrm{errorUnit}$ per translate per source dimension.

#### Step 6 — Spanning: Theorem B (`ShortAndEnough.lean`, `New/Spanning`)
To prevent the short vectors from collapsing into a tiny subspace, `D.enough_forms` proves a Petersson-type second moment over translates in `D.chosenGL` (using equality of multiplicities between $W_j$ and $Y_0$ at split places off $M$, truncated Bessel functions, unfolding, Siegel’s lemma in `SiegelLemma.lean`, and lattice corank counting in `LatticesOfCorank.lean`). It delivers a finite set $t \subset \bar{G}$ of translates with:
- total source-dimension count $\#t \cdot \dim(\mathrm{ramifiedSourceForms}) \le 5\, d_T \log(1 + 2b^2)$, and
- spanning dimension $\dim\bigl(\bigvee_{g \in t} \operatorname{im}(g\mathfrak{p})\bigr) \ge \bigl(1 - \frac{4}{b^2}\bigr)\, d_T$.

#### Step 7 — Lower Bound: Theorem C (`LongForms.lean`, `New/Determinant`, `New/OneLift`, `New/Congruences`)
In a **twisted lattice** (`TwistedLattice`), one vector space maps to inner product spaces indexed by anticyclotomic $m$-fold twists $\xi$: archimedean Gram determinants (`CovolumeLe`) are read *untwisted* ($\xi = 1$), while $p$-adic integrality (`IndexLe`) is tested against *twisted* maps $\Theta_{\xi_\iota}$ for a twist $\xi_\iota$ whose conductor norm is prime to $\ell$ at each isomorphism $\iota : \mathbb{C} \xrightarrow{\sim} \overline{\mathbb{Q}}_\ell$.

> **Intuition Box — Twisted Product Formula (Bost-Slope Balance).**
> For a nonzero algebraic number $\alpha$, the product formula says $\log|\alpha|_\infty + \sum_\ell \log|\alpha|_\ell = 0$. `TwistedLattice.covolume_add_index_nonneg` is the Gram-determinant analogue (citing Bost 2001, Prop. 4.5; Bombieri–Gubler 2006; Gaudron 2006): if the untwisted determinant $Z(1) = \det(\Theta_1^*\Theta_1)$ and the twisted determinants $Z(\xi_\iota)$ have bounded height ratio $Z(1)/Z(\xi_\iota)$, then covolume plus index cannot be smaller than a controlled negative of that height.

Four ingredients feed `D.integral_forms_long`:
1. **Auxiliary forms** (`IsAuxiliaryForm`, `exists_span_isAuxiliaryForm_eq_top`) complete the chosen $n \ge (1 - 4/b^2)d_T$ independent vectors to a full basis of `targetForms`, paying only for the tiny missing fraction $4/b^2$.
2. **Exchange & grid turns** (`New/Determinant/Exchange`, `TwoGridPath.Turn`): Siegel–Weil-type identities (Gan–Qiu–Takeda 2014, Thm. 8.1(ii)) commute lifts and transposed lifts across $m^2$ squares of a two-grid path, expressing `chainDeterminant 1 / chainDeterminant ξ` in terms of single-lift determinants `liftDeterminant ξ j` ($W_j \to V_j$) and partial $L$-value ratios.
3. **Regular families of twists** (`New/Congruences/FitTwistsExist`, `exists_isRegularFamily`): constructs twists $\xi_\iota$ ramified at tame places $Q$ disjoint from $\bar{Q}$ such that (i) inverse ratios of Hecke $L$-values at ramified/main pairs have height $\le x_1$, and (ii) local congruence denominators between true lifts and "false lifts" (orthogonal forms killed by the same Hecke polynomial) are controlled by `Selmer.clearingBound` within `denominatorBudget` $= \mathrm{errorUnit}/(mk)$.
4. **Selmer & $p$-adic Hodge bounds** (`New/Congruences/Selmer`, `New/Congruences/Lifting`, `Lib/PadicHodge/Kisin`): bounds odd cyclotomic classes (noting a weakening of Vandiver’s conjecture in `remark.pdf`, fn. 6) and crystalline extension classes via Kisin modules and Kummer charts (using the Behrend sparsity of $\Phi_b$ to bound low-weight losses). Comparing single-lift volumes with the divisibility cost repays the `idle direction` charges (`heightLe_liftDeterminant_ratio`), giving:
   $$d_T \cdot (\mathrm{mainAmount} - 3 f a \log^4 b) \le n B + 2\delta.$$

#### Step 8 — The Main Inequality (`MainInequality.lean`)
Combining Theorems A, B, and C with Hadamard’s bound `covolumeLe_of_normSqAt_le` on the $n$ independent vectors gives:
$$d_T \cdot (\mathrm{mainAmount} - 3 f a \log^4 b) \le n\bigl(\mathrm{mainAmount} - m\cdot\mathrm{rem} + f a \log^4 b\bigr) + 2 d_T \cdot 10\log(1 + 2b^2) f a \log^3 b.$$
Because `mainAmount ≥ 0` and $n \le d_T$, the term **`mainAmount` cancels between the two sides**, leaving `star_inequality`:
$$m \cdot \mathrm{totalRemainder} \le f a \log^5 b,$$
which feeds directly into Step 3 to establish `eventually_primeRemainder_le_mul_rpow`, `New.grh`, and `riemannHypothesis`.

*(The docstring of `MainInequality.lean` notes the conceptual lineage of bounding prime sums by comparing archimedean size against divisibility: Pritsker 2005 on the Gelfond–Schnirelman method, Granville–Stark 2000, Bombieri 1973, and van Frankenhuijsen 2008.)*

---

## 5. How Mathlib’s `RiemannHypothesis` Matches the Classical Statement

In Lean, proof checkers verify **elaborated kernel terms**, not prose. Therefore, trusting a machine-verified proof requires inspecting the exact definitions of the statement and its dependencies.

In Mathlib at the pinned revision `0df444a360eaa60ab8c11dca51a86af692955474` (`Mathlib/NumberTheory/LSeries/RiemannZeta.lean`, lines 182–186):

```lean
/-- A formal statement of the **Riemann hypothesis** – constructing a term of this type is worth a
million dollars. -/
@[wikidata Q205966]
def RiemannHypothesis : Prop :=
  ∀ (s : ℂ) (_ : riemannZeta s = 0) (_ : ¬∃ n : ℕ, s = -2 * (n + 1)) (_ : s ≠ 1), s.re = 1 / 2
```

Every component corresponds faithfully to the classical statement:
1. **`riemannZeta`** is defined as `hurwitzZetaEven 0`. Mathlib proves in the same file that:
   - `differentiableAt_riemannZeta`: holomorphic on $\mathbb{C} \setminus \{1\}$;
   - `zeta_eq_tsum_one_div_nat_add_one_cpow`: agrees with $\sum_{n=0}^\infty 1/(n+1)^s$ for $\operatorname{Re} s > 1$;
   - `riemannZeta_one_sub` and `completedRiemannZeta_one_sub`: satisfies Riemann’s functional equation $\Lambda(1-s) = \Lambda(s)$;
   - `completedRiemannZeta_residue_one`: $\lim_{s \to 1}(s-1)\Lambda(s) = 1$ (simple pole at $s=1$);
   - `riemannZeta_zero`: $\zeta(0) = -1/2$;
   - `riemannZeta_neg_two_mul_nat_add_one`: $\zeta(-2(n+1)) = 0$ for all $n \in \mathbb{N}$.
2. **Why `s ≠ 1` is included:** Because functions in Lean are total, `riemannZeta` assigns a conventional value at its pole $s = 1$ (inherited from `hurwitzZetaEven 0`), so $s = 1$ must be explicitly excluded—just as $\zeta(1)$ is undefined classically.
3. **Why `¬∃ n : ℕ, s = -2 * (n + 1)` is included:** As $n$ runs over $0, 1, 2, \dots$, `-2 * (n + 1)` runs over the trivial zeros $-2, -4, -6, \dots$. Since $\zeta(0) = -1/2 \neq 0$, excluding this set leaves precisely all nontrivial zeros.
4. **Why `s.re = 1 / 2` matches:** For $s \in \mathbb{C}$, `s.re` is the real part $\operatorname{Re} s \in \mathbb{R}$, and `1 / 2` is the real number $\frac{1}{2}$.

For GRH, `src/Statements.lean` (identical in substance in both the pinned commit and `main`) uses `DirichletCharacter.LFunction`, defined in `Mathlib/NumberTheory/LSeries/DirichletContinuation.lean` (line 61) as `ZMod.LFunction χ s`—explicitly the analytic continuation, **not** `LSeries χ` (which returns `0` for $\operatorname{Re} s \le 1$):

```lean
def DirichletLNonvanishingRightOfHalf : Prop :=
  ∀ (N : ℕ) [NeZero N] (χ : DirichletCharacter ℂ N) (s : ℂ),
    1 / 2 < s.re → (χ ≠ 1 ∨ s ≠ 1) → DirichletCharacter.LFunction χ s ≠ 0

def DirichletLZerosOnLine : Prop :=
  ∀ (N : ℕ) [NeZero N] (χ : DirichletCharacter ℂ N) (s : ℂ),
    0 < s.re → s.re < 1 → DirichletCharacter.LFunction χ s = 0 → s.re = 1 / 2

def PrimitiveDirichletLZerosOnLine : Prop :=
  ∀ (N : ℕ) [NeZero N] (χ : DirichletCharacter ℂ N), χ.IsPrimitive →
    ∀ s : ℂ, 0 < s.re → s.re < 1 → DirichletCharacter.LFunction χ s = 0 → s.re = 1 / 2
```

Notice that in the `main` branch (`leanprover-community/riemann-hypothesis`), a second Comparator harness in `comparator/` also checks the statements against Google DeepMind’s `formal-conjectures` definitions.

And because `kimihiro64/Robin1984` and `AndrewVSutherland/schoenfeld-rh-lean` remove `riemannZeta` from the final theorem types altogether, Sutherland explicitly measured the **elaborated definition-dependency footprint** (`drew/grh/`): `robin_inequality` depends on **2,050** Mathlib/core declarations, `lagarias_inequality` on **1,801**, and `cyclotomic_corrected_ideal_robin` on **7,616** (because it mentions cyclotomic fields, ideals, discriminants, and Dedekind zeta residues).

---

## 6. Independent Kernel and Community Verification Summary

The verification protocol satisfies the four Xena Project criteria cited in the November 21 Lean FRO / Mathlib Initiative joint statement ([xenaproject.wordpress.com, 2026-11-12](https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/)): (1) the statement is vetted in Mathlib; (2) the library compiles cleanly; (3) isolated `Challenge.lean` statements match the proved theorems via independent comparators; (4) inert proof exports are checked by multiple independent kernels, including formally verified checkers (`con-leche` and its Rust port `con-ron`, both proved sound relative to set theory).

### 6.1 Original Release (`alpo.ge` archive / commit `ad608225…`, Lean v4.33.1)

Source archive: `lean.tar.gz` (239,275,554 bytes, SHA-256 `9631b4f020199e580ba86178cb56c6e9b09f690c2369a80dc4334aa93f49c7fc`).
Unpacked proof export (`solution.ndjson`): 61,570,595,788 bytes, SHA-256 `5ea74b912147c5c93cc2b6d70cc727cf908df2f62ac6a20480a3fa02f6be244e` (compressed `.zst`: 7,699,933,588 bytes, SHA-256 `61a8938ad5f5e57397c1c0e3b954916af546d9004ade01c3555744a681b05381`).
Challenge export (`challenge.ndjson`): 350,862,970 bytes, SHA-256 `bd484ac9886a96f26b1d9a7a59ebd45b7a70d102c015d4f31f9302bbdd6ab2b9`.

| Check (from [`math.mit.edu/~drew/grh/`](https://math.mit.edu/~drew/grh/), updated 2026-11-27) | Result | Key Details |
| --- | --- | --- |
| Full compile (175,187 modules, Lean `v4.33.1`, Mathlib `0df444a3`) | **PASS** | 0 errors (2026-11-20 16:43 UTC); 8,322 Mathlib & 378 dep `.olean`s match official cache byte-for-byte. |
| `#print axioms` (`audit.log`) | **PASS** | All 5 theorems use only `[propext, Classical.choice, Quot.sound]`; 15 total axioms in env (all in `Init`). |
| Sandboxed rebuild (`lake build Main`, no network, read-only src) | **PASS** | Export byte-identical (`5ea74b91…`); 175,186/175,187 `.olean`s identical (see benign `LocModel.olean` note in §7). |
| `leanchecker` module replay | **PASS** | 175,187 / 175,187 modules, 0 rejections. |
| `nanoda` (independent Rust kernel) on export | **PASS** | Exit 0, 27 min 42 s on 80 threads. |
| Lean default kernel (`leanchecker --from-export`, v4.36.0) | **PASS** | Exit 0, 48 h 3 min (1 thread, 82.6 GiB); 9 h 8 min tuned. |
| Lean paranoid kernel (`leanchecker-paranoid`, v4.36.0) | **PASS** | Exit 0, 72 h 20 min (1 thread, 98.8 GiB); 10 h 0 min tuned. |
| `Comparator v4.33.0` (`comparator.json`) | **PASS** | "Your solution is okay!", 64 h 8 min (`nanoda` + Lean default). |
| `lake comparator` (v4.36.0) from exports | **PASS** | "Your solution is okay!", 122 h 45 min (`paranoid` + `nanoda` + default). |
| `con-leche` master (`cd2eceab`) & `--compare` (`5dc36dc1`) | **PASS** | 1,468,418 solution & 51,692 challenge decls accepted in `--verified` mode; 3 min 15 s (64 threads); all 5 justified. |
| `con-ron --compare` (`3f22699b`, Rust port) | **PASS** | 1,468,418 solution & 51,692 challenge decls accepted; 7 min 6 s (64 threads); all 5 justified. |
| `lean4lean` (`67f63b0c`, Lean `v4.33.1`) | **PASS** | 175,187 / 175,187 (5 modules needed raised step limit on `decide +kernel`). |
| Combined with `kimihiro64/Robin1984` (`5ce18bf3`) | **PASS** | `robin_inequality`, `lagarias_inequality`, `cyclotomic_corrected_ideal_robin` pass `con-leche`, `con-ron`, `nanoda` (`61,801,392,638` B export, SHA-256 `396f55dc…`). |

*(Also recorded candidly: the older `con-leche` and `con-ron` binaries bundled with Lean `v4.36.0` exited with code `2`—declined, not rejected—because they lacked support for one reflexive inductive type used in the proof; building them from `master` resolved this.)*

### 6.2 Streamlined Edition (`lsernau/grh-lean` at `72fead10…`, Lean v4.35.0)

| Artifact / Check (from [`math.mit.edu/~drew/shortgrh/`](https://math.mit.edu/~drew/shortgrh/), updated 2026-12-24) | Readable (`grh/`) | Compact (`grh-compact/`) |
| --- | --- | --- |
| Source size (`src/*.lean`) | 803 files, 477,124 lines (299,902 code) | 794 files, 112,827 lines (76,149 code) |
| Export size / SHA-256 (unpacked `.ndjson`) | 4,485,867,644 B (`baf221c8…`) | 5,172,274,528 B (`ab7b4223…`) |
| Declarations (`con-leche`/`con-ron`) | 216,571 | 204,583 |
| Sandboxed `lake build` (Nov 25, machine A) | **PASS** (9,852 jobs, 32 min 12 s) | **PASS** (9,843 jobs, 33 min 32 s) |
| `#print axioms` | `[propext, Classical.choice, Quot.sound]` | `[propext, Classical.choice, Quot.sound]` |
| `lake comparator --paranoid` (Nov 25–26, machine B) | **PASS** (4 h 9 min 59 s; `lean4lean` used 332 GB RAM) | **PASS** (2 h 11 min 19 s) |
| **Dec 24, 2026 two-machine clean-rebuild re-run** | **PASS** — identical export SHA-256 (`build-shortgrh` + air-gapped `check-shortgrh`; "`VERDICT: all 15 checks exit 0`") | **PASS** — identical export SHA-256 |
| `schoenfeld-rh-lean` (`0e52d7b1`) end-to-end bound | — | **PASS** (`lake comparator --paranoid`, 9,929 build jobs, 206,292 decls) |

*(Note: on the smaller 128 GB machine A, `lean4lean` was manually terminated on the readable edition due to its 332 GB memory footprint on `New.Variety.tiltTheory`; it passed completely on machine B. The challenge export shared by both editions is 354,827,875 bytes, SHA-256 `20eb99a04b40f6afe1b44931e7ee82b15208542517dc588ace9634acffc41694`.)*

---

## 7. Proved Statements vs. Unresolved Claims, Errata, and Caveats

Under MathDB pilot rules ([`docs/award-process-mathdb.md`](https://github.com/TheJustinSunPrize/awards/blob/main/docs/award-process-mathdb.md)), expositions must clearly distinguish proved statements from unresolved claims and caveats:

1. **No withdrawal or erratum invalidating the proof.** As of 2026-12-25 UTC, none of `alpo.ge/remark.pdf`, the Lean community blog, `drew/grh/`, or `drew/shortgrh/` reports any retraction or flaw in the formal proof.
2. **Author’s own remarks and clarifications in `alpo.ge/remark.pdf`:**
   - *Footnote 2 ("250,000+ pages"):* Alpöge’s remark that he generated a 250,000+-page GRH "book" in which Theorem 1 opened by observing that since $\mathbb{R}$ is totally ordered, $\sigma \neq 1/2$ implies $\sigma > 1/2$ or $\sigma < 1/2$ is manifestly humorous commentary on why dumping raw LLM prose ("slop") is unilluminating—not a serious page-length claim for an irreducible proof.
   - *Footnote 4 (timeline reliability):* Alpöge cautions that parts of his 20-step timeline paraphrase a summary generated by Claude covering higher-rank automorphic forms and $p$-adic Hodge theory he had not yet mastered, adding that *"some of these descriptions"* may need editing *"on reflection"*, and that *"the Lean should suffice to clarify everything."*
   - *Expected simplification:* His prediction that the initial argument *"will be massively simplified, likely immediately"* was borne out within five days by the ~204× source-code reduction in `grh-compact/` (15,531,759 → 76,149 code lines).
3. **Human understanding vs. machine verification.** As Sutherland states on `shortgrh/`, the kernel checks prove that Lean accepts derivations of the five stated theorems from `[propext, Classical.choice, Quot.sound]`, and *"say nothing about whether the argument has been read or understood by a mathematician."* Even for the readable edition (`grh/`), systematic human refereeing and pedagogical simplification into a compact paper remain ongoing community work.
4. **Trust boundary.** Formal verification still relies on (a) the soundness of the checking kernels (mitigated substantially by `con-leche` and `con-ron`, which carry formal soundness proofs relative to set theory), and (b) Mathlib’s definitions of `riemannZeta`, `DirichletCharacter.LFunction`, and `RiemannHypothesis` faithfully capturing their standard mathematical meanings (cross-checked via `Robin1984` and `schoenfeld-rh-lean`).
5. **Scope exclusions.** GRH for Dedekind zeta functions, Hecke $L$-functions, Artin $L$-functions, and general automorphic $L$-functions—as well as the Extended Riemann Hypothesis—are **not** proved in the verified Lean theorems. (`remark.pdf` mentions ERH only as expected *"with more time"*.)
6. **Benign Lean v4.33.1 non-determinism (`LocModel.olean`).** In the original build, one module (`Formalism/LocalToGlobal/SiegelLatticeTheory/CokernelGLCounts/RankPointCounts/LocModel.olean`) differed in 38 bytes between two parallel builds due to a bound-variable name race in an auto-generated equation lemma `BBtop.eq_1` (Lean issue `#15498`, fixed in PR `#15499`, Lean `v4.36.0`). The lemma is not in the proof export, does not affect kernel checking, and disappears with `-j1`.
7. **Catalog version tracking (`JSP-000001`).** `TheJustinSunPrize/awards` currently pins `Deicyde/riemann-hypothesis` at `ad608225ea416789df8583671cebd3abd7eb9cb1` (redirected to `leanprover-community/riemann-hypothesis`). Open issue `#5651` (2026-11-28) proposes adding a reference to the maintained `main` edition (`38dc5337b9244e83d252781133df8c4871f7d0f4` snapshot).

---

## 8. Verified Bibliography

### 8.1 Primary 2026 Proof, Formalization, and Verification Records
1. Levent Alpöge, untitled release announcement (`alpo.ge/remark.pdf`, 2026-11-20), 4 pp., SHA-256 `3fc97784b71ddd44ff8aa0a177e99622a1c61b13cfa843a0989ee4a7a0cfeb8d`. Links `https://alpo.ge/lean.tar.gz.part01`–`part14`.
2. Lean FRO & Mathlib Initiative, *Lean verification of the Riemann Hypothesis*, Lean Community Blog (2026-11-21 13:55 UTC), <https://leanprover-community.github.io/blog/posts/riemann-hypothesis/>.
3. Andrew V. Sutherland (MIT, with Claude Code), *RH Lean proof: verification files* (2026-11-20 to 2026-11-27 17:27 UTC), <https://math.mit.edu/~drew/grh/>.
4. Andrew V. Sutherland (MIT, with Claude Code), *Shorter Lean proof of RH and GRH for Dirichlet L-functions: verification files* (2026-11-25 to 2026-12-24 20:58 UTC), <https://math.mit.edu/~drew/shortgrh/>.
5. Original source mirror (pinned by JSP): `Deicyde/riemann-hypothesis` (now `leanprover-community/riemann-hypothesis`), commit `ad608225ea416789df8583671cebd3abd7eb9cb1` (2026-11-21T02:59:53Z, Lean `v4.33.1`, Mathlib `0df444a360eaa60ab8c11dca51a86af692955474`).
6. Streamlined edition: `lsernau/grh-lean` (Copyright 2026 Anthropic, PBC, Apache-2.0), commit `72fead102f663d5c7a407964a13dc0cf9d977207` (2026-11-25T20:38:07Z, Lean `v4.35.0`, Mathlib `56a00585`).
7. Community-maintained repository: `leanprover-community/riemann-hypothesis`, `main` branch snapshot `cd181234705059a5719c24808d66945e79a23cab` (2026-12-21T18:25:13Z, Lean `v4.38.0-rc2`, Mathlib `3b556f815b813d7d43e156c4ffc2c07abb413ce0`).
8. Mathlib definitions: `Mathlib/NumberTheory/LSeries/RiemannZeta.lean` and `Mathlib/NumberTheory/LSeries/DirichletContinuation.lean` at `0df444a360eaa60ab8c11dca51a86af692955474`; docs at <https://leanprover-community.github.io/mathlib4_docs/Mathlib/NumberTheory/LSeries/RiemannZeta.html>.
9. Independent consequence formalizations: `kimihiro64/Robin1984` (commit `5ce18bf3`, 2026-11-23) and `AndrewVSutherland/schoenfeld-rh-lean` (commit `0e52d7b1`, 2026-11-26), as documented in `drew/grh/` and `drew/shortgrh/`.
10. Kevin Buzzard / Xena Project, *And the proof is checked in Lean* (2026-11-12), <https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/>.

### 8.2 Prize Governance Records
11. The Justin Sun Prize, `problems/catalog-0001-0100.md#JSP-000001`, `problems/mathdb-pilot.md`, `docs/award-process-mathdb.md` (`main` commit `f6ef7124a8569d2549c2614c6cf64e8da9b32d5e`, 2026-11-25T08:37:13Z); PR `#5624` (merged 2026-11-22T04:54:49Z); open correction issue `#5651` (2026-11-28T05:40:50Z); closed Exposition claim issues `#5625` / `#5628` (for `JSP-000007`, confirming MathDB-mediated Exposition workflow).
12. Clay Mathematics Institute, *Riemann Hypothesis*, <https://www.claymath.org/millennium/riemann-hypothesis/>.
13. MathDB problem page (blocked to automated HTTP fetch by Cloudflare challenge; see `SOURCES.md`): <https://mathdb.com/p/315854/riemann-hypothesis>.

### 8.3 Classical and Modern Mathematical Literature (Verified via `REFERENCES.md` and Primary Citations)
14. B. Riemann, *Über die Anzahl der Primzahlen unter einer gegebenen Grösse*, Monatsber. Königl. Preuß. Akad. Wiss. Berlin (1859), 671–680.
15. L. Schoenfeld, *Sharper bounds for the Chebyshev functions $\theta(x)$ and $\psi(x)$. II*, Math. Comp. **30** (1976), 337–360, Theorem 10.
16. G. Robin, *Grandes valeurs de la fonction somme des diviseurs et hypothèse de Riemann*, J. Math. Pures Appl. **63** (1984), 187–213.
17. J. C. Lagarias, *An elementary problem equivalent to the Riemann hypothesis*, Amer. Math. Monthly **109** (2002), 534–543.
18. M. Suzuki, *On variants of Chebyshev’s conjecture*, arXiv:2411.07436 (2024) (cited in `Criterion.lean` §2.4, Prop. 1, p. 11).
19. E. Landau, *Über einen Satz von Tschebyschef* (1905) and H. L. Montgomery & R. C. Vaughan, *Multiplicative Number Theory I: Classical Theory* (2007) (cited in `Criterion.lean` and `Lib/Analytic/PrimeNumberTheorem/Tauberian`).
20. J.-B. Bost, *Algebraic leaves of algebraic foliations over number fields*, Publ. Math. IHÉS **93** (2001), 161–221, §4.1.4, Prop. 4.5 (cited in `TwistedLattice.lean`).
21. E. Bombieri & W. Gubler, *Heights in Diophantine Geometry* (2006), 1.4.3 & Prop. 1.4.4, and É. Gaudron, *Pentes des fibrés vectoriels adéliques sur un corps global* (2006), Def. 4.10 (cited in `Heights.lean`).
22. W. T. Gan, Y. Qiu, & S. Takeda, *The regularized Siegel–Weil formula (the second term identity)*, arXiv:1207.4709v3 (2014), Thm. 8.1(ii) (cited in `New/Determinant/Exchange/TheoremForPartners`).
23. S. Kudla, *Seesaw dual reductive pairs*, Progr. Math. **46** (1984); S. Kudla & S. Rallis, Ann. of Math. **140** (1994); B. Wang Peng Jun, *Global theta lifting and automorphic periods associated to nilpotent orbits* (cited in `SeesawIdentity.lean`).
24. A. Pritsker, *The Gelfond–Schnirelman method in prime number theory* (2005); A. Granville & H. Stark, *ABC implies no Siegel zeros* (2000); E. Bombieri, *Counting points on curves over finite fields*, Sém. Bourbaki 430 (1973); M. van Frankenhuijsen (2008) (cited in `MainInequality.lean`).
25. B. Mazur & K. Rubin, *Diophantine stability* (2018); D. Kriz & A. Nordentoft, *Horizontal $p$-adic $L$-functions* (2023); M. Kisin, *Crystalline representations and $F$-crystals*, Progr. Math. **253** (2006); A. Iovita & A. Marmora (2015); H. Gao & T. Liu (2024); P. Čoupek, E. Gazaki, & A. Marmora (2026) (cited in `INDEX.md` for `New/Congruences`).
26. A. Selberg & S. Chowla, *On Epstein’s zeta-function* (cited in `Lib/CM/ChowlaSelberg`); E. Bombieri & J. Vaaler, *On Siegel’s lemma*, Invent. Math. **73** (1983) (cited in `SiegelLemma.lean`); G. Chenevier & M. Harris, *Construction of automorphic Galois representations, II*, Cambridge J. Math. **1** (2013), 53–73, Thm. 3.2.3.

---

## 9. Authorship and AI Assistance Disclosure

- **Author / Editor:** `@haoruilee` (GitHub).
- **AI Assistance:** This exposition was drafted and cross-checked with AI assistance (Antigravity / LLM agent) strictly grounded in the primary public documents and Lean source files listed in [`SOURCES.md`](SOURCES.md). All theorem names, commit SHAs, file hashes, dates, HTTP checks, and line citations were retrieved directly on 2026-12-25 UTC.
- **No Original Proof Claim:** Neither `@haoruilee` nor the AI assistant claims any authorship of the Riemann Hypothesis proof, the GRH proof, the Lean formalizations, or the independent kernel verifications. All credit for those works belongs to the cited authors and communities.
