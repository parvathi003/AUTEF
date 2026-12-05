# AUTEF — Agentic Unit Test Enhancement & Verification Framework

**AUTEF** (*Agentic Unit Test Enhancement Framework*) is a 9-stage, multi-agent Python system that ingests arbitrary Python repositories (`.zip`, GitHub URL, or local directory), provisions an isolated environment, executes test suites via `pytest`, synthesizes missing unit tests, diagnoses failing tests, applies AST-verified repairs with anti-weakening guards, improves line/branch coverage, runs seeded mutation testing, and benchmarks repair performance against a single-prompt baseline.

<p align="center">
  <img src="docs/autef2_architecture.svg" alt="AUTEF v2 System Architecture" width="900"/>
</p>

---

## Key Capabilities

- **Zero-Hardcoding Repository Portability (`ingest.py`, `venv_manager.py`, `resolver.py`)**: Automatically detects `src/`, flat, and package layouts from `pyproject.toml` / `setup.cfg`, resolves failing test files directly from `pytest` node IDs and traceback frames, and creates an isolated per-project virtual environment.
- **3-Agent Diagnosed & Verified Repair Loop (`agents/`, `orchestrator.py`)**:
  1. **Failure Analysis Agent (`agents/failure_analysis.py`)**: Combines deterministic exception/phase heuristics with LLM traceback + source analysis to classify root causes (and refuses to mutate tests when the root cause is a genuine `production_bug` or `environment_dependency`).
  2. **Repair Strategy Agent (`agents/repair_strategy.py`, `strategies.py`)**: Selects from ordered root-cause strategy ladders with scoped prompt context budgets and automatic cross-ladder escalation; re-diagnoses dynamically when fixing one error (e.g., `ModuleNotFoundError`) reveals a deeper error (`AssertionError`).
  3. **AutoFix Agent (`agents/autofix.py`, `patcher.py`, `guards.py`)**: Applies function-level AST surgery, re-runs `pytest`, checks for regressions across previously passing tests, blocks **assertion-weakening** (fixes that pass only by deleting/gutting assertions), and rolls back cleanly on failure.
- **Coverage Enhancement & Mutation Testing (`coverage_tool.py`, `mutation.py`, `agents/coverage_improve.py`, `agents/mutation_kill.py`)**: Measures line and branch coverage, targets uncovered paths, injects seeded AST mutants to expose coverage blind spots, and generates tests to kill surviving mutants.
- **Paired Evaluation Harness (`eval/`)**: Evaluates the multi-agent verified repair loop (`src/autef2`) head-to-head against the v1 single-prompt baseline (`src/agenticapp`) on identical environments and paired failing/fault-injected tests (`fix rate`, `attempts/fix`, `regression rate`, `weakening rate`, and `cost/fix`).
- **Dual Interface (`cli.py`, `web/`)**: Full CLI (`autef2 check | run | inject | bench | web`) plus a dependency-free browser dashboard served via Python's standard library.

---

## The 9-Stage Pipeline

1. **Ingest & Layout Detection** — Unpacks local folder, `.zip`, or GitHub repository and maps source/test roots.
2. **Environment Provisioning** — Builds an isolated per-project `.venv` with declared dependencies.
3. **Baseline Suite Execution** — Runs `pytest` (including `unittest.TestCase` suites) via an injected stdlib report plugin.
4. **Missing Test Generation** — Synthesizes initial unit tests for untested modules (`agents/generation.py`).
5. **Failure Root-Cause Diagnosis** — Classifies traceback, phase, and source context (`agents/failure_analysis.py`).
6. **Guarded AST Repair & Re-Verification** — Iteratively patches, re-executes, and guards against regressions or assertion gutting (`orchestrator.py`).
7. **Branch & Line Coverage Improvement** — Targets uncovered branches with LLM-guided test additions (`agents/coverage_improve.py`).
8. **Mutation Testing & Survivor Elimination** — Seeds deterministic mutants and writes targeted assertions to catch surviving mutants (`mutation.py`).
9. **Structured Before/After Reporting** — Produces `RunReport` artifacts in Markdown, JSON, CSV, and the interactive Web UI (`web/report.py`).

---

## Baseline Empirical Measurements (Zero Model Calls)

Measured across real open-source Python packages pinned in `benchmarks/manifest.json` (`seed=1337`, 25 sampled mutants per repository — full analysis in [`benchmarks/MEASUREMENTS.md`](benchmarks/MEASUREMENTS.md)):

| Project | Source Lines | Layout | Tests | Line Cov | Branch Cov | Mutation Score | Survivors | Time |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| `keleshev/schema` | 988 | package | 120 | 99% | 98% | **100%** (25/25) | 0 | 37s |
| `tkem/cachetools` | 1,639 | `src` | 333 | 99% | 99% | **83%** (20/25) | 4 | 212s |
| `andialbrecht/sqlparse` | 4,363 | package | 507 | 98% | 91% | **80%** (20/25) | 5 | 114s |
| `mahmoud/boltons` | 17,389 | package | 519 | 71% | 59% | **40%** (10/25) | 15 | 184s |

---

## Quick Start

### 1. Setup

```bash
git clone https://github.com/parvathi003/AUTEF.git
cd AUTEF

python -m venv .venv
# Windows
.venv\Scripts\python.exe -m pip install -r requirements-autef2.txt
# macOS / Linux
.venv/bin/python -m pip install -r requirements-autef2.txt
```

Configure your OpenAI API key in `.env` (required only for LLM stages 4–8; stages 1–3, 9, and the test suite run offline at zero cost):

```env
OPENAI_API_KEY=sk-your-key-here
```

### 2. Verify Installation (Offline — 138 Tests)

```bash
# Run the full unit & pipeline test suite (scripted model, zero API cost)
PYTHONPATH=src python -m pytest tests_autef2 -q

# Inspect layout & baseline suite health on the bundled sample project
PYTHONPATH=src python -m autef2 check tests_autef2/sample_project
```

### 3. Run CLI or Web Dashboard

```bash
# Diagnose, repair, and evaluate a Python project
PYTHONPATH=src python -m autef2 run path/to/project.zip --venv --coverage --mutation --max-tests 20

# Run paired benchmark evaluation
PYTHONPATH=src python -m autef2 bench benchmarks/example_manifest.json --output results/

# Launch interactive Web UI
PYTHONPATH=src python -m autef2 web
```

---

## Repository Structure

```text
AUTEF/
├── docs/
│   └── autef2_architecture.svg     # Full layered vector architecture diagram
├── src/
│   ├── autef2/                     # AUTEF v2 portable 9-stage multi-agent framework
│   │   ├── agents/                 # FailureAnalysis, RepairStrategy, AutoFix, Generation, Coverage, MutationKill
│   │   ├── eval/                   # Paired baseline runner, fault injection, metrics & McNemar benchmark
│   │   ├── web/                    # Stdlib HTTP server & interactive report UI
│   │   ├── orchestrator.py         # Guarded diagnosis -> repair -> re-verify loop
│   │   ├── patcher.py              # AST function surgery & rollback
│   │   ├── guards.py               # Assertion-weakening & suite-regression detectors
│   │   └── pipeline.py             # End-to-end 9-stage coordinator
│   └── agenticapp/                 # Original AUTEF v1 implementation (preserved as evaluation baseline)
├── benchmarks/                     # Reproducible open-source manifests & MEASUREMENTS.md
├── tests_autef2/                   # 138 offline unit, quarantine, pipeline & portability tests
├── INSTALL.md                      # Step-by-step setup & troubleshooting guide
├── AUTEF_V2_EXPLAINED.md           # Plain-language walkthrough of design decisions
└── AUTEF_V2_REFERENCE.md           # Complete module & data-model reference
```

---

## Documentation

- **[`INSTALL.md`](INSTALL.md)** — Installation, environment setup, and offline verification
- **[`AUTEF_V2_EXPLAINED.md`](AUTEF_V2_EXPLAINED.md)** — Problem motivation, v1 limitations, and end-to-end walkthrough
- **[`AUTEF_V2_REFERENCE.md`](AUTEF_V2_REFERENCE.md)** — Detailed architecture, root-cause taxonomy, and evaluation methodology
- **[`benchmarks/MEASUREMENTS.md`](benchmarks/MEASUREMENTS.md)** — Coverage vs. mutation-sensitivity study across open-source Python packages

## Author

**Parvathi Kishore P** — AI Engineer | M.Tech in Artificial Intelligence  
[GitHub](https://github.com/parvathi003) · [LinkedIn](https://www.linkedin.com/in/parvathi-kishore-p/)
