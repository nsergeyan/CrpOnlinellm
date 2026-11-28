# Online container relocation: a Python reproduction

Research project (Data Science and AI, Leiden University). It reproduces, in Python, the
genetic-programming experiments from:

> Đurasević, Đumić & Gil-Gala (2026). *Automated design of relocation rules with genetic
> programming for the online container relocation problem.* Expert Systems with Applications.

The same code also scores relocation rules written by LLMs, with three published frameworks
([EoH](https://github.com/FeiLiu36/EoH), [ReEvo](https://github.com/ai4co/reevo) and
[CALM](https://github.com/whxru/CALM), which also fine-tunes the LLM during the search), so GP
and the LLM methods are compared on exactly the same data, scheme and scorer.

On top of that it has our own LLM framework for this problem (`src/crp/framework/`, design in
`docs/framework_design.md`): the LLM gets CRP knowledge, cheap checks stop weak rules before
they cost a full evaluation, and parents are picked per yard type.

## The problem in short

A yard has stacks of containers. Each container's ID is its retrieval order, and only the top of a
stack can be moved. To retrieve a buried container, the ones above it must be **relocated** to
other stacks. The goal is to minimise relocations. In the **online** variant only the next
`alpha * N` container IDs are known; hidden containers are all treated as "last known ID + 1"
(the *Maximum* strategy).

A relocation rule = a fixed **scheme** (here the *unrestricted* scheme, which may also make
preventive moves) + a **priority function** that scores every candidate stack. GP evolves the
priority function as a formula over six terminals (SH, EMP, AVG, CUR, RI, DIFF).

## Results

Total relocations over the 840 Caserta test instances (lower is better).

**Exact reproductions** (deterministic rules, must match to the unit):

| Check | Paper | Ours |
|---|---|---|
| TLP, any alpha | 36,024 | 36,024 |
| PU1 / PU2, alpha 1.0 | 25,049 / 24,962 | 25,049 / 24,962 |
| PU1 / PU2, alpha 0.5 | 25,116 / 25,027 | 25,116 / 25,027 |
| PU1 / PU2, alpha 0.3 | 25,905 / 25,826 | 25,905 / 25,826 |
| PU1 / PU2, alpha 0.1 | 31,719 / 31,763 | 31,719 / 31,763 |

**GP** (median of 30 runs per alpha; random, so it only needs to come close):

| alpha | Ours | Paper | Our middle 50% of runs |
|---|---|---|---|
| 0.5 | 24,074 | 24,094 | 24,039 - 24,123 |
| 0.3 | 24,768 | 24,733 | 24,730 - 24,790 |
| 0.1 | 28,985 | 28,985 | 28,959 - 29,034 |

The paper's median lies inside our middle 50% for every alpha, and every one of the 90 GP rules
beats the best hand-made rule. Full table: [`results/summary.md`](results/summary.md).

**Our LLM framework** (median test total; 10 runs per alpha for the LLM methods, 30 for GP;
500 evaluations per run unless the row says otherwise):

| Method | alpha 0.5 | alpha 0.3 | alpha 0.1 |
|---|---|---|---|
| Ours, Min-Max start | 24,116 | 24,798 | 29,048 |
| Ours, lowest-stack start | 24,568 | 25,141 | 28,992 |
| Ours, lowest-stack start, no knowledge text | 25,008 | | 29,538 |
| GP | 25,119 | 26,064 | 29,228 |
| GP, 800 evaluations (about 500 different formulas) | 24,764 | 25,744 | 29,152 |
| GP started from Min-Max | 24,664 | 25,259 | 29,286 |
| GP started from Min-Max, 800 evaluations | 24,664 | 25,259 | 29,286 |
| GP started from Min-Max, Min-Max also a terminal | 24,354 | 25,136 | 29,218 |
| GP started from Min-Max, Min-Max also a terminal, 800 evaluations | 24,308 | 25,063 | 29,137 |
| EoH | 24,972 | 25,925 | 29,765 |
| ReEvo | 26,235 | 26,709 | 29,856 |
| CALM | 25,811 | 26,764 | 29,650 |
| LLaMEA | 25,502 | 26,069 | 29,612 |
| Min-Max priority function, no search | 24,664 | 25,259 | 29,286 |
| GP, 51,000 evaluations | 24,074 | 24,768 | 28,985 |

- With CRP knowledge, from either start rule, our framework beats GP (random start), EoH,
  ReEvo, CALM and LLaMEA at the same budget for every alpha (exact Mann-Whitney test, p < 0.05 after
  Holm correction). From the Min-Max start this also holds against GP with 800 evaluations,
  the check for GP counting repeated formulas as evaluations (design note 50), and against GP
  started from Min-Max, at 500 and 800 evaluations: GP ends with the plain Min-Max formula in
  18 to 21 of 30 runs, our framework improves Min-Max in every run (design note 51). It
  also holds, with smaller margins (0.3 to 1.3%), when GP can use the Min-Max score as a
  terminal in every formula (design note 52). From the lowest-stack start our framework does
  not beat the GP versions that have Min-Max at alpha 0.5 and 0.3 (it is worse than the
  strongest of them at alpha 0.5), and its difference from GP with 800 evaluations at alpha
  0.5 is not significant after the correction; at alpha 0.1 it beats all of them. From the
  Min-Max start it ends within 0.2% of GP
  with 102 times the budget: GP-51,000 has the better median for every alpha, significantly so
  only at alpha 0.1 (10 runs against 30, so a small difference can go unnoticed).
- The gain comes from the CRP knowledge. With neither the Min-Max start rule nor the knowledge
  text, the results do not differ significantly from GP or EoH (and are worse than GP with
  800 evaluations at alpha 0.1) and no run beats Min-Max. One
  of the two sources is enough: the text adds nothing significant on top of the Min-Max start.
- Switching off one module (knowledge text, screening and repair, or Pareto selection and
  feedback) changes no test result significantly. Screening and repair give better training
  totals at alpha 0.5; Pareto selection and feedback give no gain.
- Equal evaluations are not equal computing time: a run of ours takes 4 to 5 hours on a GPU, a
  GP run with 51,000 evaluations about 1.7 hours on one processor core.

All tables and tests: [`results/framework_comparison.md`](results/framework_comparison.md);
the LLM baselines: [`results/llm_comparison.md`](results/llm_comparison.md).

## Setup

Python 3.10 or newer, no third-party packages (pytest for the tests only).

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pip install -e ".[dev,llm]"   # only for the LLM experiments
bash frameworks/setup_reevo.sh  # only for the LLM experiments: ReEvo + original EoH (Python 3.11, see frameworks/README.md)
bash frameworks/setup_calm.sh   # only for CALM: GPU libraries on Linux, API mode for the tests on macOS (see frameworks/README.md)
bash frameworks/setup_llamea.sh # only for LLaMEA: its own environment with the pinned package
pytest                      # 135 tests, about 2 minutes (the ReEvo/EoH, CALM and LLaMEA end-to-end tests are skipped until setup)
```

## How to run

| Task | Command | Time |
|---|---|---|
| One GP run, quick test (2,000 evaluations) | `python experiments/run_gp_many.py --alphas 0.5 --runs 1 --quick` | a few minutes |
| One full GP run (51,000 evaluations, one core) | `python experiments/run_gp_many.py --alphas 0.5 --runs 1` | ~1.5 h |
| The paper's 90 runs (30 seeds x 3 alphas, one run per core) | `caffeinate -i python experiments/run_gp_many.py` | ~12 h |
| Results table from the CSV | `python experiments/summarize_results.py` | instant |
| EoH convergence plot (needs `pip install -e ".[plot]"`) | `python experiments/plot_eoh_convergence.py` | instant |
| Regenerate the training set (already done) | `python experiments/make_training_set.py` | instant |
| One LLM run, quick test (30 evaluations) | `python experiments/run_llm.py --method eoh --alpha 0.5 --seed 1 --quick` | ~5-10 min on a laptop |
| One full LLM run (500 evaluations) | `python experiments/run_llm.py --method reevo --alpha 0.5 --seed 1` | ~1-2 h on a laptop |
| All 60 LLM runs (2 methods x 3 alphas x 10 seeds), resumable | `python experiments/run_llm_many.py` | days; meant for the GPU server |
| GP at the LLM budget (500 evaluations, 2 settings x 90 runs) | `python experiments/run_gp_many.py --population 50 --generations 9 --out results/gp_500.csv` (and `--population 100 --generations 4`) | a few minutes |
| One CALM run on ALICE (one A100) | `CALM_DATA=/your/folder sbatch --partition=gpu-short --time=04:00:00 experiments/calm_job.sh 0.5 1` | ~2 h |
| All 30 CALM runs (10 seeds x 3 alphas), at most 4 at a time | `CALM_DATA=/your/folder sbatch --array=0-29%4 --partition=gpu-short,gpu-a100-80g --time=04:00:00 experiments/calm_job.sh` | 1-2 days, depends on the queue |
| CALM rows into `results/llm_full.csv` (after copying `runs/calm/` from ALICE) | `python experiments/calm_result.py collect` | instant |
| CALM's population per round (after copying CALM's logs to `runs/calm/calm_logs/`) | `python experiments/calm_result.py pools` | instant |
| CALM convergence plot (needs `pip install -e ".[plot]"`) | `python experiments/plot_calm_convergence.py` | instant |
| One LLaMEA run on ALICE (one A100) | `CRP_DATA=/your/folder sbatch --partition=gpu-short --time=04:00:00 experiments/llamea_job.sh 0.5 1` | 1.5 to 3 h, of which up to an hour can be the start on a busy disk |
| All 30 LLaMEA runs (10 seeds x 3 alphas), at most 6 at a time | `CRP_DATA=/your/folder sbatch --array=0-29%6 --partition=gpu-a100-80g,gpu-mig-40g --gres=gpu:1 --time=06:00:00 experiments/llamea_job.sh` | about 10 h when the queue is free |
| LLaMEA rows into `results/llm_full.csv` (after copying `runs/llamea/` from ALICE) | `python experiments/run_llamea.py collect` | instant |
| One test run of EoH with our prior knowledge on ALICE (30 evaluations) | `CRP_DATA=/your/folder sbatch --partition=gpu-short --time=01:00:00 experiments/eoh_job.sh 0.5 1 --quick` | not measured yet |
| All 30 runs of EoH with our prior knowledge (10 seeds x 3 alphas), at most 6 at a time | `CRP_DATA=/your/folder sbatch --array=0-29%6 --partition=gpu-a100-80g,gpu-mig-40g --gres=gpu:1 --time=06:00:00 experiments/eoh_job.sh` | not measured yet |
| GP with 800 evaluations, the check with about 500 different formulas (90 runs) | `python experiments/run_gp_many.py --population 50 --generations 15 --out results/gp_800.csv` | ~10 min |
| GP started from Min-Max, 500 evaluations (90 runs) | `python experiments/run_gp_many.py --population 50 --generations 9 --start minmax --out results/gp_500_minmax.csv` | ~5 min |
| GP started from Min-Max, 800 evaluations (90 runs) | `python experiments/run_gp_many.py --population 50 --generations 15 --start minmax --out results/gp_800_minmax.csv` | ~5 min |
| GP-51,000 started from Min-Max (90 runs, on ALICE, 32 runs at a time) | `sbatch --partition=cpu-zen4,cpu-skylake --cpus-per-task=32 --mem=32G --time=24:00:00 --job-name=gp51k-minmax --output=runs/gp51k_minmax_%j.out --wrap ".venv/bin/python experiments/run_gp_many.py --start minmax --workers 32"` | 9.7 h on cpu-zen4 |
| GP with Min-Max also as a terminal, 500 and 800 evaluations (90 runs each) | the two commands above with `--start minmax_terminal` and `--out results/gp_500_minmax_terminal.csv` (or `gp_800_minmax_terminal.csv`) | ~5 to 8 min each |
| LLM methods vs GP: tables and tests (`results/llm_comparison.md`) | `python experiments/compare_methods.py` | instant |
| One run of our framework (needs Ollama with `qwen3:14b-nothink`) | `python experiments/run_framework.py run --alpha 0.5 --seed 1` (add `--seed-rule lowest` or `--off pareto,feedback` for the other versions) | not measured yet |
| Our framework's rows into `results/llm_full.csv` | `python experiments/run_framework.py collect` | instant |
| Our framework vs GP, the LLM methods and Min-Max: tables and tests (`results/framework_comparison.md`) | `python experiments/compare_framework.py` | ~30 s |
| Our framework's convergence plots, vs the LLM methods and for the ablations (needs `pip install -e ".[plot]"`) | `python experiments/plot_framework_convergence.py` | ~20 s |
| Ollama + Qwen3-14B (thinking off) + `.venv` on ALICE, once, on the login node | `CRP_DATA=/your/folder bash frameworks/setup_ollama.sh` | ~30 min (11 GB download) |
| One run of our framework on ALICE (one A100) | `CRP_DATA=/your/folder sbatch --partition=gpu-short --time=04:00:00 experiments/framework_job.sh 0.5 1` | 4 to 6 h (12 to 14 h with `--off pareto,feedback`; use a partition with a longer limit) |
| All 140 runs of our framework (main + ablations), at most 6 at a time; done runs are skipped | `CRP_DATA=/your/folder sbatch --array=0-139%6 --partition=gpu-a100-80g,gpu-mig-40g --gres=gpu:1 --time=24:00:00 experiments/framework_job.sh` | days, depends on the queue |
| The 40 runs of the knowledge-text check (decision 56) | `CRP_DATA=/your/folder sbatch --array=140-179%10 --partition=gpu-a100-80g,gpu-mig-40g --gres=gpu:1 --time=08:00:00 --exclude=node863,node865 experiments/framework_job.sh` | about a day, depends on the queue |
| One short test run with lessons on ALICE (100 evaluations, F = 4; run number 99 is not in the plan, and `collect` skips a run with a smaller budget) | `CRP_DATA=/your/folder sbatch --partition=gpu-short --time=02:00:00 experiments/framework_job.sh 0.5 99 --lessons-every 4 --budget 84000` | not measured yet |
| The 90 runs with lessons (decision 57), at most 10 at a time | `CRP_DATA=/your/folder sbatch --array=180-269%10 --partition=gpu-a100-80g,gpu-mig-40g --gres=gpu:1 --time=24:00:00 --exclude=node863,node865,node867 experiments/framework_job.sh` | 2 to 3 days, depends on the queue |
| The list of those 140 runs, and which are done | `python experiments/run_framework.py plan` | instant |
| Speed and rule quality with 1, 2, 4, 8 LLM requests at once (ALICE, one GPU) | `CRP_DATA=/your/folder sbatch --partition=gpu-mig-40g --gres=gpu:1 --time=01:00:00 experiments/bench_parallel_job.sh` | ~30 min |

Full runs go to `results/gp_full.csv`, quick ones to `results/gp_quick.csv`. LLM runs go to
`results/llm_full.csv` (quick: `llm_quick.csv`), every scored rule of a run to
`results/llm_runs_full/<method>_a<alpha>_s<seed>.jsonl` (our framework: `.jsonl.gz`), and the frameworks' own output
(prompts and answers) to `runs/`. LLM runs need Ollama with `qwen3:14b-nothink` and the ReEvo setup. The batch script skips
runs that are already in the CSV, so an interrupted batch continues where it stopped.

## How it works

```
data/training (840 yards, seed 2026)
        │
        ▼
GP (port of the ECF 1.4.2 library the authors used)          src/crp/gp/
  population 1,000, steady-state tournament of 3, 51,000 evaluations
        │ fitness of a formula = total relocations on the training set
        ▼
formula ──compile──► priority function ──► unrestricted scheme ──► yard + look-ahead window
                                            src/crp/schemes.py      src/crp/yard.py
        │
        ▼ best formula, evaluated once
data/caserta_840 (840 test yards) ──► results/gp_full.csv
```

## Project layout

| Path | What it contains |
|---|---|
| `src/crp/instance.py` | `Instance` (starting layout), Caserta loader, training-set generator |
| `src/crp/yard.py` | `Yard`: stacks, `relocate`, `retrieve`, look-ahead window (`value`) |
| `src/crp/terminals.py` | the six terminals for one candidate stack |
| `src/crp/schemes.py` | unrestricted scheme: readable reference + a fast version that GP uses |
| `src/crp/pu.py` | PU1 and PU2, the paper's hand-made baselines |
| `src/crp/gp/` | GP: `tree`, `crossover` (5), `mutation` (7), `algorithm` (the loop), `expression` (parse and compile formulas), `fitness` (with a cache), `experiment` (runs and CSV) |
| `src/crp/llm/` | LLM part: `evaluate` (scores LLM-written code, same scheme as GP), `prompts` (texts shared by EoH and ReEvo), `experiment` (one run, the result row shared by EoH, ReEvo, CALM and LLaMEA, CSV), `llamea_baseline` (LLaMEA's settings, prompts and evaluation function) |
| `src/crp/framework/` | our LLM framework (design: `docs/framework_design.md`): `settings` (switches), `knowledge` (CRP text, seeds), `scoring` (yards with a time limit), `population` (Pareto selection), `prompts`, `llm` (Ollama client), `loop` |
| `frameworks/` | ReEvo + original EoH setup (`setup_reevo.sh`), CALM setup (`setup_calm.sh`), LLaMEA setup (`setup_llamea.sh`), and our plug-in files; see `frameworks/README.md` |
| `src/crp/paper.py` | every paper number we reproduce |
| `src/crp/paths.py` | data and results folders |
| `experiments/` | scripts listed under "How to run" |
| `tests/` | unit tests plus "matches the paper" tests |
| `data/caserta_840/` | the 840 public Caserta test instances |
| `data/training/` | our 840 training instances (same 21 classes, seed 2026) |
| `results/` | `gp_full.csv` (90 runs), `summary.md`, overnight log |
| `docs/paper_vs_code.md` | 18 places where paper and code differ, and which we followed |
| `cpp_reference/` | filtered copy of the authors' C++ code; `FILE_MAP.md` maps it to Python |

## Design notes

- **Exactness first.** Details that change the numbers (tie-breaking, rounding, hidden values,
  even a C++ `=` that should probably be `!=`) are copied from the authors' code and listed in
  `docs/paper_vs_code.md`.
- **Reference and fast path.** `solve_unrestricted` + `evaluate` are written to be read;
  `solve_unrestricted_fast` + `compile_formula` give identical results about 4x faster. A test pins
  28 totals from the reference path and compares both paths move by move.
- **Fair comparison by design.** A priority function only receives the six terminals, never the raw
  yard, so it cannot see hidden container IDs. LLM-written functions use the same interface,
  scorer, training set and test set as GP.

### LLM phase: decisions

1. Compare EoH and ReEvo with GP and PU1/PU2, using the published frameworks rather than a
   self-written LLM loop, so the results concern established methods.
2. A rule that crashes or returns a non-number, NaN or inf fails as a whole, checked before the
   scheme uses the score; otherwise NaN would silently send the container to the last stack.
3. Both methods score code through `crp.llm.evaluate`, in exactly the same way.
4. One shared prompt file, `src/crp/llm/prompts.py`, so both methods get identical texts; the AVG
   description matches the code (unknown containers count as last known ID + 1).
5. The authors' original framework code, unchanged, at a pinned commit, installed by
   `frameworks/setup_reevo.sh` in its own Python 3.11 environment.
6. EoH is the original paper version, using the copy bundled with ReEvo, so both methods share
   the LLM client, scorer and prompt files. The newer EoH v0.2 was tried and removed.
7. Qwen3-14B with thinking off; 500 evaluations x 10 runs per method per alpha.
8. Thinking is off via Qwen3's official non-thinking chat template (empty think block), built
   into the model server with `frameworks/make_nothink_model.py`, the same for both methods.
   A `/no_think` in the prompt does not work with Ollama, which appends its own switch after it.
9. The shared prompt asks for a variable `priority` and `return priority`, because the original
   EoH replaces the last line of the code with `return priority`.
10. A run counts exactly 500 evaluations itself: `eval.py` logs every scored rule in order, and the
    run's result is the best of the first 500. Both frameworks overshoot their own budget, so this
    gives both methods exactly the same number of evaluations. The frameworks get 10% extra budget,
    because an LLM answer without code uses up their budget but never reaches our scorer.
11. Framework defaults from the ReEvo paper: population 10, ReEvo starts from 30 rules. With very
    few starting rules ReEvo can stop early, because it needs two valid rules to pick parents.
12. `seed` is only a run number: neither framework takes a random seed, and the LLM's own
    randomness dominates anyway.
13. The batch runs one run at a time, seed by seed (seed 1 of every method and alpha first), so a
    stopped batch stays balanced. Parallel runs would need one ReEvo copy each, because a run
    writes the current rule to ReEvo's `gpt.py`.
14. Every rule is scored with a fixed random seed (Python's `random` and numpy's), because the LLM
    sometimes adds random noise to break ties; the same rule then always gives the same total.
    Randomness from other sources (e.g. the clock) is not covered.
15. The main experiment gives the LLM no CRP heuristic knowledge, close to the original EoH and
    ReEvo setups, so improvements can be attributed to the framework and not to our hints. A very
    short CRP hint is planned as a separate ablation experiment.
16. The EoH convergence plot (`results/eoh_convergence.png`) shows the median and IQR over the 10
    runs of the population's best and mean training total, plus the % of valid new rules, per
    generation. It is rebuilt from the committed rule logs: EoH keeps the 10 best distinct totals,
    so its population after generation g is the 10 best among the first 20 + 40*g rules, which
    matches EoH's own saved populations for all 30 runs. Failed rules get `inf` in ReEvo's EoH
    adapter instead of the original `None`, which EoH's population step does not filter out; this
    never mattered, because every saved population holds 10 valid rules.

### Simplification

17. Only the Maximum hidden strategy is implemented, because every scenario uses it; the C++
    Ignore strategy was removed, which changes no Maximum result.
18. The readable reference path (`solve_unrestricted`, `terminals.py`, `evaluate`) is kept next
    to the fast path: it is the version to read, and the tests compare both move by move.

### GP at the LLM budget

19. GP is also run with 500 evaluations, the LLM methods' budget, with population 50 x 9
    generations and 100 x 4; both are reported. Only the number of evaluations is matched to
    EoH, not its population or generations. The 51,000-evaluation runs stay as the full-budget
    reference.

### CALM: decisions

20. CALM (ICLR 2026) is the fine-tuning method: an EoH-like search whose LLM is trained during
    the search with reinforcement learning (GRPO) on a LoRA adapter (about 1% of the weights).
    It is compared with EoH, the strongest published framework known to us.
21. The paper version of CALM (commit `ecb3cad`, "Release CALM"), unchanged. A later rewrite
    (June 2026) adds features the paper does not describe and switches the collapse off by default.
22. The same model as EoH: Qwen3-14B with thinking off through the official non-thinking
    template (empty think block), here set in the model's chat template. It is loaded as
    Unsloth's 4-bit version (bnb nf4) instead of Ollama's Q4_K_M, because training needs a format
    Unsloth can fine-tune: the same model, slightly different compression.
23. CALM's pinned libraries cannot load Qwen3, so the oldest versions that can are used
    (transformers 4.51.3, vLLM 0.8.5.post1, Unsloth 2025.5.9); trl stays at CALM's 0.15.1.
    Libraries that Unsloth patches are pinned to its release month (accelerate 1.7.0, peft
    0.15.2, bitsandbytes 0.45.5, datasets 3.6.0), because newer ones crash. Ray 2.46.0, grpcio
    1.70.0 and aiohttp 3.11.12 keep Ray's helper processes working. Python needs its header files
    (a uv-installed Python has them), because Triton compiles a small C helper on the GPU node.
    All of this is in `frameworks/setup_calm.sh`.
24. CALM's settings are the paper's defaults: population 10, 4 answers per prompt, learning rate
    5e-5, collapse chance 0.0005 per stuck round, and C = 25 (collapse after 25 rounds without a
    new best), the value the paper reports. The paper's code uses rounds / 20 instead, which would
    be 7 in our shorter runs; the paper's own ablation shows that collapsing too early hurts.
25. The same seed rule, problem description, scorer and `math`/`np` as EoH and ReEvo: CALM's
    problem file scores with `crp.llm.evaluate`, and `run_crp.py` gives the LLM's code `math` and
    `np`, as `compile_rule` does. CALM's own choices stay: it takes the one function in an answer
    whatever its name, and it rejects rules whose code contains "random" (EoH accepted them,
    scored with a fixed seed).
26. The budget works as in decision 10: the best of the first 500 scored rules. CALM has no hook
    like `eval.py`, so `run_crp.py` wraps CALM's `evaluate_code` to log every scored rule and
    stops CALM once 500 are logged. A rule counts once it reaches the scorer; CALM drops answers
    without an idea, a code block or exactly one function before that, which in the pilot was
    under 1% of answers (at most 4 of 504). The seed rule is not counted, as in EoH.
27. CALM's Ray starts one worker per CPU core, which hit the thread limit of a shared server and
    froze. `calm_job.sh` therefore starts an 8-worker Ray per job (its own port and temp folder),
    which CALM then uses. The number of workers changes only the speed, not the scores.
28. CALM runs on ALICE (Leiden's cluster) through Slurm, on one A100 80 GB per run: the 14B
    model with training needs about 22 GB, too much for the shared 24 GB GPUs. One run takes
    about 2 hours. The 30 runs run as one job array, at most 4 at a time. Each job writes its own
    result row, and `calm_result.py collect` merges them into `results/llm_full.csv` with the same
    `result_row` as EoH and ReEvo.
29. `seed` is only a run number, as in decision 12: CALM's paper version takes no random seed.
30. CALM's paper version calls a missing `save_trace` after every round; it prints the error and
    continues. Because of this, the fine-tuned LoRA weights are not saved. The results do not
    depend on it.
31. A run whose selected rule fails on the test set keeps that failure: the rule is chosen on
    the training set only, and the test set is used once, to score it. (Choosing another rule
    because it works on the test set would use the test set for selection.) In the comparisons
    such a run counts as the worst result, which can only make its method look worse. This
    happened once: CALM's best rule at alpha 0.1, seed 1 (29,279 on training) divides by zero on
    2 of the 840 test yards (data10-10-24 and data10-10-38), in a situation that never occurs in
    the training yards.
32. The CALM convergence plot (`results/calm_convergence.png`) has the same layout as the EoH plot:
    the median and IQR over the 10 runs of the population's best and mean training total, and
    the % of scored rules that ran without error. CALM's population cannot be rebuilt from the
    rule log, because a collapse empties it, so it comes from CALM's own log, which prints the
    whole pool after every round; `calm_result.py pools` keeps the 10 best totals per round
    (the rules CALM picks parents from) in `results/llm_runs_full/calm_*.pool.jsonl`. One round
    scores up to 4 rules, so round r is drawn at 4*r evaluations.
33. `results/llm_comparison.md` compares the methods on the test totals with two-sided exact
    Mann-Whitney U tests (the exact distribution of the rank sum, valid for small samples and
    ties; written out in `compare_methods.py`, so no extra library is needed) and the effect size
    A12, the chance that a run of one method beats a run of the other. The research question is
    CALM against each other method; those p-values are Holm-corrected, because several tests make
    a chance "significant" result more likely. CALM vs EoH is the main comparison. The other pairs
    are context, uncorrected. With 10 LLM runs per alpha, differences of a few hundred relocations
    are often not significant; A12 shows the direction anyway.
34. Limitations of the CALM comparison, none of which changes the main result (CALM did not beat
    EoH): (a) CALM's sampler (vLLM) has a fixed seed, so all CALM runs start with the same first
    4 to 9 rules before they diverge; (b) CALM samples at temperature 0.9 (TRL's default, kept by
    CALM's paper code), EoH and ReEvo at 1.0, which may add to CALM's repeats; (c) ReEvo spends 1
    of its 500 evaluations on the seed rule, EoH and CALM do not; (d) CALM uses a different 4-bit
    format of the same model (decision 22); (e) 10 runs per LLM method detect large differences
    only. All 90 LLM result rows were recomputed from their rule logs with the scorer and match.

### Our framework: decisions

The design and the reason for each part are in `docs/framework_design.md`.

35. The budget is counted in yard simulations: 420,000 per run, the same as 500 full evaluations
    of 840 yards (GP-500, EoH, ReEvo, CALM). A cheaper screening step lets the framework try more
    rules within that budget; the LLM calls are reported separately, so the extra calls are
    visible. Each yard is simulated at most once per rule (the quick test reuses the crash
    test's yards, the full evaluation the quick test's), so a full evaluation costs exactly 840.
    The seed's evaluation is counted. A step that does not fit in the budget is not started.
36. Rules are scored one yard at a time in a worker process with a 60-second limit, the limit of
    EoH and ReEvo. The random seed is fixed per yard, so a yard's result never depends on the
    other yards scored with it. For a deterministic rule this gives the same total as the
    shared scorer; a rule that uses random numbers can differ slightly from it.
37. The quick test lets a rule through only if its total on the 84 yards beats the worst rule of
    the population on the same 84 yards, i.e. only if it could enter the population.
38. Duplicates: code that is identical apart from comments, docstrings and spacing is rejected
    for free; a rule whose results on the 84 yards are identical to an earlier rule's is
    rejected after the quick test. If 100 proposals in a row cost nothing (only repeats), the
    run stops as "stalled", since the LLM is no longer producing anything new.
39. The LLM is Qwen3-14B through Ollama, with the same model file, 4-bit format, temperature 1.0
    and thinking-off setting as EoH and ReEvo, so against EoH only the method differs.
40. Every component has a switch (`src/crp/framework/settings.py`), so each ablation runs the same
    code with one setting changed. The method name in the results says what differs from the
    full framework, e.g. `ours-lowest` or `ours-no_pareto`.
41. On ALICE the framework uses the same Ollama version as the laptop (0.34.4) and the same
    Qwen3-14B with the thinking-off template (`frameworks/setup_ollama.sh`). Each Slurm job starts
    its own model server on its own port, so two jobs on one node never share one.
42. Changed after two pilot runs at alpha 0.5 (training data only; the pilot runs are not
    results): explore gets 10% of the steps instead of 25% (about 700 explore calls, no new
    best rule; all came from refine and merge), and the prompt says the function cannot see the
    yard size (the LLM invented yard-size constants). A stricter quick test was replayed on the
    pilot logs and rejected: it saved budget but blocked some of the later best rules.
    Correction to the prompt sentence: it overstates what the rule cannot see. SH + EMP is the
    stack's maximum height, so a rule can work out the number of tiers (not the number of
    stacks), and the constants the LLM wrote (e.g. `max_height = 10`, `if SH > 8`) act as
    thresholds that only apply in tall yards. The sentence also had no measurable effect: 38 to
    42% of the rules in two of the first three main runs at alpha 0.5 still use such constants
    (5% in the third), about as in the pilot (38 to 39%). It was kept for all 120 runs, so they
    all get the same prompt.
43. The LLM can write several rules at the same time (`batch_size`): Ollama answers up to 8
    requests together on one GPU (`OLLAMA_NUM_PARALLEL=8`, with 16,384 tokens of context each,
    about 3 times our longest prompt plus answer; Ollama's default of 32,768 times 8 does not fit
    on a 40 GB GPU). Measured with `experiments/bench_parallel.py` on a MIG A100, 48 answers per
    level: 8 at a time is 3.4 times faster, with the same share of valid rules (47 of 48) and no
    difference in their totals on the 84 quick-test yards (exact Mann-Whitney p = 0.55, A12 =
    0.53). The rules of a batch are all written from the archive as it is when the batch starts,
    and are then checked and scored one after another. Agreed with Wei: batches of 8 (the
    default) for all main and ablation runs, after a check with 3 full runs with 8 and 3 with 1
    (method name `ours-batch1`) at alpha 0.5 from the Min-Max seed, all with the full budget.
    Training totals: 23,785 / 23,696 / 23,680 with 8 (median 23,696), 23,795 / 23,635 / 23,572
    with 1 (median 23,635); test medians 24,087 and 24,190. The training medians differ by 0.26%,
    less than the spread between runs of one setting, and the test medians the other way round,
    so there is no consistent difference; with 3 runs per setting a small one cannot be ruled
    out. Batches of 8 were 4.5 times faster (3.1 to 5.7 h vs 15.3 to 20.2 h on MIG A100s) and
    made fewer LLM calls (1,036 to 1,708 vs 2,046 to 2,368): more of their rules passed the quick
    test, so more of the budget went to full evaluations (376 to 446 vs 306 to 346).
44. The experiment agreed with Wei is listed once, in `EXPERIMENT` in `experiments/run_framework.py`:
    the main runs from the Min-Max and the lowest-stack seed at alphas 0.5, 0.3 and 0.1, then one
    ablation per module at alphas 0.5 and 0.1 (no knowledge text, from the Min-Max seed; no
    crash test, duplicate filter and quick test; no Pareto selection and rich feedback), 10 runs
    each, 120 runs. A job-array task runs one of them and skips it if its result exists, so the
    3 batch-8 check runs count as main runs 1 to 3 at alpha 0.5 (agreed with Wei) and a restarted
    array never runs anything twice. `collect` only takes full-budget runs.
45. A sixth group was added after the first results (agreed with Wei): the lowest-stack seed
    without the knowledge text, at alphas 0.5 and 0.1, 10 runs each (runs 120 to 139 of the
    plan, 140 runs in total). The knowledge text describes the Min-Max idea, and in the runs
    from the lowest-stack seed the LLM wrote Min-Max logic from the first rules on, so those runs
    are without the Min-Max seed but not without CRP knowledge. The new group has neither, like
    EoH, ReEvo and CALM, and shows what the other parts (screening and repair, Pareto selection
    and feedback) do on their own. Its 20 runs were submitted as single jobs next to the running
    array, with the same code.
46. The logs of our framework's runs are stored compressed (`.jsonl.gz`). A run logs about
    1,400 proposed rules, each with its code and its totals per yard type, which is 481 MB for
    the 143 runs and 48 MB compressed. Python reads the files directly with `gzip.open`. The
    logs of EoH, ReEvo and CALM are much smaller and stay as they are.
47. All 140 runs finished with the full budget. One run (lowest-stack start, no knowledge
    text, alpha 0.1, run 5) stopped with an error before it had a result: the LLM server did
    not answer within 10 minutes, three times in a row, because the model kept writing one
    endless answer. It was run again with the same code and settings. A run that fails for a
    technical reason has no result, so repeating it does not select among results. Such
    endless answers are rare: calls that hit the 10 minute limit occurred in 5 of the
    experiment's jobs, at most 4 times in one (the run that stopped).
48. The comparison (`experiments/compare_framework.py`) corrects the p-values per table (Holm):
    over the seven baselines for one version and alpha, over the three modules times two alphas
    for the ablations. The three `ours-batch1` check runs are not part of it. The script
    scores every best rule again and stops if a total differs from the stored one. Scored on
    the laptop, all test totals equal the ones from ALICE; one training total differs by one
    relocation (24,351 vs 24,352, a rule with `math.log1p`, which can differ in the last digit
    between the two systems). The stored totals are the ones the runs computed on ALICE.
49. What the results do not show. (a) The budget is counted in evaluations, as for EoH, ReEvo
    and CALM. In computing time our framework is far more expensive than GP (about 875 GPU
    hours and 220,000 LLM calls for the 143 runs), and GP with 51,000 evaluations is as good or
    better in less time. (b) GP started from random formulas and our best version from
    Min-Max; note 51 has GP started from Min-Max. (c) One LLM (Qwen3-14B), one benchmark, 10
    runs per setting. (d) Without Pareto selection and feedback the runs take three times as
    long (12 to 14 hours, more repeats and rules more than twice as long) for the same test
    totals, so that module saves time but does not improve the result. (e) The explore
    operator found at most one new best rule per version and alpha from the Min-Max start, and
    in 5 of 10 runs at alpha 0.1 the last third of the budget brought no gain. (f) "Min-Max" is
    our priority function for the Min-Max idea inside the unrestricted scheme, with ties broken
    by the lowest stack (chosen on the training set); it is not a number from the literature.
    (g) GP-500 is GP with the paper's settings and a smaller population, not tuned for 500
    evaluations. (h) The running times come from different machines (GP on a laptop, EoH and
    ReEvo on another GPU server, CALM, LLaMEA and our framework on ALICE GPUs), so they compare
    only roughly. (i) The ablations were run at alpha 0.5 and 0.1 only.
50. The budgets are not counted in exactly the same way. GP (as ECF does) counts every
    evaluation, also when the formula repeats an earlier one and is not simulated again: 20 to
    36% of the 500 evaluations of a GP-500 run, so it simulates about 320 to 400 different
    formulas. EoH, ReEvo and CALM also pay for repeats (2%, 13% and 23% of their rules). Our
    framework rejects exact repeats for free and spends its whole budget on simulations. As a
    check, GP was run with 800 evaluations (population 50, 15 generations, 30 runs per alpha,
    `results/gp_800.csv`), which is 486 to 552 different formulas in the median. From the
    Min-Max start our framework still beats it for every alpha, from the lowest-stack start at
    alpha 0.3 and 0.1 (`results/framework_comparison.md`, sections 2 and 8); at alpha 0.5 that
    difference (p = 0.033) is not significant after the Holm correction over the twelve
    baselines (0.11). Without CRP knowledge it does not: no significant difference at alpha
    0.5, and GP-800 is better at alpha 0.1.
51. GP started from Min-Max (suggested by Wei, as the fairer baseline for our Min-Max start).
    GP's function set (+, -, *, protected /) has no condition and no constants, so it cannot
    write Min-Max. The Min-Max score is therefore one extra terminal `MM`, computed exactly as
    our start rule (a test checks that both give the same totals), and one individual of the
    initial population is the formula `MM`; the other 49 are random. Random trees and
    mutations still use the paper's six terminals only, so `MM` spreads by crossover alone and
    the rest of GP stays the paper's GP (`--start minmax`; runs without it are unchanged).
    Results (`results/gp_500_minmax.csv`, `results/gp_800_minmax.csv`, 30 runs per alpha): the
    start helps GP at alpha 0.5 and 0.3 (median 24,664 and 25,259, against 25,119 and 26,064
    from random formulas), but 18 to 21 of 30 runs end with the plain `MM` formula, so the
    median equals Min-Max without search, also with 800 evaluations. At alpha 0.1 it does not
    help (29,286, against 29,228 and 29,152 from random formulas with 500 and 800
    evaluations). Our framework from the same start is better for every alpha at both
    budgets. From the lowest-stack start it is better at alpha 0.1 only: no significant
    difference at alpha 0.5 and, after the correction, at alpha 0.3 (p = 0.024 before it for
    the 500-evaluation runs). What limits this GP: the one-node formula `MM` takes over the population, so
    a run simulates only 163 to 236 different formulas in the median (of 500 or of 800
    evaluations, against 320 to 372 of 500 from random formulas); the 800-evaluation runs are
    therefore not a check with about 500 different formulas here
    (`results/framework_comparison.md`, section 8).
52. GP with Min-Max also as a terminal, a check that favours GP. In note 51 GP can hardly
    build on its start: the formula `MM` is one node, and random trees and mutations never
    contain it. Here `MM` is a seventh terminal that random trees and mutations pick like the
    other six (`--start minmax_terminal`; the formula `MM` is still one individual of the
    initial population), so Min-Max is a building block in about one of seven leaves from the
    first generation. This gives GP more than a start rule; the closest version of our
    framework is the full one, where the knowledge text explains Min-Max in every prompt.
    Results (`results/gp_500_minmax_terminal.csv`, `results/gp_800_minmax_terminal.csv`, 30
    runs per alpha): no run ends with the plain `MM` formula, 21 to 29 of 30 runs beat
    Min-Max on the test set, and the medians are GP's best at these budgets (24,354, 25,136
    and 29,218 with 500 evaluations; 24,308, 25,063 and 29,137 with 800). So the Min-Max
    knowledge helps GP as it helps our framework. From the Min-Max start our framework is
    still better for every alpha at both budgets (p < 0.05 after Holm correction over the
    twelve baselines), by 1.0, 1.3 and 0.6% at 500 evaluations and 0.8, 1.1 and 0.3% at 800.
    From the lowest-stack start it is not: GP with 800 evaluations is better at alpha 0.5, no
    significant difference at alpha 0.3, and our framework is better at alpha 0.1.
53. LLaMEA (van Stein & Bäck, IEEE TEVC 2025; suggested by Wei) is a fourth LLM baseline. The
    pip package `llamea` 1.4.2, unchanged, with its default settings (agreed with Wei): 5
    parents and 5 offspring with elitism, random parent selection, the one mutation prompt
    "Refine the strategy of the selected solution to improve it.", its default role sentence
    and answer format, no hyper-parameter optimisation. The paper's first experiments used one
    parent and one offspring; the package default is the newer choice. As for the other
    methods: the same problem and function description (`src/crp/llm/prompts.py`), the
    lowest-stack rule as LLaMEA's example program, Qwen3-14B with thinking off at temperature
    1.0 (LLaMEA's own OpenAI client, sent to our Ollama server), the same scorer, and the
    best of the first 500 scored rules: LLaMEA's budget counts every LLM answer, also one
    without code, so it gets 550 (decision 10). The feedback LLaMEA puts into its next prompt
    is one sentence with the training total, or its own error text for a failed rule. Two
    things are ours (`src/crp/llm/llamea_baseline.py`): a rule must define a function named
    `priority`, as the task text asks, and a rule gets 60 seconds for the training set (as
    ReEvo's timeout for EoH and ReEvo), kept by an alarm signal inside the evaluation
    function, because LLaMEA's own `eval_timeout` would end the whole run. `seed` is only a
    run number, as in decision 12. Two of the 30 jobs (run 2 at alpha 0.3 and 0.1, started
    together on one node) stopped before LLaMEA began, because the model server did not start
    in time; they were run again unchanged. The job script loads the model before LLaMEA
    starts, so a slow start can never cost LLaMEA its first rules. In all 30 runs every one of
    the 550 answers had code; the result is the best of the first 500.
    Results (`results/llm_full.csv`, `results/framework_comparison.md`; median test totals
    25,502, 26,069 and 29,612): LLaMEA is level with EoH, CALM and GP-500 at alpha 0.5 and
    0.3, better than ReEvo at alpha 0.3 and worse than GP-500 at alpha 0.1 (exact
    Mann-Whitney, Holm-corrected over these four). Its runs at alpha 0.5 spread widely
    (24,154 to 27,129). Our framework beats it for every alpha from both start rules (p < 0.05
    after Holm correction over the twelve baselines). Without CRP knowledge our framework is
    level with it.
54. EoH with our framework's prior knowledge (`eoh-knowledge`) answers whether our framework
    still wins when EoH, its closest relative, knows the same: the CRP knowledge text
    (`KNOWLEDGE` in `src/crp/framework/knowledge.py`, word for word, after the problem
    description at the top of every EoH prompt) and the Min-Max start rule with the same idea
    sentence. Only the knowledge is shared; EoH's own search (prompts, five operators,
    population of 10, selection) is unchanged, so only the search differs from ours. ReEvo,
    CALM and LLaMEA keep their original settings; GP from Min-Max is decision 51. The start
    uses EoH's own seed option (`exp_use_seed`), which ReEvo's EoH launcher leaves off: our
    start script `frameworks/reevo_crp/eoh_seeded.py` switches it on in memory before ReEvo's
    `main.py` runs, so ReEvo's files stay untouched. The same script passes the iteration
    number that ReEvo's EoH leaves out on its seed path (only used in log lines; without it the
    call fails). EoH then starts from Min-Max alone, as our framework does, and spends 1 of its
    500 evaluations on it, where normal EoH spends 20 on rules it writes itself; it scores 561
    rules in all (normal EoH 580), of which the first 500 count. The knowledge version has its
    own problem folder (`crp_online_knowledge`), so ReEvo and normal EoH keep the plain text.
    On ALICE every job uses its own copy of the ReEvo folder (`experiments/eoh_job.sh`),
    because each run writes the LLM's code to the same file. EoH with only one of the two
    pieces (only the text, or only Min-Max) is not run: our own ablations split the two for
    our framework.
    Results (10 runs per alpha, `results/framework_comparison.md`): the knowledge improves EoH's
    median test total by 2.4%, 3.8% and 1.9% at alpha 0.5, 0.3 and 0.1 (24,364, 24,938 and
    29,204, against 24,972, 25,925 and 29,765). Our framework from the same start is still
    better: by 1.0% at alpha 0.5 and 0.6% at alpha 0.3 (Holm-corrected p 0.016 and 0.0004),
    and by 0.5% at alpha 0.1, where the difference is not significant (p 0.12). Ours uses
    more LLM calls per run (median 1,458 against 561). Ten of the 30 jobs were run a second
    time: eight ran out of their 6 hours and two were stopped, all on node863 and node865,
    where starting eval.py from the network disk took about 3.5 minutes per rule instead of
    about 2 seconds.
55. Pareto selection and rich feedback stay in the framework. Without them the test totals are the
    same (decision 49d), but runs take about three times as long (median 13.7 against 4.2 hours at
    alpha 0.5, 12.1 against 5.0 at alpha 0.1). The cause is the choice of parent: without Pareto
    selection the parent comes from the 10 best rules by total and is the current best rule in a
    third of the refine steps (2% with Pareto selection, which uses 247 different parents per run
    against 133). The LLM keeps the old code and adds about 170 characters per refine step in both
    versions, so always refining the newest best rule makes the code grow: median 3,600 against
    1,700 characters in the last fifth of the run. Longer rules make every LLM call and simulation
    slower (21 against 11 seconds per call), and similar parents give more repeats (2,310 against
    1,382 LLM calls for the same budget). Pareto selection is therefore a time-saving part of the
    search, not one that improves the result.
56. Three knowledge texts are compared, so the result does not rest on one hand-written prompt:
    no text, text A (`KNOWLEDGE_FACTS`: the facts of our text with every piece of advice cut out,
    nothing new written) and our full text. All three start from Min-Max with the full framework,
    10 runs per alpha; the best is chosen on training totals and all three are reported on test.
    "No text" was only run at alpha 0.5 and 0.1, so it gets 10 more runs at 0.3. The new runs are
    tasks 140 to 179 of `experiments/run_framework.py plan`, after the old ones, so the numbers of
    the earlier runs stay the same. Result (`results/framework_comparison.md`, section 4): the
    full text and text A do not differ on training (median 23,726 / 24,429 / 28,498 against
    23,686 / 24,393 / 28,518 at alpha 0.5 / 0.3 / 0.1; p = 0.35, 0.64 and 0.99), so the full text
    stays the main version, and the ablations, the baseline comparisons and the lesson runs
    (decision 57) keep using it. On training both texts beat no text clearly at alpha 0.3 (by 0.6%
    and 0.8%, Holm-corrected p 0.002) and less clearly at 0.1 (by 0.4% and 0.3%, p 0.02 and 0.01,
    0.12 and 0.08 after Holm correction); at 0.5 the difference is not significant (p 0.19 and
    0.44). The gain comes from the facts about the problem, not from the advice.
57. Lessons learned during the run (`lessons_every` = F, off by default;
    `src/crp/framework/lessons.py`). Every F batches the LLM writes short lessons (at most 5, one
    sentence each) from the rules so far, and each lesson is tested before it is trusted. Every
    prompt shows each lesson with probability 0.5, so rules written with and without it in the
    same batches can be compared. A rule wins if its 840-yard total is lower than its parent's
    (the better parent for a merge); a rule stopped at a gate does not win, and explore rules have
    no parent and are not counted. The 840-yard result is used because the 84-yard and 840-yard
    verdicts disagree for 38% of the fully tested rules with a parent (1,538 of 4,027 at alpha
    0.5). At each check a lesson is deleted if rules win clearly less often with it (one-sided
    two-proportion z-test, p < 0.05, after at least 40 rules with it), rewritten if at least 120
    rules saw it and they won no more often than without it, and kept otherwise, so its evidence
    keeps growing; 120 is about where a 10-point higher win rate (20% to 30%) starts to differ
    from chance. One extra LLM call fills the free places; it sees the lessons with their counts,
    the deleted ones, and the 3 latest rules that beat their parent and the 3 latest that did not.
    It shows each of these rules as its changes to the parent's code and asks for lessons that
    name the inputs, the situation and the direction of the change; in a first test run without
    this, the LLM wrote vague lessons such as "balance safety with flexibility".
    A dry run of this bookkeeping on the log of run 1 at alpha 0.5, with lessons that were never
    shown and so could have no effect, gave chance differences of up to 17 points at about 60
    rules, and rewriting after a single check replaced almost every lesson before it could be
    judged; hence the two thresholds. The coin flips use their own random generator, so the
    operator and parent draws do not change. F = 4, 16 and 30 are run (10 runs per alpha each,
    tasks 180 to 269 of the plan) against the full framework without lessons, and F is chosen on
    training. Unlike ReEvo's reflections, every lesson is checked against the results of the rules
    it was shown to.
    Result (`results/framework_comparison.md`, section 9): no F differs significantly from the
    framework without lessons, on training or on test (Holm over the nine settings, every
    corrected p at least 0.39), nor in the gain after the first quarter of the budget. At alpha 0.3
    all three F end lower on training (-46 to -94, A12 0.60 to 0.69); at 0.5 and 0.1 the
    differences go both ways. Rules beat their parent about as often with a lesson shown as with
    it hidden (at most 0.9 points apart, for example 13.3% and 12.8% at alpha 0.3 with F = 4), so
    the lessons hardly changed which rules the LLM wrote. F = 30 has the best mean training
    difference over the alphas (-0.14%; F = 4 -0.11%, F = 16 +0.05%) and is the setting compared
    with the baselines in section 2. Two runs (tasks 206 and 250) reached the 10-hour limit on MIG
    nodes and were run again with 24 hours, taking 4.2 and 7.0 hours.
58. GP-51,000 started from Min-Max (`results/gp_full_minmax.csv`, 30 runs per alpha) checks
    that the comparison with GP at its full budget does not rest on GP starting from random
    formulas. The start is the one of note 51: one individual of the initial population is `MM`.
    No run ends with the plain `MM` formula; the best formula uses `MM` in 29, 29 and 25 of 30
    runs at alpha 0.5, 0.3 and 0.1, and every run beats Min-Max on training and on test. Against
    GP-51,000 from random formulas the start gives lower training totals at alpha 0.5 and 0.1
    (exact Mann-Whitney p = 0.0005 and 0.0014) and no difference at 0.3. On test it is better at
    0.5 (median 24,039 against 24,074, p = 0.036), equal at 0.3 (24,766 and 24,768) and worse at
    0.1 (29,032 against 28,985, p = 0.012): at alpha 0.1 the start fits the training yards better
    but carries over less to new yards. Our framework (500 evaluations) against it on test
    (`results/framework_comparison.md`, section 2): worse at alpha 0.5 (+77, Holm-corrected
    p = 0.021; with lessons F = 30 +98, p = 0.012), no significant difference at 0.3 (+32; with
    lessons -24) and at 0.1 (+15; with lessons -12). The 90 runs took 9.7 hours on 32 cores of
    one cpu-zen4 node.

## License

My code is MIT licensed, see `LICENSE`. `cpp_reference/` and `data/caserta_840/` belong to
their original authors and are not covered by it.
