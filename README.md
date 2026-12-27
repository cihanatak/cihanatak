# Cihan Atak <img align="right" src="./assets/cortex.png" width="23%" alt="" />

**AI Engineer · Biophysics Lecturer**

I build tools for AI coding agents and use Python to study how electrical signals travel through nerves.

[**cihanatak.com**](https://cihanatak.com/en) &nbsp;·&nbsp; [Research](https://cihanatak.com/en/research)

### [Living Runtime](https://github.com/cihanatak/lr-memory) for Claude Code

[**LR Memory**](https://github.com/cihanatak/lr-memory/tree/main/plugins/lr-memory) recalls decisions from earlier sessions. [**COL**](https://github.com/cihanatak/lr-memory/tree/main/plugins/col) (Cognitive Operating Loop) checks the agent’s claims against files, commits and test output. [**Mind**](https://github.com/cihanatak/lr-memory/tree/main/plugins/mind) shows what passed, what failed and what still needs testing.

> Three tests pass. Change `>= 50` to `> 50`. Can the agent reuse that result? [**Try the offline demo →**](https://github.com/cihanatak/lr-memory/blob/5bb57867780510dae565cf0f7dfab35f67d3f525/examples/README.md)

<details>
<summary>Demo setup, test results and pilot studies</summary>

**Offline checkout demo**  
The edit removes free shipping for an order of exactly 50. COL flags the stale report, and rerunning the tests exposes the bug. The demo uses real Python tests and scripted replies. With COL 0.3.0, Python 3.12 and 3.13 reproduced [all three decisions](https://github.com/cihanatak/lr-memory/blob/5bb57867780510dae565cf0f7dfab35f67d3f525/examples/expected-output.txt).

[Demo in Turkish](https://github.com/cihanatak/lr-memory/blob/5bb57867780510dae565cf0f7dfab35f67d3f525/examples/README.tr.md) · [LR Memory, COL and Mind together](https://github.com/cihanatak/lr-memory/blob/5bb57867780510dae565cf0f7dfab35f67d3f525/examples/checkout.md) · [Setup](https://github.com/cihanatak/lr-memory#install)

**Repository tests · 27 December 2026**  
[258 tests passed in each of six configurations](https://github.com/cihanatak/lr-memory/actions/runs/52133345035) across Linux, macOS and Windows at [`7184c16`](https://github.com/cihanatak/lr-memory/commit/7184c1667985d54aa92a39cfce201b0d1ebe8967). Plugin versions were COL 0.4.0, LR Memory 0.3.6 and [Mind](https://github.com/cihanatak/lr-memory/tree/main/plugins/mind) 0.1.0.

**Earlier pilot studies**

- [COL · Answer review at `f014376`](https://github.com/cihanatak/lr-memory/blob/f0143761dabf0c503c53aaaddc2a22b7971e21ad/bench/refute/README.md) — A reviewer flagged 16 of 24 answers for correction. In those 16, blinded model judges counted 16 misleading sentences before correction and 7 after, excluding deliberately altered numbers. Counts fell in 8 answers, rose in 2 and stayed the same in 6 (p = 0.11). This pilot covered my own conversations and used one reviewer model. The optional reader uses Claude tokens.
- [LR Memory 0.3.0 · Recall across sessions](https://github.com/cihanatak/lr-memory/blob/f0143761dabf0c503c53aaaddc2a22b7971e21ad/bench/cross_session/DESIGN.md) — Across five paired runs of one task on one model, Claude Code passed 3 of 20 memory checks with built-in memory alone and 12 of 20 with LR Memory. Both missed the request to keep answers short in every run.

</details>

### More projects

- [**BurnMeter**](https://github.com/cihanatak/BurnMeter) tracks usage and estimated costs locally for each Claude Code and Codex chat.
- [**NCVD Tool**](https://github.com/cihanatak/Cihan_NCVD_Tool) uses paired nerve recordings to estimate the distribution of conduction velocities.
