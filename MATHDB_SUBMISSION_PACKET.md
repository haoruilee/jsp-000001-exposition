# MathDB Submission Packet — `JSP-000001` (Exposition, 20% Pilot Track)

> **Important Process Notice (Do NOT Open a Direct GitHub Claim Issue):**
> Under [`docs/award-process-mathdb.md`](https://github.com/TheJustinSunPrize/awards/blob/main/docs/award-process-mathdb.md), `JSP-000001` is part of the 50-problem **MathDB cooperation pilot** (rules version `mathdb`). In previous Exposition attempts on `JSP-000007` (issues [`#5625`](https://github.com/TheJustinSunPrize/awards/issues/5625) and [`#5628`](https://github.com/TheJustinSunPrize/awards/issues/5628)), JSP maintainers closed direct GitHub Claim Reward issues because **independent Exposition claims must be reviewed, recommended, and submitted by MathDB** (which notifies the contributor with Cc/Reply-To `thejustinsunprize@hejustinsun.com`).
>
> **Access Block Observed:** Automated HTTP requests to `https://mathdb.com/p/315854/riemann-hypothesis` return `HTTP 403` (`cf-mitigated: challenge`, Cloudflare anti-bot gate). `@haoruilee` must submit manually in a regular browser.

---

## 1. Key Metadata

| Field | Value |
| --- | --- |
| JSP Identifier | `JSP-000001` |
| Problem | Riemann hypothesis ([catalog link](https://github.com/TheJustinSunPrize/awards/blob/main/problems/catalog-0001-0100.md#JSP-000001)) |
| MathDB Problem Page | <https://mathdb.com/p/315854/riemann-hypothesis> (`MathDB #315854`) |
| Category | **Exposition** (20% share; committee decision identifies the first satisfactory exposition) |
| Current Pilot Register Status | Solution: blank · Lean: blank · Exposition: blank (`problems/mathdb-pilot.md` at `f6ef7124…`). Catalog separately records `Lean proof: Yes` (PR `#5624`). |
| Contributor | `@haoruilee` (GitHub) — **Exposition author/editor only** (no Solution or Lean contribution claimed) |
| MathDB Profile | *Enter `@haoruilee`'s live MathDB profile URL after browser login* |
| Immutable Material Link | `https://github.com/haoruilee/jsp-000001-exposition/blob/9aea06479fc734d83189bf11a6f10ba38b526a81/EXPOSITION.md` (Release [`v1.0.0`](https://github.com/haoruilee/jsp-000001-exposition/releases/tag/v1.0.0), `immutable: true`, `published_at: 2026-12-25T01:29:12Z`) |
| Main Document | `EXPOSITION.md` (SHA-256: `e2408c2a238df62a306743099dfd4a4ad7ec2fa6574c320a3dfae9cbbea831f2`) |
| Integrity / Source Log | `SOURCES.md` |
| License | CC BY 4.0 (`LICENSE`), with explicit AI-assistance disclosure |
| Lean Verification Dependency | Recall from `docs/award-process-mathdb.md`: accepted Expositions may be claimed and publicly reviewed before Lean award registration, **but announcement and payment wait for complete Lean verification** (MathDB verification or explicit adoption of external records such as `drew/grh/` / `drew/shortgrh/`). |

---

## 2. Submission Summary — English (Ready to Paste on MathDB)

**Title:** *The Riemann Hypothesis, Prime Numbers, and Levent Alpöge’s Machine-Verified Proof (JSP-000001): A Lean-Aligned Exposition*

**Contributor:** `@haoruilee` (Exposition author/editor; no original mathematical proof or Lean formalization is claimed).

**Summary:**
This publication-grade exposition explains the Riemann Hypothesis (`JSP-000001` / MathDB `#315854`), its control over prime distribution via von Mangoldt’s explicit formula and Schoenfeld/Robin/Lagarias equivalents, and the architecture of Levent Alpöge’s November 20, 2026 machine-verified proof of RH and GRH for Dirichlet $L$-functions (co-developed and formalized with Claude). Every mathematical claim is mapped directly to verified Lean modules across both the JSP-pinned original release (`Deicyde/riemann-hypothesis` → `leanprover-community/riemann-hypothesis` commit `ad608225ea416789df8583671cebd3abd7eb9cb1`, Lean `v4.33.1`, 175,187 modules) and the streamlined November 25 readable edition (`lsernau/grh-lean` commit `72fead102f663d5c7a407964a13dc0cf9d977207` / `leanprover-community/riemann-hypothesis` `main` snapshot `cd181234705059a5719c24808d66945e79a23cab`).

The article includes:
- A Mermaid architectural diagram linking background theories (`src/Lib`), the three core theorems (Theorem A short forms via iterated theta lifts of length $m \asymp \sqrt{x}$, seesaw identity, and CM theta derivatives; Theorem B spanning via second moments and lattice corank counting; Theorem C lower bound via twisted lattices, exchange grid turns, regular anticyclotomic twists, and Selmer/Kisin lifting), `star_inequality`, the one-sided prime-remainder criterion (Landau’s lemma), and the five exported theorems.
- Exact statement correspondence for Mathlib’s `RiemannHypothesis` (`Mathlib/NumberTheory/LSeries/RiemannZeta.lean` at `0df444a3…`) and `DirichletCharacter.LFunction`.
- Full summary of independent kernel verification logs (`drew/grh/` updated 2026-11-27; `drew/shortgrh/` updated 2026-12-24 with the two-machine clean-rebuild re-run and Schoenfeld bound; Lean FRO / Mathlib Initiative joint statement of 2026-11-21; `Robin1984` arithmetic consequences).
- Explicit separation of machine-verified claims from ongoing human peer review, scope exclusions (Dedekind/Hecke/general automorphic $L$-functions and ERH are not checked), Alpöge’s `remark.pdf` caveats (footnotes 2 and 4), the benign Lean `v4.33.1` `LocModel.olean` non-determinism, and full AI-assistance disclosure.

**Immutable version:** [`v1.0.0`](https://github.com/haoruilee/jsp-000001-exposition/releases/tag/v1.0.0) (`immutable: true`, commit `9aea06479fc734d83189bf11a6f10ba38b526a81`, published `2026-12-25T01:29:12Z`) — [`EXPOSITION.md`](https://github.com/haoruilee/jsp-000001-exposition/blob/9aea06479fc734d83189bf11a6f10ba38b526a81/EXPOSITION.md) (SHA-256: `e2408c2a238df62a306743099dfd4a4ad7ec2fa6574c320a3dfae9cbbea831f2`)
**License:** CC BY 4.0 (original expository prose and diagram only; quoted Lean code and referenced works remain under their respective licenses).

---

## 3. 提交摘要 — 简体中文（可直接用于 MathDB / 联系管理员）

**标题：** *黎曼猜想、素数分布与 Levent Alpöge 的机器验证证明（JSP-000001）：与 Lean 源码对齐的阐释文章*

**贡献者：** `@haoruilee`（仅申报 **Exposition 阐释** 类别；不主张任何原始数学证明或 Lean 形式化贡献）。

**摘要：**
本文面向评审委员会与数学读者，系统阐释黎曼猜想（`JSP-000001` / MathDB `#315854`）、其通过 von Mangoldt 显式公式与 Schoenfeld/Robin/Lagarias 等价不等式对素数分布的精确控制，以及 Levent Alpöge（与 Claude 协作）于 2026 年 11 月 20 日发布的 RH 及 Dirichlet $L$-函数广义黎曼猜想（GRH）机器验证证明的整体架构。文中所有模块与定理均直接核对并映射到两套 Lean 源码：JSP 目录锁定的原始发布镜像（`Deicyde/riemann-hypothesis` → `leanprover-community/riemann-hypothesis`，提交 `ad608225ea416789df8583671cebd3abd7eb9cb1`，Lean `v4.33.1`，175,187 个模块）以及 2026 年 11 月 25 日发布的精简可读版（`lsernau/grh-lean` 提交 `72fead102f663d5c7a407964a13dc0cf9d977207` 及社区维护 `main` 分支快照 `cd181234705059a5719c24808d66945e79a23cab`）。

本文主要内容包括：
- 完整的 **Mermaid 架构图**，串联基础库（`src/Lib`）、三大核心定理（定理 A：长度 $m \asymp \sqrt{x}$ 的迭代 theta 提升、seesaw 恒等式与 CM theta 导数；定理 B：二阶矩张成与格余秩计数；定理 C：扭曲格乘积公式、交换网格翻转、正则反分圆扭曲与 Selmer/Kisin 提升）、主不等式 `star_inequality`、单侧素数余项判别准则（Landau 引理）及五个导出主定理。
- 精确对照 **Mathlib 中 `RiemannHypothesis` 与 `DirichletCharacter.LFunction`** 的形式化定义（锁定提交 `0df444a3…`），解释 `s ≠ 1` 与平凡零点排除条件。
- 汇总 **独立内核与社区验证记录**（Lean FRO / Mathlib Initiative 2026-11-21 联合声明、`drew/grh/` 至 2026-11-27、`drew/shortgrh/` 至 2026-12-24 双机净重编复验及 Schoenfeld 显式界、`Robin1984` 算术推论）。
- 严格区分**已获机器验证的陈述**与**尚待说明/超出范围的部分**（未涵盖 Dedekind/Hecke/一般自守 $L$-函数与 ERH；人类专家完整阅读与理解仍在进行中；如实记录 `remark.pdf` 脚注 2 与脚注 4、`LocModel.olean` 的 Lean `v4.33.1` 良性非确定性以及 AI 辅助披露）。

**固定版本链接：** [`v1.0.0`](https://github.com/haoruilee/jsp-000001-exposition/releases/tag/v1.0.0)（`immutable: true`，提交 `9aea06479fc734d83189bf11a6f10ba38b526a81`，发布时间 `2026-12-25T01:29:12Z`）— [`EXPOSITION.md`](https://github.com/haoruilee/jsp-000001-exposition/blob/9aea06479fc734d83189bf11a6f10ba38b526a81/EXPOSITION.md)（SHA-256：`e2408c2a238df62a306743099dfd4a4ad7ec2fa6574c320a3dfae9cbbea831f2`）
**许可协议：** CC BY 4.0（仅覆盖原创阐释文字与图表；引用的 Lean 代码与参考文献保留原许可）。

---

## 4. Manual Pre-Submission Checklist for `@haoruilee`

1. Complete `@haoruilee`'s human editorial review of `EXPOSITION.md`, `SOURCES.md`, and `LICENSE` (release `v1.0.0`, `immutable: true`, is already published at `9aea06479fc734d83189bf11a6f10ba38b526a81`).
2. Confirm with organizers (`thejustinsunprize@hejustinsun.com` / MathDB) whether the pilot is active (repo `problems/mathdb-pilot.json` still shows `rollout.status: "prepared"` with `effective_at: null`).
3. Log in to MathDB and fill `@haoruilee`'s live MathDB profile URL at submission time.
4. In a regular browser, open <https://mathdb.com/p/315854/riemann-hypothesis> (passing Cloudflare interactively), upload/submit the Exposition material using the English/Chinese summary above, and contact the MathDB admin requesting assessment and recommendation for the `JSP-000001` Exposition track (20%).
5. Wait for MathDB’s official review/recommendation and submission to `TheJustinSunPrize/awards` (do **not** open a direct `[Claim Reward]` GitHub issue yourself). Keep private identity/payment details strictly for official email (`@hejustinsun.com` / MathDB official mailbox).
6. Note on Lean gate: remember that JSP’s `docs/award-process-mathdb.md` allows accepted Expositions to enter public review before Lean registration, while announcement and payment wait for confirmed complete Lean verification (MathDB verification or explicit adoption of external records such as `drew/grh/` / `drew/shortgrh/`).
