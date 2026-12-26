[![Living Runtime by Cihan Atak, AI Engineer. LR Memory carries a benchmark result into a fresh Claude Code session.](./living-runtime.svg)](https://github.com/cihanatak/lr-memory)

[**Explore Living Runtime**](https://github.com/cihanatak/lr-memory) · [Benchmark design](https://github.com/cihanatak/lr-memory/blob/main/bench/cross_session/DESIGN.md) · [Portfolio](https://cihanatak.com/en)

I'm **Cihan Atak**, an AI engineer and the creator of **Living Runtime (LR)**. I build tools that help AI coding agents pick up unfinished work, check their claims against actual test results and make failures easier to investigate.

## Living Runtime for Claude Code

A coding agent ran a benchmark yesterday. Today, in a fresh session, it needs to compare the new result with the original. The baseline was never committed. **Can the agent recover the number and say where it came from?**

I built three open-source plugins around problems like this.

| Plugin | What it does |
| --- | --- |
| [**LR Memory**](https://github.com/cihanatak/lr-memory#lr-memory) | Retrieves relevant context from earlier sessions, including the original benchmark value. |
| [**COL**](https://github.com/cihanatak/lr-memory/tree/main/plugins/col) | Checks claims against files, commits and test output. For example, did the tests run after the last edit? |
| [**Mind**](https://github.com/cihanatak/lr-memory/tree/main/plugins/mind) | Shows which behaviors have been measured, which failed and which still lack evidence on a local dashboard. |

### What changed in the test?

In the example above, the agent recovered yesterday's **25.9 ms** baseline and compared it with today's **0.7 ms** result. These are measurements from the example task.

| Five paired runs of one coding task | Memory checks passed | Task checks passed |
| --- | ---: | ---: |
| Claude Code with built-in memory | 3 / 20 | 23 / 25 |
| Claude Code with LR Memory 0.3.0 | **12 / 20** | **25 / 25** |

This was a small pilot on one model with comparable token budgets. The agent recovered facts more reliably, but still missed instructions about response length. [See the test cases, scoring and limitations](https://github.com/cihanatak/lr-memory/blob/main/bench/cross_session/DESIGN.md).

## Working with me

I use Claude Code and Codex to build Python applications, automate repetitive workflows and test AI agents. I start with a concrete failure case and deliver working code, repeatable checks and setup instructions.

- [**Burnmeter**](https://github.com/cihanatak/BurnMeter) estimates Claude Code and Codex usage costs by project, session and model from local logs.
- [**NCVD Tool**](https://github.com/cihanatak/Cihan_NCVD_Tool) compares two numerical methods against simulated nerve data. I also teach biophysics and medical physics.

[Software projects](https://cihanatak.com/en/products) · [Research and publications](https://cihanatak.com/en/research)
