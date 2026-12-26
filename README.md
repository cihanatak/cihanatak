[![Cihan Atak, AI Engineer. Living Runtime, memory and verification for AI agents.](./assets/living-runtime.png)](https://github.com/cihanatak/lr-memory)

<p align="center">
  <a href="https://github.com/cihanatak/lr-memory"><strong>Explore Living Runtime</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/cihanatak/lr-memory/blob/main/bench/cross_session/DESIGN.md">Read the benchmark</a> &nbsp; · &nbsp;
  <a href="https://cihanatak.com/en">Portfolio</a>
</p>

I’m **Cihan Atak**, an AI engineer and the creator of **Living Runtime (LR)**. I build tools that help coding agents pick up unfinished work and check their answers against evidence.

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

This pilot covered one task on one model. The agent recalled more facts with LR Memory, but still missed the request to keep its answer short. [See the test cases and limitations](https://github.com/cihanatak/lr-memory/blob/main/bench/cross_session/DESIGN.md).

## Work with me

I use Claude Code and Codex to build Python tools, automate workflows and evaluate AI agents. For a **fixed-price pilot**, send me one example input and the result you expect. We’ll agree on the scope and acceptance tests up front. I’ll deliver working code, repeatable tests and setup instructions.

[**Get in touch**](https://cihanatak.com/en) · [Burnmeter](https://github.com/cihanatak/BurnMeter) · [NCVD Tool](https://github.com/cihanatak/Cihan_NCVD_Tool) · [Research](https://cihanatak.com/en/research)
