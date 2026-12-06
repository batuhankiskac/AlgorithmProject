# AlgorithmProject

![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue) ![License: MIT](https://img.shields.io/badge/license-MIT-green)

> Capacitated Vehicle Routing: Clarke-Wright, memetic Genetic Algorithm and Tabu Search, written from scratch.

This is a team project; team members are credited in [`report.pdf`](report.pdf).

CMP 3005 – Analysis of Algorithms, Fall 2026–27 term project.

**Drones, Deadlines and NP-Hardness: Metaheuristics for a Capacitated Medical Delivery Network**

We solve the Capacitated Vehicle Routing Problem (CVRP) with three algorithms written from scratch in Python:

- **Clarke–Wright savings**: a deterministic constructive baseline, O(n² log n).
- **Memetic Genetic Algorithm**: giant-tour chromosomes with exact Split DP decoding (Prins 2004), soft capacity with an adaptive penalty, OX crossover, inversion mutation, (μ+λ) replacement with duplicate rejection, and granular local search.
- **Tabu Search**: relocate, swap, 2-opt and 2-opt* moves with O(1) delta evaluation, a granular candidate list, an arc-based tabu list with aspiration, an adaptive capacity penalty and ruin-and-recreate diversification.

Instances:

- the CVRPLIB Augerat Set A benchmarks A-n32-k5, A-n45-k6, A-n60-k9 and A-n80-k10;
- our team MediDrone Istanbul instance: n = 100 customers, Bosphorus-crossing penalty P = 150, seed 6936 + 2546 + 6698 + 4959 = 21139;
- three tiny instances whose exact optimum we compute with dynamic programming.

| Deliverable | File |
|---|---|
| Final report | [`report.pdf`](report.pdf) |
| Presentation slides | [`slides.pptx`](slides.pptx) |
| Raw results of all runs (CSV) | [`results/runs.csv`](results/runs.csv) (one row per run: instance, algorithm, seed, cost, gap, runtime, feasibility), [`results/param_study.csv`](results/param_study.csv); summary tables [`results/summary.csv`](results/summary.csv), [`results/stats.csv`](results/stats.csv), [`results/scaling_table.csv`](results/scaling_table.csv) |
| Per-run routes and convergence history | [`results/runs/`](results/runs) (one JSON per run), plus [`results/bosphorus.json`](results/bosphorus.json), [`results/scaling.json`](results/scaling.json), [`results/hardware.json`](results/hardware.json) and the experiment logs |
| Every figure in the report | [`figures/`](figures) |

## Setup

Python 3.11+.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

## Reproducing every result and figure

Run these from the repository root, in this order. The times are for an Apple M-series laptop.

| Step | Command | Output | Time |
|---|---|---|---|
| 1 | `python experiments/make_data.py` | `data/medidrone/medidrone.json` (seed from `team.json`), `data/tiny/*.json` with exact optima, `figures/medidrone_instance.png` | 1 s |
| 2 | `python experiments/run_experiments.py` | `results/runs.csv` and `results/runs/*.json`: 10 seeds × {GA, TS} plus CW on all 8 instances. Resumable. `--quick` gives a 1-minute smoke test | ~25 min |
| 3 | `python experiments/param_study.py` | `results/param_study.csv`: TS tenure, GA mutation rate, memetic ablation | ~6 min |
| 4 | `python experiments/bosphorus.py` | `results/bosphorus.json`: routes with P = 0 vs. P = 150 | ~2 min |
| 5 | `python experiments/scaling.py` | `results/scaling.json`: Task 6 timings, log–log slopes, delta vs. full evaluation | ~5 min |
| 6 | `python experiments/make_figures.py` | `results/summary.csv`, `results/stats.csv`, `results/scaling_table.csv`, every figure in `figures/` | 10 s |

The repository already contains the outputs of our own run, so `python experiments/make_figures.py` alone redraws every figure and table from them. `run_experiments.py` is resumable and skips every run already listed in `results/runs.csv`; to repeat all experiments from scratch, move `results/` away first. The scripts create `results/` and `figures/` if they are missing. The tables in our report were filled from exactly these files.

Tests (parser against the published optimal solutions, checker, exact DP vs. brute force, Split vs. brute force, every delta formula vs. full recomputation, solver feasibility):

```bash
pytest
```

## Code layout

```
src/cvrp/
  instance.py       CVRPLIB/TSPLIB parser (nint rounding), Instance class         [instance parsing]
  generator.py      MediDrone generator (team seed, clusters, Bosphorus metric)  [instance generation]
  solution.py       route/solution cost, Bosphorus crossings, Result type        [representation & evaluation]
  checker.py        independent feasibility checker (recomputes from coordinates) [validation]
  exact.py          exact DP (Held–Karp + set partition) for tiny instances      [ground truth]
  clarke_wright.py  Clarke–Wright savings (+ route-count repair)                 [baseline]
  split.py          Split DP: unlimited O(nL), fleet-limited O(KnL), soft capacity [GA decoder]
  ga.py             memetic GA                                                   [GA]
  moves.py          move definitions, O(1) delta formulas, delta-vs-full benchmark [TS]
  tabu.py           Tabu Search                                                   [TS]
experiments/        scripts for every table and figure (see above)
tests/              pytest suite
data/               benchmark .vrp/.sol files + BKS, team instance, tiny instances
results/            raw results of all runs (CSV), per-run JSON with routes and history, logs
figures/            every plot in the report (generated by make_figures.py)
```

## Team seed

`team.json` holds the last four digits of each member's student ID. The MediDrone seed is their sum, each read as a 4-digit number: 6936 + 2546 + 6698 + 4959 = **21139**.

## Rules we follow

- We use no VRP or metaheuristic solver libraries (OR-Tools routing, VROOM, HGS-CVRP, PyVRP, jMetal). Every algorithm was implemented by us for this project; AI assistance (Claude Code) is declared in Appendix B of the report. Where an implementation follows published pseudocode (Clarke & Wright 1964; Prins 2004; Vidal et al. 2012; Toth & Vigo 2003; Cordeau et al. 2001), the module docstring says so.
- The exact ground truth for the tiny instances comes from our own DP; no ILP solver is needed.
- CVRPLIB distances are rounded to the nearest integer, as CVRPLIB does. `tests/test_core.py` checks that the published optimal solutions evaluate exactly to the BKS.
- Benchmark files come from CVRPLIB (http://vrp.galgos.inf.puc-rio.br), downloaded through public mirrors (VROOM-Project/vroom-scripts, vidalt/CVRPLIB) because the CVRPLIB site was unreachable.

## License

[MIT](LICENSE). Copyright (c) 2026 Batuhan Kıskaç and the CMP 3005 project team.
