<a href="https://github.com/cihanatak/lr-memory">
  <picture>
    <source media="(max-width: 680px)" srcset="./assets/lr-brain-small.webp">
    <img src="./assets/lr-brain.webp" width="100%" alt="Cihan Atak, AI engineer. Living Runtime — memory and verification for Claude Code.">
  </picture>
</a>

<p align="center">
  <a href="https://github.com/cihanatak/lr-memory#install"><strong>Install Living Runtime</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/cihanatak/lr-memory/blob/b517d5ba9e5f3d50a2c6a3cbe96d8d5e2498e54e/examples/checkout.md"><strong>Run the demo</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/cihanatak/lr-memory/blob/b517d5ba9e5f3d50a2c6a3cbe96d8d5e2498e54e/examples/checkout.tr.md">Türkçe</a> &nbsp; · &nbsp;
  <a href="https://cihanatak.com/en">cihanatak.com</a> &nbsp; · &nbsp;
  <a href="https://cihanatak.com/en/research">Research</a>
</p>

<a href="https://github.com/cihanatak/lr-memory/blob/b517d5ba9e5f3d50a2c6a3cbe96d8d5e2498e54e/examples/checkout.md">
  <picture>
    <source media="(max-width: 680px)" srcset="./assets/lr-checkout-small.webp">
    <img src="./assets/lr-checkout.webp" width="100%" alt="Scripted checkout demo. Free shipping changes from total &gt;= 50 to total &gt; 50. LR Memory recalls the original rule. COL (Cognitive Operating Loop) blocks a test result from before the edit. Mind shows 3 reports checked and 1 flagged.">
  </picture>
</a>

<details>
<summary><strong>Watch the 22-second replay</strong> · Test results and pilot studies</summary>

### Would you ship this edit?

[**LR Memory**](https://github.com/cihanatak/lr-memory/tree/main/plugins/lr-memory) retrieves the original shipping rule from a previous session. [**COL**](https://github.com/cihanatak/lr-memory/tree/main/plugins/col) (Cognitive Operating Loop) blocks the claim that all three tests passed because the code changed after the run. The rerun exposes the bug at exactly 50. [**Mind**](https://github.com/cihanatak/lr-memory/tree/main/plugins/mind) reads the log and shows one flagged report out of three.

[![After a one-character edit, COL flags the stale test report. The rerun fails at 50. Restoring the rule and rerunning the tests supports the claim.](https://raw.githubusercontent.com/cihanatak/lr-memory/b517d5ba9e5f3d50a2c6a3cbe96d8d5e2498e54e/examples/col-demo.gif)](https://github.com/cihanatak/lr-memory/blob/b517d5ba9e5f3d50a2c6a3cbe96d8d5e2498e54e/examples/README.md)

The offline example uses scripted messages and real Python tests. On 28 December 2026, both examples matched their recorded outputs on Python 3.12 and 3.13 with LR Memory 0.3.6, COL 0.4.1 and Mind 0.1.0. COL reproduced [all three decisions](https://github.com/cihanatak/lr-memory/blob/b517d5ba9e5f3d50a2c6a3cbe96d8d5e2498e54e/examples/expected-output.txt). These three reports illustrate one case and cannot establish an error rate for live agents.

[Full output](https://github.com/cihanatak/lr-memory/blob/b517d5ba9e5f3d50a2c6a3cbe96d8d5e2498e54e/examples/living-runtime-output.txt) · [Python example](https://github.com/cihanatak/lr-memory/blob/b517d5ba9e5f3d50a2c6a3cbe96d8d5e2498e54e/examples/living_runtime.py) · [COL only](https://github.com/cihanatak/lr-memory/blob/b517d5ba9e5f3d50a2c6a3cbe96d8d5e2498e54e/examples/README.md) · [Türkçe](https://github.com/cihanatak/lr-memory/blob/b517d5ba9e5f3d50a2c6a3cbe96d8d5e2498e54e/examples/README.tr.md)

**Repository tests · 28 December 2026**  
[370 tests passed in each of six configurations](https://github.com/cihanatak/lr-memory/actions/runs/52173082393) across Linux, macOS and Windows at [`eb254e2`](https://github.com/cihanatak/lr-memory/commit/eb254e2859a114bdf1dbb124847219ea650e2688). Plugin versions were COL 0.4.1, LR Memory 0.3.6 and [Mind](https://github.com/cihanatak/lr-memory/tree/main/plugins/mind) 0.1.0.

[COL screen check](https://github.com/cihanatak/lr-memory/blob/eb254e2859a114bdf1dbb124847219ea650e2688/plugins/col/README.md#what-was-measured-and-what-was-left-out) · In a replay of 2,783 turns from my own work, mostly browser games, two models reviewed the prompts blind. They judged 4 of 8 warranted with COL 0.4.0 and 6 of 7 with 0.4.1. Those same turns informed the fix. On 40 separate closing messages, the judges agreed on 39 and both versions matched them on 35.

**Earlier pilot studies**

- [COL · Answer review at `f014376`](https://github.com/cihanatak/lr-memory/blob/f0143761dabf0c503c53aaaddc2a22b7971e21ad/bench/refute/README.md) — A reviewer flagged 16 of 24 answers for correction. In those 16, blinded model judges counted 16 misleading sentences before correction and 7 after, excluding deliberately altered numbers. Counts fell in 8 answers, rose in 2 and stayed the same in 6 (p = 0.11). This pilot covered my own conversations and used one reviewer model. The optional reader uses Claude tokens.
- [LR Memory 0.3.0 · Recall across sessions](https://github.com/cihanatak/lr-memory/blob/f0143761dabf0c503c53aaaddc2a22b7971e21ad/bench/cross_session/DESIGN.md) — Across five paired runs of one task on one model, Claude Code passed 3 of 20 memory checks with built-in memory alone and 12 of 20 with LR Memory. Both missed the request to keep answers short in every run.

[![Earlier LR Memory 0.3.0 pilot. On one task with Sonnet 5.5, built-in memory passed 3 of 20 checks versus 12 of 20 with LR Memory across five paired runs.](./assets/lr-recall.svg)](https://github.com/cihanatak/lr-memory/blob/f0143761dabf0c503c53aaaddc2a22b7971e21ad/bench/cross_session/DESIGN.md)

</details>

I teach biophysics and build open-source software for AI and neuroscience.

[**BurnMeter**](https://github.com/cihanatak/BurnMeter) tracks usage and estimated costs locally for each Claude Code and Codex chat.  
[**NCVD Tool**](https://github.com/cihanatak/Cihan_NCVD_Tool) estimates nerve conduction velocity distributions from paired recordings.
