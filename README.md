[![Cihan Atak — Scientific computing and AI evaluation. Two simulated nerve signals recorded 4 cm apart.](./signals.svg)](https://cihanatak.com/en)

[**Portfolio**](https://cihanatak.com/en) · [Research & publications](https://cihanatak.com/en/research) · [Software](https://cihanatak.com/en/products)

I teach biophysics and medical physics. I build Python tools for questions I can test against a known answer, from estimating how fast a nerve signal travels to checking what a coding agent remembers between sessions.

## Selected work

### [NCVD Tool](https://github.com/cihanatak/Cihan_NCVD_Tool) · Computational biophysics

How much can two electrical signals tell us about the speeds of individual nerve fibers? I simulate a nerve bundle, estimate its conduction velocity distribution using regularized Fourier deconvolution or nonnegative least squares, and compare the estimate with the simulated distribution.

The traces above show the first 2.5 ms of the [synthetic example](https://github.com/cihanatak/Cihan_NCVD_Tool/tree/main/examples). The second peak arrives later and spreads out as the signal travels another 4 cm.

[Run the simulation](https://github.com/cihanatak/Cihan_NCVD_Tool#usage) · [Inspect the estimator](https://github.com/cihanatak/Cihan_NCVD_Tool/blob/main/src/pnba/ncvd.py) · [Model limitations](https://github.com/cihanatak/Cihan_NCVD_Tool#status-and-limitations)

### [LR Memory](https://github.com/cihanatak/lr-memory) · AI evaluation

I built a memory plugin for Claude Code and designed a test for recall across sessions. In a five-scenario pilot with comparable token budgets, Claude Code passed **12 of 20 checks** with LR Memory and **3 of 20** with its built-in memory alone.

[Read the experiment design](https://github.com/cihanatak/lr-memory/blob/main/bench/cross_session/DESIGN.md) · [Explore the benchmark](https://github.com/cihanatak/lr-memory/tree/main/bench/cross_session)

### [Burnmeter](https://github.com/cihanatak/BurnMeter) · Developer tools

I built a local dashboard that estimates usage costs from Claude Code and Codex session logs. It breaks down activity by project, session and model. The demo uses generated logs so anyone can explore the dashboard without sharing private sessions.

[See the dashboard](https://github.com/cihanatak/BurnMeter#burnmeter) · [Inspect the synthetic data generator](https://github.com/cihanatak/BurnMeter/blob/main/tests/generate_fixture.py)

---

**Tools** &nbsp; Python · NumPy · SciPy · pandas · Matplotlib · MATLAB · SQL · Git · Linux
