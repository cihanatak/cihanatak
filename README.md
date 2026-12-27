[![Cihan Atak, AI Engineer. Living Runtime, memory and verification for AI agents.](./assets/living-runtime.png)](https://github.com/cihanatak/lr-memory)

<p align="center">
  <a href="https://github.com/cihanatak/lr-memory/blob/col-demo/examples/README.md"><strong>Try the COL demo</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/cihanatak/lr-memory">Living Runtime on GitHub</a> &nbsp; · &nbsp;
  <a href="https://cihanatak.com/en">Personal site</a> &nbsp; · &nbsp;
  <a href="https://github.com/cihanatak/lr-memory/blob/col-demo/examples/README.tr.md">Türkçe</a>
</p>

I’m **Cihan Atak**, an AI engineer building [**Living Runtime**](https://github.com/cihanatak/lr-memory) for Claude Code. What should a coding agent remember tomorrow? And what evidence should it have before saying it’s done?

## “All 3 tests passed.” When?

Three tests pass. Then `total >= 50` becomes `total > 50`. The simulated agent repeats the old result. **COL flags the stale claim.** A rerun shows that a customer spending exactly 50 now pays for shipping.

[![A one-character edit invalidates a passing run. COL stops the stale report. After a fix and a fresh run, the same claim passes.](https://raw.githubusercontent.com/cihanatak/lr-memory/028b9c1971ddd0a562d1bcef449378cdd6068ec6/examples/col-demo.gif)](https://github.com/cihanatak/lr-memory/blob/col-demo/examples/README.md)

[**Run it locally**](https://github.com/cihanatak/lr-memory/blob/col-demo/examples/README.md) · [Inspect the script](https://github.com/cihanatak/lr-memory/blob/col-demo/examples/col_demo.py) · [See all three decisions](https://github.com/cihanatak/lr-memory/blob/col-demo/examples/expected-output.txt)

The demo runs real Python tests with **COL 0.3.0** and scripted agent messages. All three decisions matched on Python 3.12 and 3.13. No Claude account or API key required. [Try the same case with LR Memory and Mind](https://github.com/cihanatak/lr-memory/blob/col-demo/examples/checkout.md).

[**157 tests passed in each of six configurations**](https://github.com/cihanatak/lr-memory/actions/runs/52085155232) across Linux, macOS and Windows on 27 December 2026.

## Can the right number tell the wrong story?

One report said 44,492 jobs were waiting. That was the candidate list. The queue held about 5,400. With `/col:refute`, a second model checks a claim against what the session actually recorded.

In a [blind comparison of 16 selected answers](https://github.com/cihanatak/lr-memory/blob/f0143761dabf0c503c53aaaddc2a22b7971e21ad/bench/refute/README.md), model reviewers counted **16 misleading sentences before correction and 7 after**. The count fell in eight answers, rose in two and stayed the same in six. This was a small pilot on my own conversations (p = 0.11). The optional reader uses Claude tokens.

## Three open-source plugins for Claude Code

[![LR Memory recovers context, COL verifies results, and Mind shows agent behavior.](./assets/lr-plugins.png)](https://github.com/cihanatak/lr-memory)

- [**LR Memory**](https://github.com/cihanatak/lr-memory#lr-memory) finds the earlier conversation that explains a decision, a correction or a measurement.
- [**COL**](https://github.com/cihanatak/lr-memory/tree/main/plugins/col) checks claims against files, commits and test output. Did the tests run after the last edit?
- [**Mind**](https://github.com/cihanatak/lr-memory/tree/main/plugins/mind) shows what worked, what failed and what still needs testing on a local dashboard.

<details>
<summary><strong>Try LR Memory in Claude Code</strong></summary>

```text
/plugin marketplace add cihanatak/lr-memory
/plugin install lr-memory@living-runtime
```

[Setup and usage](https://github.com/cihanatak/lr-memory#lr-memory) · [Türkçe](https://github.com/cihanatak/lr-memory/blob/main/README.tr.md)

</details>

## Can a new session recover yesterday’s benchmark?

The baseline was **25.9 ms**. It appeared in an earlier conversation and never made it into the repository. The first version of my retrieval hook returned three long replies and missed the one line the agent needed.

I switched to BM25 ranking and added a regression test. The right conversation came back first. The agent recovered the number and could say where it came from.

[![Five paired runs of one task. Claude Code passed 3 of 20 memory checks with built-in memory and 12 of 20 with LR Memory 0.3.0.](./assets/lr-recall.svg)](https://github.com/cihanatak/lr-memory/blob/main/bench/cross_session/DESIGN.md)

This earlier LR Memory 0.3.0 pilot covered one task on one model. The agent recalled more facts with LR Memory, but still missed the request to keep its answer short. [See the test cases and limitations](https://github.com/cihanatak/lr-memory/blob/main/bench/cross_session/DESIGN.md).

## Work with me

I use Claude Code and Codex to build Python tools, automate workflows and evaluate AI agents. For a **fixed-price pilot**, send me one example input and the result you expect. We’ll agree on the scope and acceptance tests up front. I’ll deliver working code, repeatable tests and setup instructions.

[**Get in touch**](https://cihanatak.com/en) · [Burnmeter](https://github.com/cihanatak/BurnMeter) · [NCVD Tool](https://github.com/cihanatak/Cihan_NCVD_Tool) · [Research](https://cihanatak.com/en/research)
