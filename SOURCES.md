# Verified Sources and Integrity Log (`JSP-000001` Exposition)

All public primary sources below were fetched and inspected directly on **2026-12-25 UTC** (approx. `01:20–01:24 UTC`) without bypassing any access control or anti-bot gate. No full Lean repository or Mathlib build cache was cloned locally (root filesystem `/` was 94% used, 59 GiB free).

## 1. Direct HTTP Fetches

| Source URL | HTTP Status | Size (bytes) | SHA-256 of Fetched Artifact | Notes / Date Metadata |
| --- | --- | --- | --- | --- |
| `https://alpo.ge/remark.pdf` | `200` | `245,114` | `3fc97784b71ddd44ff8aa0a177e99622a1c61b13cfa843a0989ee4a7a0cfeb8d` | 4-page PDF; Levent Alpöge’s 2026-11-20 announcement. Read in full. |
| `https://alpo.ge/` | `200` | `11,625` | `a7ee08f4821ec5bfdebbc8860730b497b3e252a49fadc14d0d888c9e38a25276` | Author homepage; checked for retraction/erratum notices (none found). |
| `https://alpo.ge/lean.tar.gz.part01` | `200` (`HEAD`) | — | — | Availability verified via `HEAD` (archive not downloaded). |
| `https://alpo.ge/lean.tar.gz.part14` | `200` (`HEAD`) | — | — | Availability verified via `HEAD` (archive not downloaded). |
| `https://leanprover-community.github.io/blog/posts/riemann-hypothesis/` | `200` | `8,451` | `9d92c082d5e04692ffe48e567bbe8bb032b87f2e3ee19e9f9675d3836296339f` | Joint statement by Lean FRO & Mathlib Initiative, dated `2026-11-21 13:55`. Read in full. |
| `https://math.mit.edu/~drew/grh/` | `200` | `34,119` | `c77830e01e90c059f2b7f7919a328d647720c51db886cd89e3bddfc2110d1d69` | Andrew Sutherland’s verification page for original proof; last updated `2026-11-27 17:27 UTC`. Read in full. |
| `https://math.mit.edu/~drew/grh/audit.log` | `200` | `2,062` | `0a1473fce6eed840011f4a76b1c51558fc6f03edd1e6bd1ee542e6c738d87a62` | `#print axioms` audit (`propext`, `Classical.choice`, `Quot.sound`). Read in full. |
| `https://math.mit.edu/~drew/grh/SHA256SUMS` | `200` | `5,186` | `af523dac0400b6fbb920d376b65d5959fba46c5949fd114bd9d16395bf476be6` | Published checksums for `drew/grh/` artifacts. |
| `https://math.mit.edu/~drew/shortgrh/` | `200` | `49,492` | `73562dcd8a460fb7ebe0870a52f02b1e56531024bb1fb8ff229b7488a04589e1` | Andrew Sutherland’s verification page for `lsernau/grh-lean`; last updated `2026-12-24 20:58 UTC` (includes Dec 24 two-machine re-run & Schoenfeld bound). |
| `https://www.claymath.org/millennium/riemann-hypothesis/` | `200` (`HEAD`) | — | — | Reachability verified. |
| `https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/` | `200` (`HEAD`) | — | — | Reachability verified. |
| `https://leanprover-community.github.io/mathlib4_docs/Mathlib/NumberTheory/LSeries/RiemannZeta.html` | `200` (`HEAD`) | — | — | Reachability verified. |

## 2. Blocked URLs (Not Bypassed)

| URL | HTTP Status | Reason / Header Evidence |
| --- | --- | --- |
| `https://mathdb.com/p/315854/riemann-hypothesis` | `403` | Cloudflare anti-bot challenge (`server: cloudflare`, `cf-mitigated: challenge`, body: `"Just a moment... Enable JavaScript and cookies to continue"`). Not bypassed. |
| `https://mathdb.com/about` | `403` | Same Cloudflare edge block observed on `HEAD`. Not bypassed. |

**Consequence:** The live text of MathDB `#315854` could not be inspected automatically. Submission and any direct verification of MathDB page fields must be completed manually by `@haoruilee` in a regular browser session.

## 3. GitHub API Inspections (Exact Commit SHAs)

### 3.1 `TheJustinSunPrize/awards`
- **Branch `main` SHA:** `f6ef7124a8569d2549c2614c6cf64e8da9b32d5e` (`2026-11-25T08:37:13Z`, *"Move the JSP-000007 Lean formalization to the award register (#5639)"*).
- `problems/catalog-0001-0100.md` — SHA-256 `d87b1e9005119379548a7c31bc4cce04beeeb8198e84b3f58a4323ab214493b4` (`#JSP-000001` inspected in full).
- `docs/award-process-mathdb.md` — SHA-256 `b4119a63b155fbf5e1f02151a8ea626c9cd3b53d821f16b05b466985fd8114d1` (read in full, 248 lines).
- `problems/mathdb-pilot.md` — SHA-256 `bd45ad0b59c2e63c273005966748c577df15cd1e2e0ad59f35fd46ba00c678e8` (`JSP-000001` row verified blank across Solution, Lean, Exposition columns).
- **PR `#5624`** (merged `2026-11-22T04:54:49Z`): recorded `Lean proof: Yes` for `JSP-000001`.
- **Issue `#5651`** (open, created `2026-11-28T05:40:50Z`): `[Correction] JSP-000001: add a source link to the maintained Lean edition` (proposes linking `leanprover-community/riemann-hypothesis` commit `38dc5337b9244e83d252781133df8c4871f7d0f4`).
- **Issues `#5625` & `#5628`** (closed `2026-11-25` & `2026-11-22`, for `JSP-000007`): comments by `@Federico2014` and `@GordonLtron` confirming that independent Exposition claims are handled through MathDB rather than direct GitHub Claim Reward issues.

### 3.2 `Deicyde/riemann-hypothesis` → `leanprover-community/riemann-hypothesis`
Note: GitHub API requests to `repos/Deicyde/riemann-hypothesis` resolve to `full_name: leanprover-community/riemann-hypothesis` (repository created `2026-11-20T14:47:49Z`, Apache-2.0 on current `main`, `pushed_at: 2026-12-22T08:26:17Z`).

**Pinned original commit (cited by JSP catalog):** `ad608225ea416789df8583671cebd3abd7eb9cb1` (`2026-11-21T02:59:53Z`, Dean Cureton, *"narrow main imports and remove dead modules"*, parent `371a1a26d5e17f604428e3a8ce6ce341cf517434`).
- Mathlib rev (`lake-manifest.json`): `0df444a360eaa60ab8c11dca51a86af692955474`
- Recursive tree API reported `truncated: true` at `45,137` entries (`44,873` `.lean` files visible before truncation; full archive contains `175,187` modules per `drew/grh/`).

| File at `ad608225…` | SHA-256 |
| --- | --- |
| `src/Main.lean` | `f7daf90c24b7bf6ed08a3fd819ae5d6782f810e6a5962b5c0bfed4bba9939095` |
| `src/Statements.lean` | `ba93d397b36983e0bcd34c74d992be76d064a3f1a7b8e18ca6c6f9d71771957b` |
| `src/Challenge.lean` | `a3cebbf30be6b9268a0ed413c9bbc256dfa9f4bfa04f1a75f144d135da5e21a5` |
| `src/Supplements/Kernels/MainTheorems.lean` | `1e734200b9b6a6d2a968743bd0c433d614bd6606cf538ac6d4f0ff70044dde53` |
| `lean-toolchain` (`leanprover/lean4:v4.33.1`) | `3aac669c7a910ec2389f4e4f921b605adf6ebf2d1e0c9b9cd0be4d33f3f5db71` |
| `lakefile.toml` | `32af981ad33964a949f3e4d1e188e4afd0f85fecf6bf86e8ed133f00f16727ca` |
| `comparator.json` | `8ea890e6ccda9cf3983ada343af18a41d12542036875a3936e7925ed5b1582ff` |

Also read directly at `ad608225…`: `README.md`, `export-targets.txt`, `src/Formalism/GammaFactorNonvanishing/CritLine.lean`, `src/Development/AutomorphicArithmetic/CharacterBoxes/ClaimStrip.lean`, `src/Development/AutomorphicArithmetic/CharacterBoxes/MainConclusion.lean`, `src/Development/AutomorphicArithmetic/CharacterBoxes/EveryCharacter.lean`, and directory listings of `src/*`.

**Maintained readable edition (`main`):** `cd181234705059a5719c24808d66945e79a23cab` (`2026-12-21T18:25:13Z`, Kim Morrison, PR `#20960`).
- Lean toolchain: `leanprover/lean4:v4.38.0-rc2`
- Mathlib rev (`lake-manifest.json`): `3b556f815b813d7d43e156c4ffc2c07abb413ce0`
- Upstream origin: `lsernau/grh-lean` commit `72fead102f663d5c7a407964a13dc0cf9d977207` (`2026-11-25T20:38:07Z`, Apache-2.0, Lean `v4.35.0`, Mathlib `56a00585`).

| File at `cd181234…` | SHA-256 |
| --- | --- |
| `src/Main.lean` | `e4d325c79161a56f015d4f327000644e1af4ff7a293d138fb069cc34ce0a990e` |
| `src/Statements.lean` | `5dcfb235de403e45f96ca2528a022421d911d1ddc0af3509e4e2d4524fd7fb9f` |
| `GUIDE.md` | `6a85385ed562c60a8b25d9abe9d8f3c5f04b350c658f39e27a977b9f023d76dc` |
| `NOTICE` | `addbc1704aa68328c99cae493118f6f18d8f3b83af8facdb9f150dce81e1a65c` |

Also read directly at `cd181234…`: `README.md`, `INDEX.md` (excerpts), `REFERENCES.md` (excerpts), `ATTRIBUTION.md` (excerpts), `src/New/Main.lean`, `src/New/Reduction/MainInequality.lean`, `src/New/Reduction/OneSidedBound.lean`, `src/New/Reduction/Zeros/Criterion.lean`, `src/New/Reduction/ShortAndEnough.lean`, `src/New/Determinant/Twist/LongForms.lean`, `src/New/Reduction/PrimeSums.lean`, `src/New/Reduction/Lattices/TwistedLattice.lean`.

### 3.3 `leanprover-community/mathlib4`
- Commit `0df444a360eaa60ab8c11dca51a86af692955474`:
  - `Mathlib/NumberTheory/LSeries/RiemannZeta.lean` (262 lines) — SHA-256 `db9f37f08bcce379c502549f604c0e98bf4a39b3a3440606861bbac847f2a1a9`
  - `Mathlib/NumberTheory/LSeries/DirichletContinuation.lean` (397 lines) — `noncomputable def LFunction` at line 61.

## 4. Published Verification Export Hashes (Quoted from Sutherland’s Pages — Not Downloaded Locally)

| Artifact | Unpacked Size | SHA-256 (per `drew/grh/` or `drew/shortgrh/`) |
| --- | --- | --- |
| Original `lean.tar.gz` (14 parts joined) | `239,275,554` B | `9631b4f020199e580ba86178cb56c6e9b09f690c2369a80dc4334aa93f49c7fc` |
| Original `solution.ndjson` | `61,570,595,788` B | `5ea74b912147c5c93cc2b6d70cc727cf908df2f62ac6a20480a3fa02f6be244e` |
| Original `solution.ndjson.zst` | `7,699,933,588` B | `61a8938ad5f5e57397c1c0e3b954916af546d9004ade01c3555744a681b05381` |
| Original `challenge.ndjson` | `350,862,970` B | `bd484ac9886a96f26b1d9a7a59ebd45b7a70d102c015d4f31f9302bbdd6ab2b9` |
| Original + `Robin1984` combined export | `61,801,392,638` B | `396f55dcf8830a7bf0cfa1c9f0e8503f62c08d5c92af5d2a83f286a6b24654a5` |
| ShortGRH `readable-solution.ndjson` | `4,485,867,644` B | `baf221c81749bf4bcbd6cd56238adfb4e8e780c38ef92d6a7ab458d57df36fc1` |
| ShortGRH `compact-solution.ndjson` | `5,172,274,528` B | `ab7b4223b9bd748a1aa68bdb63afb6d6264121fc834aadba7ba3d3796c32115b` |
| ShortGRH `challenge.ndjson` | `354,827,875` B | `20eb99a04b40f6afe1b44931e7ee82b15208542517dc588ace9634acffc41694` |

## 5. Additional Cross-Checks
- Checked via web search (2026-12-25) for any post-November withdrawal/retraction of Alpöge’s proof (none found) and for bibliographic details of Riemann (1859), Robin (1984), and Lagarias (2002).
