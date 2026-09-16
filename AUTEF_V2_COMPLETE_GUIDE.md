# AUTEF v2 — a complete guide

**Automated Unit Test Enhancement Framework, version 2**

This document is written for someone who has never seen the codebase and needs
to understand all of it: what it does, how the pieces fit, what runs in what
order, what each module hands to the next, what every reported number means,
where it falls short, and why.

It assumes you can read Python and have used pytest. It assumes nothing else.

---

## Table of contents

1. [What the project is, in one page](#1-what-the-project-is-in-one-page)
2. [The problem it solves](#2-the-problem-it-solves)
3. [What v1 was, and what v2 changes](#3-what-v1-was-and-what-v2-changes)
4. [Technology used](#4-technology-used)
5. [Architecture](#5-architecture)
6. [The nine stages, in order](#6-the-nine-stages-in-order)
7. [Every module, in detail](#7-every-module-in-detail)
8. [The data that flows between stages](#8-the-data-that-flows-between-stages)
9. [The three repair agents](#9-the-three-repair-agents)
10. [The guards: how a bad fix is caught](#10-the-guards-how-a-bad-fix-is-caught)
11. [Mutation testing, in detail](#11-mutation-testing-in-detail)
12. [Every metric, defined](#12-every-metric-defined)
13. [The evaluation harness](#13-the-evaluation-harness)
14. [The web interface](#14-the-web-interface)
15. [How to run it](#15-how-to-run-it)
16. [Measured results](#16-measured-results)
17. [Limitations, causes, and what would fix them](#17-limitations-causes-and-what-would-fix-them)
18. [Glossary](#18-glossary)

---

## 1. What the project is, in one page

AUTEF v2 takes a Python project — a GitHub URL, a zip, or a folder — and
improves its test suite without being told anything about the project in
advance. It runs as nine numbered stages:

```
  1 Ingest       unpack the project, work out how it is laid out
  2 Environment  make its tests runnable
  3 Run suite    find out what passes and what fails   <- the "before" snapshot
  4 Generate     write tests for modules that have none
  5 Diagnose     work out WHY each failing test fails
  6 Repair       fix it, verify the fix, guard against cheating
  7 Coverage     measure coverage, write tests for the gaps
  8 Mutation     change the source on purpose, see what the suite misses
  9 Report       write down everything that happened
```

Stages 4 through 8 call a large language model. Stages 1, 2, 3 and 9 do not,
and neither does mutation *scoring* — only the writing of new tests costs
money.

Two claims are made for it:

**Portability.** Every stage reads the uploaded project rather than hardcoded
constants. There is no application name anywhere in the source.

**Diagnosed, verified repair.** A failing test is not handed to one generic
"please fix this" prompt. Its cause is identified first, a repair strategy is
chosen for that cause, and the resulting fix is re-run and checked — both that
it works and that it did not cheat.

---

## 2. The problem it solves

Unit tests rot. A project's tests fail for many different reasons, and the
reasons demand different responses:

| The test fails because… | The right response |
|---|---|
| it imports something that moved | fix the import |
| it expects 12 and the function returns 14 | check which is right |
| it patches `os.path.exists` but the code calls `pathlib` | fix the patch target |
| it calls `f(a, b)` and `f` now takes `(a, b, c)` | fix the call |
| it needs a database that is not running | **do not touch the test** |
| **the code is genuinely broken** | **do not touch the test** |

The last two matter most. A framework that "fixes" every failing test until the
suite is green has, in those two cases, destroyed the only signal that
something was wrong. That is worse than doing nothing, because it looks like
success.

So the central problem is not "make failing tests pass". It is *decide what
kind of failure this is, and respond appropriately — including by refusing.*

---

## 3. What v1 was, and what v2 changes

v1 (`https://github.com/sbaskaran99/EnhanceUnitTesting`) demonstrated the idea:
an LLM can repair a failing unit test. It worked, on one application.

Its limits were structural, not incidental:

| | v1 | v2 |
|---|---|---|
| Which project | `APP_NAME = "InsuranceApp_Modified"`, hardcoded paths | anything you upload; layout detected |
| Test runner | `unittest.defaultTestLoader.discover` — pytest-style tests reported as zero | pytest, which collects both styles |
| Code sent to the model | first 512 characters, possibly ending mid-function | whole functions and classes, via AST |
| Diagnosis | none; one prompt for every failure | dedicated agent, 10 root causes |
| Repair | one prompt, one attempt | strategy chosen per cause, escalation ladder |
| Verification | none — whatever came back was written | re-run the test, re-run the file, compare assertions |
| Refusal | none | `production_bug` and `environment_dependency` are never "repaired" |
| Generated tests | kept whatever came back | must parse, be collected, run, and not break the rest of the suite |
| Mutation | `mutmut`/`cosmic-ray` in requirements, unused | own AST engine; killer tests verified to actually kill |
| Dependencies | langchain, transformers, autogen, streamlit, pandas, … | openai, pytest, python-dotenv, coverage |

The dependency reduction is not cosmetic. v1 imported `autogen` and then
bypassed its agent loop, calling `generate_oai_reply` directly. v2 talks to the
OpenAI SDK, which removes a dependency and makes token usage observable.

---

## 4. Technology used

| Layer | Choice | Why |
|---|---|---|
| Language | Python 3.9+ | The projects under test are Python; the mutation engine needs `ast` |
| Test execution | pytest, as a subprocess | Collects unittest *and* pytest style. A subprocess means a crashing test cannot take AUTEF down |
| Test result capture | a hand-written pytest plugin (`_plugin/autef_report.py`) | Captures **traceback frames**, not just messages. Standard library only, because it loads into the project's interpreter |
| Code analysis | `ast` (standard library) | Splitting modules into whole units; locating a function to patch; generating mutants |
| Coverage | `coverage.py` as a subprocess | Line and branch coverage, in the project's own environment |
| Model | OpenAI SDK — default `gpt-5.6-sol` | Chat Completions with structured outputs |
| Web UI | `http.server` from the standard library | A project arguing for dependency portability should not add a web framework to serve one page |
| Front end | hand-written CSS and vanilla JS, Material Design 3 | No framework, no CDN — the page works offline |
| Statistics | `math.comb` (standard library) | Exact McNemar test |
| Isolation | `venv` | Each project gets its own environment when asked |

Runtime dependencies, in full: `openai`, `pytest`, `python-dotenv`,
`coverage`, plus `tomli` on Python < 3.11 and optional `pyyaml` for YAML
manifests. That is the whole list.

---

## 5. Architecture

Three layers. Each knows only about the layer below it.

```
┌─────────────────────────────────────────────────────────────────┐
│  ENTRY POINTS                                                   │
│                                                                 │
│   cli.py                     web/server.py                      │
│   run / check / bench        nine buttons, one stage at a time   │
│   compare / inject / web     http.server, no framework           │
└────────────────────┬────────────────────────────────────────────┘
                     │  both call
┌────────────────────▼────────────────────────────────────────────┐
│  ORCHESTRATION                                                  │
│                                                                 │
│   pipeline.py      one function: source in, RunReport out        │
│   orchestrator.py  the repair loop: diagnose → strategy → fix    │
│   enhance.py       the three enhancement phases (4, 7, 8)        │
└────────────────────┬────────────────────────────────────────────┘
                     │  built on
┌────────────────────▼────────────────────────────────────────────┐
│  CAPABILITIES                                                   │
│                                                                 │
│  understand      act            judge          talk             │
│  ─────────────   ────────────   ───────────    ──────────       │
│  ingest.py       runner.py      guards.py      llm.py           │
│  chunker.py      patcher.py     quarantine.py  agents/*.py      │
│  resolver.py     mutation.py    cache.py       context.py       │
│  coverage_tool   venv_manager   models.py      strategies.py    │
└─────────────────────────────────────────────────────────────────┘
```

**The rule that makes it portable:** nothing below the entry points knows a
project's name. Every path is either inside the workspace or discovered by
reading the uploaded project.

You can check this yourself. `grep -rin "insuranceapp" src/autef2/ --include=*.py`
returns four hits, all in module docstrings describing what v1 did
(`ingest.py:3`, `mutation.py:5`, `enhance.py:6`, `resolver.py:4`). None is
executable code. There is no application name in any code path.

---

## 6. The nine stages, in order

The ordering is load-bearing. Three constraints fix it:

1. **Generation is stage 4, before repair.** Generated tests are the repair
   loop's input. Generating after repair would leave new failures with nothing
   to fix them.
2. **The `before` snapshot is taken at stage 3 and never rewritten.** Later
   stages add test files and re-run the suite; if they overwrote `before`, the
   report would compare the project against itself after improvement, and every
   measurement would read as zero change.
3. **Mutation is stage 8, after the suite is green.** A mutation score against
   a failing suite cannot distinguish "the tests caught the mutant" from "that
   test was already broken".

### Stage 1 — Ingest

**In:** a URL, a path, a zip, or an open byte stream.
**Out:** a `ProjectLayout`.

Unpacks the project into a workspace and works out what it is by looking:

- **Test roots** — directories holding `test_*.py`, `*_test.py`, `tests.py` or
  `test.py`
- **Source roots and layout style** — `src/` if present (*src layout*), else a
  directory with `__init__.py` (*package layout*), else the root (*flat*)
- **Import roots** — what must go on `PYTHONPATH` for the tests to import the
  code
- **Dependencies** — read from `pyproject.toml`, `setup.py`, `setup.cfg`,
  `requirements*.txt`

One subtlety worth understanding, because it is a bug that was fixed:

> A directory that **is** a package never goes on `sys.path`. Putting
> `pyparsing/` on the path does nothing for `import pyparsing` — the project
> root already does that — but it makes every module inside importable as a
> top-level name, so `pyparsing/warnings.py` shadows the standard library's
> `warnings` and collection dies. Measured: pyparsing went from 0 tests
> collected to 4,155, jmespath from 0 to 991.

### Stage 2 — Environment

**In:** `ProjectLayout`. **Out:** `Environment`.

Decides which Python runs the tests. With `use_venv` on, creates a virtualenv,
installs the project's declared dependencies and a pytest matching any pin it
found. With it off (the default), uses the current interpreter. Failures here
are recorded as warnings rather than fatal errors — many projects test fine
without their optional extras.

### Stage 3 — Run suite

**In:** `ProjectLayout`, `Environment`. **Out:** `SuiteResult` — the **before**
snapshot.

Runs pytest as a subprocess with the AUTEF plugin injected. The plugin writes
one JSON object per test to a file, capturing outcome, exception type, message,
full traceback text, **and every traceback frame**.

Those frames are the difference between guessing and knowing. The resolver uses
them to find which file a failing test lives in and which source files it
touched. v1 guessed filenames from test class names.

Multiple test roots are run in separate pytest invocations, because one
unimportable `conftest.py` aborts collection for everything in a single
invocation — a project with 400 working tests would report none.

### Stage 4 — Generate

**In:** `ProjectLayout`. **Out:** `GeneratedTest` records, updated layout.

For modules with no test file, the chunker splits the module into whole
functions and classes, and the generation agent is asked for a suite. The
prompt carries the module source, an inventory of what to cover, the real
dotted import name, **one of the project's own test files as a style example**,
and the available conftest fixtures.

A generated file is kept only if it parses, pytest collects it, it contains
tests that run, **and it does not break tests that were passing before it
existed**. That last condition is the important one — see
[Limitations](#17-limitations-causes-and-what-would-fix-them).

Generated tests that *fail* are kept on purpose. They are stage 5's input.

### Stage 5 — Diagnose

**In:** failing tests. **Out:** a `Diagnosis` per failure.

Two-stage. A deterministic classifier reads the exception type, the failing
phase and a set of message signatures. Then the model is asked to confirm or
correct it with the traceback and source in view. If the model is unavailable
or unsure, the heuristic stands — diagnosis never becomes a single point of
failure.

The model is also told **whose test this is**: one the project's authors wrote
and maintain, or one AUTEF generated minutes ago. That changes the prior
completely, and is free — the marker is already in the file.

### Stage 6 — Repair and verify

**In:** `Diagnosis` + failing test. **Out:** a `RepairRecord`.

The loop, per test:

```
diagnosis → pick a strategy for that cause (rung 1)
          → ask the model for a patch
          → apply it to a snapshot of the file
          → run that one test
             ├─ passes → run the whole file (did it break a neighbour?)
             │           → compare assertions (did it weaken the test?)
             │           → accept, or revert
             └─ fails  → revert, record why, try rung 2
```

Up to `max_attempts` (default 4) rungs. Four, not three, because the longest
ladder is three rungs — at three, the cross-ladder escalation was unreachable.

Anything AUTEF wrote and could not fix is **quarantined**: excised to a
`quarantined_*.py` sidecar that pytest does not collect, with the diagnosis
attached. A test the project wrote is never touched.

### Stage 7 — Coverage

**In:** green suite. **Out:** two `CoverageSnapshot`s and new tests.

Measures line and branch coverage with `coverage.py`, ranks files by how much
is unreached (absolute count, not percentage — a 200-line gap outranks a
three-line module at 0%), asks for tests targeting the gaps, then measures
again. New tests go through the repair loop like any others.

### Stage 8 — Mutation

**In:** green suite. **Out:** two `MutationSnapshot`s and killer tests.

Detailed in [section 11](#11-mutation-testing-in-detail).

### Stage 9 — Report

**In:** everything above. **Out:** HTML, JSON, and a zip of the working copy.

---

## 7. Every module, in detail

### Orchestration

**`pipeline.py`** (283 lines) — the single entry point for a whole run.
`run_project(source, config, …)` returns a `RunReport`. Ingest → environment →
optional generation → repair → optional coverage → optional mutation. `dry_run`
stops before any model call, which is how `autef2 check` costs nothing.

**`orchestrator.py`** (364) — the repair loop. `RepairOrchestrator.run()` runs
the suite, resolves failures, repairs each one, quarantines what it could not
fix, and re-runs. `repair()` is the per-test loop: diagnose, select, attempt,
verify, escalate. Also holds `may_skip()`, the confidence floor that stops an
unsure `production_bug` guess from permanently skipping a test.

**`enhance.py`** (787) — the three phases that write new tests.
`GenerationPhase`, `CoveragePhase`, `MutationPhase`, each with `run()` and a
`_validate()` that decides whether to keep what came back. Also
`_breaks_the_suite()`, the guard that rejects a generated file which damages
the project's own tests.

### Understanding the project

**`ingest.py`** (676) — unpacking and layout detection, described above. Also
handles GitHub archive URLs, commit pinning (a SHA is fetched as a SHA, not
under `refs/heads`), Windows long paths, and zip-slip protection.

**`chunker.py`** (322) — splits a module into whole functions and classes with
their decorators and docstrings intact, plus the module header (imports,
constants) they depend on. Replaces v1's 512-character slice. Also derives a
module's real dotted import name from the layout.

**`resolver.py`** (246) — turns a pytest node id and traceback frames into
concrete file paths: which test file, which function, which class, which source
files were involved. Compares path *tails* because pytest reports relative
paths while the layout stores absolute ones.

**`coverage_tool.py`** (299) — runs `coverage.py` in the project's environment.
Handles the case where a project's own config sets `parallel = true`, which
writes fragments rather than the expected data file and would otherwise report
"no coverage data".

**`context.py`** (262) — assembles what the model sees: the failure, the source
under test, the test file, the project tree, importable modules, sibling tests,
and the task. Truncation limits are per-block, so a large source file cannot
crowd out the traceback.

### Acting on it

**`runner.py`** (489) — runs pytest as a subprocess and parses the plugin's
JSONL. Four modes: `run_suite` (everything), `run_node` (one test, for
verification), `run_fail_fast` (stop at the first failure, for mutation), and
`run_file` (one file, for regression checks). Also strips the project's
`addopts` by default, since a project requiring `pytest-cov` or `pytest-xdist`
would otherwise abort before running a single test. **Withholds credentials**
from the subprocess — it is running arbitrary downloaded code.

**`patcher.py`** (287) — AST-precise file editing. `find_function` locates a
function's exact extent including decorators; `replace_function` swaps it;
`Snapshot` captures and restores files so a rejected patch leaves nothing
behind. Also `strip_code_fences` for models that wrap code in markdown.

**`mutation.py`** (361) — the AST mutation engine. Described in section 11.

**`venv_manager.py`** (335) — virtualenv creation and dependency installation,
including finding a pinned pytest version in lockfiles.

**`quarantine.py`** (322) — removes AUTEF-authored tests that could not be
repaired, preserving each one in a sidecar file with its diagnosis. Takes the
whole class when excising the last method of a `TestCase`, and parses the
result before writing it.

### Judging

**`guards.py`** (249) — assertion-weakening detection and regression detection.
Section 10.

**`cache.py`** (~180) — remembers which strategy fixed which *kind* of failure,
keyed by a signature that scrubs literals, addresses, paths and line numbers so
the same defect in twenty tests collapses to one key. Demotes a strategy that
starts failing.

**`models.py`** (604) — every dataclass. Section 8.

**`strategies.py`** (356) — the escalation ladders. One per root cause, each
rung a `Strategy` with an id, a system prompt, a scope (`function` or `file`)
and a rung number.

### Talking to the model

**`llm.py`** (407) — the OpenAI wrapper with per-call token and cost
accounting. Notable behaviour:

- **Learns each model's request shape.** Reasoning models reject `max_tokens`
  and any temperature but their default. Rather than keeping a list of model
  names that goes stale, it sends the ordinary shape, reads the rejection, and
  corrects itself — remembering per model, so only the first call pays.
- **Grows a starved budget.** `max_completion_tokens` covers thinking *and*
  writing. A budget sized for the answer alone can be spent entirely on
  reasoning, returning empty content. Measured on a 603-line file: at 2048
  tokens the model returned 2048 reasoning tokens and no text; at 8192 it
  returned a full test module.
- **Warns on unpriced models** rather than silently costing at the cheapest
  rate in the table.

**`agents/`** — four prompt-owning agents plus two helpers:
`failure_analysis.py` (diagnosis), `repair_strategy.py` (strategy selection),
`autofix.py` (the patch), `generation.py` (new suites),
`coverage_improve.py` (gap tests), `mutation_kill.py` (killer tests).

---

## 8. The data that flows between stages

Everything passed between stages is a dataclass in `models.py`. This is the
chain:

```
   ingest()
      └──> ProjectLayout      name, root, import_roots, test_roots,
                              test_files, layout_style, dependencies
              │
   prepare_environment()
              └──> Environment    python executable, isolated?, installed,
                                  warnings
              │
   runner.run_suite()
              └──> SuiteResult    passed[], failures[], collection_errors[],
                                  skipped[], ran, duration, stdout_tail
                        │
                        │ each failure is a…
                        └──> TestFailure    nodeid, exception_type/message,
                                            longrepr, frames[],
                                            test_file/function/class,
                                            source_files[]
                                │
   analysis.diagnose()
                                └──> Diagnosis    root_cause, at_fault,
                                                  confidence, explanation,
                                                  evidence[], heuristic_cause,
                                                  llm_agreed
                                        │
   strategy.select()  ──> Strategy       id, label, rung, scope, system_prompt
                                        │
   autofix.attempt()
                                        └──> RepairAttempt   strategy_id,
                                                  patch, verified, rejected_reason,
                                                  weakening, regressions[],
                                                  tokens, cost
                                                │
                                                └──> RepairRecord   nodeid,
                                                       signature, diagnosis,
                                                       attempts[], fixed,
                                                       skipped_reason,
                                                       test_file/function/class
                                                        │
   everything lands in ─────────────────────────────────┘
      └──> RunReport   project, layout, before, after, records[],
                       generated[], coverage_generated[], mutation_generated[],
                       coverage_before/after, mutation_before/after,
                       quarantined[], stage_skips{},
                       prompt_tokens, completion_tokens, llm_calls, cost_usd,
                       duration_s, error
```

**`RunReport` is the single artefact.** The CLI prints it, the web UI renders
it, the evaluation harness aggregates it, the JSON export serialises it. Adding
a measurement means adding a field here and nothing else.

---

## 9. The three repair agents

### Agent 1 — Failure Analysis

**Asks:** why did this test fail?

Ten root causes, deliberately coarse — each must map to a *materially
different* repair, or it is not worth distinguishing:

| Root cause | Meaning |
|---|---|
| `import_error` | a module or name cannot be imported |
| `collection_error` | the test file cannot be imported or parsed at all |
| `assertion_mismatch` | the code ran and produced a value the test did not expect |
| `mock_misconfiguration` | wrong patch target, wrong return value, failing call assertion |
| `fixture_setup_error` | the failure happened before the test body ran |
| `api_misuse` | wrong signature, wrong types, non-existent attribute |
| `environment_dependency` | needs a database, network, native library, data file |
| `production_bug` | **the test is correct and the source is wrong** |
| `flaky_nondeterminism` | depends on time, randomness, ordering, or leaked state |
| `unknown` | the evidence supports none of the above |

`NON_REPAIRABLE = {production_bug, environment_dependency}`. These two end the
attempt before it starts — but only above a confidence floor (default 0.6),
because skipping is permanent and an unsure guess must not be acted on as
though it were certain.

### Agent 2 — Repair Strategy

**Asks:** given that cause, what should we try?

Each cause has a ladder. Rung 1 is the cheapest, most surgical change; later
rungs are progressively more invasive:

| Cause | Rung 1 | Rung 2 | Rung 3 |
|---|---|---|---|
| `import_error` | fix_import_statement | bootstrap_import_path | rewrite_imports_from_source *(file)* |
| `collection_error` | repair_syntax *(file)* | rebuild_test_file *(file)* | — |
| `assertion_mismatch` | align_expected_value | correct_test_logic | rewrite_test_function |
| `mock_misconfiguration` | fix_patch_target | fix_mock_behaviour | rewrite_test_with_mocks |
| `fixture_setup_error` | fix_fixture_usage *(file)* | inline_setup | rebuild_setup *(file)* |
| `api_misuse` | correct_call_signature | align_with_public_api | rewrite_test_function |
| `flaky_nondeterminism` | pin_nondeterminism | isolate_shared_state | — |
| `unknown` | targeted_repair | rewrite_test_function | rewrite_test_file *(file)* |

When the ladder is exhausted, a cross-ladder escalation asks the model to pick
a strategy from a different cause's ladder — the case where the original
diagnosis was simply wrong.

### Agent 3 — AutoFix

**Asks:** produce the patch.

Writes code for exactly one strategy, applies it to a snapshot, and verifies.
Can also decline: `NO_TEST_FIX_NEEDED` on a line of its own means "the source is
at fault, not the test", and ends the attempt. Matched as a whole line, not as
a substring — a model writing "this is not a NO_TEST_FIX_NEEDED case" used to
abandon the repair and record a defect nobody had claimed.

---

## 10. The guards: how a bad fix is caught

A model asked to make a test pass has an easy cheat available: delete the
assertion. Two guards make that visible.

### Assertion weakening

`guards.profile_function()` walks the AST before and after and records: how
many assertions, of what kind, how many are trivial (`assert True`, `assert x
is not None`), whether any skip/xfail marker appeared, whether a
`pytest.raises` widened to bare `Exception`.

A fix is flagged as weakened when the count drops, a specific assertion becomes
a trivial one, a skip appeared, or an exception type widened. Weakening does
not automatically reject the fix — sometimes an over-specific assertion
genuinely should be loosened — but it is recorded, counted, and reported as a
rate.

### Regression detection

After a test passes, the whole file is re-run and the result compared against
the baseline set of passing tests. A fix that repairs its own test and breaks
two neighbours is rejected and reverted.

### Provenance

Separately from the guards: a test AUTEF wrote is marked `AUTEF_GENERATED`.
This is what lets quarantine remove only its own output, and what tells the
diagnoser to treat "the source is wrong" sceptically when the test is an
unreviewed guess.

---

## 11. Mutation testing, in detail

Coverage tells you a line *ran*. It does not tell you that anything would
notice if the line were wrong. Mutation testing answers that directly: change
the source on purpose and see whether the suite complains.

### The operators

**Comparison flips** — `==`↔`!=`, `<`↔`>=`, `<=`↔`>`, `>`↔`<=`, `>=`↔`<`,
`is`↔`is not`, `in`↔`not in`

**Arithmetic swaps** — `+`↔`-`, `*`→`/`, `/`→`*`, `//`→`/`, `%`→`//`, `**`→`*`

**Boolean swaps** — `and`↔`or`

**Constant changes** — `True`↔`False`, and numeric literals `n` → `n+1`

### The procedure

1. Collect every mutable site in the source via AST.
2. Sample `max_mutants` of them using a **fixed seed**, so the set is the same
   on every run and two runs are comparable.
3. For each: apply the mutation, run the suite fail-fast against the **green
   subset**, restore the original.
4. A mutant is **killed** if any test fails, **survives** if all pass.

### Two rules that keep the number honest

**Killer tests must actually kill.** A test written for a surviving mutant is
kept only if it passes on the original source **and** fails with the mutant
applied. A test that passes both ways raises the score while testing nothing —
that is the failure mode with teeth, and it is the one most likely to happen,
since the model is being asked to write a test for code it cannot see running.

**A mutant with no verdict is not a survivor.** One that could not be applied,
or that ran out of the phase's time budget, reached no verdict — nothing was
learned about the suite from it. The score is therefore **killed ÷ scored**,
not killed ÷ total, and the unscored count is reported separately. Counting
them as survivors would understate the score and invent evidence of weakness
that was never measured.

### Two budgets

A mutant can hang. Negating the predicate of a condition variable —
`cond.wait_for(lambda: k not in pending)` becoming `k in pending` — makes the
wait never satisfy. Before this was bounded, one such mutant absorbed a
19-minute run. There is now a per-mutant ceiling (120s) *and* a phase-wide
budget (900s), and the per-mutant ceiling is well under the whole-suite
timeout, which is the point of the fail-fast run being the cheap one.

---

## 12. Every metric, defined

### Suite metrics

| Metric | Definition |
|---|---|
| **Passed / failed / skipped** | Counted by the plugin per test |
| **Collection errors** | Files pytest could not import. One error hides every test in the file |
| **Before / after** | The suite at stage 3 and at the end. `before` is never rewritten |

### Repair metrics

| Metric | Definition | Why it is defined this way |
|---|---|---|
| **Observations** | Failing tests the arm was given | The denominator candidates below |
| **Skipped as not repairable** | Diagnosed `production_bug` or `environment_dependency` | Refusing to edit a test over a real source defect is *correct*; counting it as a miss would penalise the judgement we want |
| **Repairable** | observations − skipped | |
| **Fix rate (of repairable)** | fixed ÷ repairable | The headline. Excludes correct refusals |
| **Fix rate (of all)** | fixed ÷ observations | The pessimistic reading |
| **Fix rate (of attempted)** | fixed ÷ observations where the model was actually consulted | The baseline cannot attempt a file-scoped failure at all; this stops that counting against it |
| **Never attempted** | Observations where no model call was made | Structural inability, not failure |
| **Mean / median attempts per fix** | Rungs used before success | Median matters: one test taking four rungs skews the mean |
| **Regressions introduced** | Fixes that broke a previously-passing test | Should be zero; a non-zero value is a defect, not a trade-off |
| **Weakening rate** | weakened ÷ fixed | How often a "fix" made the test assert less |
| **Cache hits** | Repairs that reused a proven strategy | Measures how repetitive real failures are |

### Cost metrics

| Metric | Definition |
|---|---|
| **Prompt / completion tokens** | From the API's usage field. For reasoning models, completion includes reasoning tokens |
| **Model calls** | Round trips. Two arms can cost the same while one needed three times the calls |
| **Cost (USD)** | tokens × the model's rate |
| **Cost / tokens / calls / seconds per fix** | The above ÷ fixes. The comparable figures across arms |

### Coverage metrics

| Metric | Definition |
|---|---|
| **Line coverage** | covered statements ÷ total statements |
| **Branch coverage** | covered branches ÷ total branches. Always the lower and more honest number |
| **Statements** | Total statements measured |

### Mutation metrics

| Metric | Definition |
|---|---|
| **Total** | Mutants generated |
| **Scored** | Mutants a verdict was reached on |
| **Unscored** | Errored, or out of budget. No verdict |
| **Killed** | Mutants that made at least one test fail |
| **Survived** | scored − killed |
| **Mutation score** | killed ÷ **scored** |
| **Newly killed** | Survivors killed by a test AUTEF then wrote |
| **Verified killer tests** | Kept only if they pass clean *and* fail mutated |
| **Excluded** | Already-failing tests left out of scoring, named individually |

### Comparison metrics

| Metric | Definition |
|---|---|
| **Paired counts** | Per test: both fixed / v2 only / v1 only / neither |
| **Discordant pairs** | v2-only + v1-only. The only ones McNemar uses |
| **p-value** | Exact two-sided McNemar. Exact rather than chi-square because the counts are small, which is exactly where the approximation misleads |

> **Sample-size note.** The exact test needs at least **6 discordant pairs all
> favouring v2** before p < 0.05 is attainable at all (5 gives 0.0625). One
> small repository cannot supply that, which is why the sample is four projects
> with faults seeded into each.

---

## 13. The evaluation harness

Real repositories mostly pass, so there is usually nothing to repair and
nothing to compare. The harness creates comparable work.

**`eval/faults.py`** — seeds known faults into passing tests, deterministically:

| Kind | What it does | Expected diagnosis |
|---|---|---|
| `broken_import` | breaks a module-level import | `import_error` |
| `wrong_expected` | changes an expected value | `assertion_mismatch` |
| `wrong_patch_target` | repoints a `mock.patch` | `mock_misconfiguration` |
| `bad_signature` | adds or removes an argument | `api_misuse` |
| `broken_setup` | breaks a fixture or `setUp` | `fixture_setup_error` |

Because the fault is known, the diagnosis can be scored against ground truth —
not just "was it fixed" but "was it understood".

> **File-scoped faults are separated deliberately.** `broken_import` and
> `broken_setup` take out every test in the file: seeding one alongside three
> others gives *one* observation, not four, and silently destroys the other
> three. They also happen to be exactly what v1 cannot attempt, so mixing them
> in hands v2 a margin it did not earn on repair quality. They are measured in
> a separate manifest and reported apart.

**`eval/baseline.py`** — v1's approach on v2's stack: one generic prompt, one
attempt, no diagnosis, no verification. Same runner, same parser, same
accounting, so a difference is attributable to the method rather than to the
plumbing.

**`eval/benchmark.py`** — runs the sample. Seeds faults, snapshots a pristine
copy *after* seeding so both arms start identically, runs each arm, restores.
Records provenance: model, effort, seed, framework commit, and each project's
pinned revision.

**`eval/compare.py`** — pairs the results test by test and computes McNemar.

**`eval/metrics.py`** — aggregation and the Markdown table. Refuses to present
a table of zeros as a result when no model call succeeded.

---

## 14. The web interface

`http.server` from the standard library, one page, nine buttons. No framework
on either side.

- A sign-in gate (a demonstration gate, not a security boundary — it binds to
  localhost by default)
- Nine stage buttons, each showing whether it calls the model, and *why* it
  cannot run if it cannot
- Generated test code shown as collapsible per-test blocks
- Failing code shown with the error line highlighted
- Downloadable HTML report, JSON, and a zip of the working copy

A stage that was asked for and did not happen is marked and explained. It used
to look identical to a stage nobody asked for.

---

## 15. How to run it

```bash
# Check a project without spending anything (no model calls)
autef2 check https://github.com/tkem/cachetools

# Measure coverage and mutation, also free — the zeros switch off
# everything that writes a test
autef2 run <url> --coverage --mutation \
    --max-tests 0 --max-coverage-files 0 --max-survivors 0 --max-mutants 25

# The full nine stages
autef2 run <url> --all-phases

# The web UI
autef2 web --port 8000

# The benchmark
autef2 bench benchmarks/manifest.json            # repair comparison
autef2 bench benchmarks/manifest.json --enhance  # + coverage and mutation
```

On Windows without an install, `autef2.bat` sets `PYTHONPATH` and forwards
everything; `autef2.sh` is the POSIX twin.

---

## 16. Measured results

### The sample, measured free

No model calls. Seed 1337. Pinned commits.

| Project | Lines | Layout | Tests | Line cov | Branch cov | Mutation | Survivors |
|---|---:|---|---:|---:|---:|---:|---:|
| keleshev/schema | 988 | package | 120 | 99% | 98% | **100%** (25/25) | 0 |
| tkem/cachetools | 1,639 | src | 333 | 99% | 99% | **83%** (20/25) | 4 |
| andialbrecht/sqlparse | 4,363 | package | 507 | 98% | 91% | **80%** (20/25) | 5 |
| mahmoud/boltons | 17,389 | package | 519 | 71% | 59% | **40%** (10/25) | 15 |

Both measures fall monotonically with project size. That is the argument for
sampling by size rather than reporting one project.

**cachetools makes the case for stage 8 existing:** 99% line *and* branch
coverage, and 4 mutants in 25 still survive. Every line runs; four changes to
what those lines do go unnoticed.

### A full nine-stage run

`keleshev/schema`, all phases, gpt-5.6-sol at low effort:

| | Suite | Coverage | Mutation | Cost | Time |
|---|---|---|---|---|---|
| Before | 155 passed, 44 failed | 99% → 90% | 83%, gated | $3.42 | 26 min |
| After | **158 passed, 0 failed** | **99% → 100%** | **100%**, 12/12 | **$0.34** | **3 min** |

The "before" column is the same code with one defect present: generated files
were validated in isolation and not checked against the rest of the suite. One
generated test called `importlib.reload` on the module under test, which
rebinds every class in it, and 44 of schema's own tests broke. The repair loop
then diagnosed that wreckage as production bugs in schema's source.

---

## 17. Limitations, causes, and what would fix them

Stated plainly, with the cause rather than just the symptom.

### 17.1 Generated tests are guesses, and some are wrong

**Limitation.** A generated test asserts what the model believes the code
should do. Sometimes it is wrong, and the repair loop then spends money
reconciling a wrong expectation with correct code.

**Cause.** The model never sees the code *run*. It reads source and predicts
behaviour. For a function returning a number that is usually fine; for one
returning an exactly-formatted string it is guesswork. This is why
python-tabulate was rejected from the sample — its tests must predict precise
string formatting.

**Improvement.** A *characterization* mode: execute the function on generated
inputs, record what actually comes back, and write the assertion from the
observation rather than the prediction. This changes the meaning of the test —
it pins current behaviour rather than intended behaviour — so it would need
labelling as such in the report. It would also let the repair loop obtain a
value it does not have, which no current rung can do: every rung reasons from
whatever the failing assertion happened to print.

### 17.2 Reasoning models are not reproducible

**Limitation.** Two identical runs can give different numbers.

**Cause.** `temperature = 0.0` is *requested and refused*. Reasoning models
accept only their default temperature, so the parameter is dropped and sampling
happens at temperature 1. No seed parameter is sent either.

**Improvement.** Short of provider support for seeded reasoning, the honest
answer is to report a distribution rather than a point: run each configuration
n times and give mean and spread. `benchmark.json` already records model,
effort and pinned commit so a figure can at least be attributed.

### 17.3 Mutation testing is slow, and the sample is small

**Limitation.** 25 mutants on boltons takes three minutes; a statistically
comfortable sample of several hundred would take hours.

**Cause.** Each mutant requires a full fail-fast suite run. Cost is
`mutants × suite runtime`, and nothing narrows the tests run per mutant.

**Improvement.** *Coverage-guided mutant selection*: record per-test line
coverage once, then for each mutant run only the tests that execute the mutated
line. On a large project that is typically a handful of tests rather than five
hundred — plausibly a 10–50× speedup, which turns a 300-mutant run from hours
into minutes. This is the single highest-value performance change available.

### 17.4 Equivalent mutants are not detected

**Limitation.** Some surviving mutants cannot be killed by any test, because
the mutation does not change behaviour. `maxsize=128` → `129` is
indistinguishable to any test storing fewer than 128 items. These depress the
score without indicating a real gap.

**Cause.** Detecting semantic equivalence is undecidable in general. No
mutation tool solves it.

**Improvement.** Not a solution but a large mitigation: **classify** survivors
rather than only counting them. Constants used as tuning parameters, platform
branches, and logging arguments are recognisable heuristically and could be
labelled *likely equivalent* in the report, with the score given both ways.

### 17.5 Platform-dependent code cannot be mutated usefully

**Limitation.** `if sys.platform == "win32"` branches produce mutants that
cannot be killed on one machine. appdirs was rejected from the sample for this:
18 of 20 mutants were unkillable platform branches.

**Cause.** One operating system per run.

**Improvement.** Detect platform guards during mutant collection and either
exclude them or label them. Running the matrix in CI across operating systems
would solve it properly, at proportionate cost.

### 17.6 Only Python

**Limitation.** Nothing else is supported.

**Cause.** Deep, deliberate coupling to Python: `ast` for chunking, patching
and mutation; pytest for execution; `coverage.py` for measurement.

**Improvement.** The *architecture* is language-agnostic — diagnose, select,
patch, verify has nothing Python-specific about it. A second language would
need a new runner, a new AST layer and a new coverage tool behind the same
interfaces. That is a substantial project, not an extension.

### 17.7 The comparison against v1 is a reimplementation

**Limitation.** The baseline arm is v1's *method* rebuilt on v2's stack, not
v1's code.

**Cause.** v1 only runs on its own hardcoded application, so it cannot be
pointed at any other project. There is no way to run v1 itself across a sample.

**Improvement.** State the protocol explicitly and defend it: the baseline
reproduces v1's prompt, single attempt, absence of diagnosis and absence of
verification, on identical infrastructure, so any difference is attributable to
the method. As supporting evidence, run both the real v1 and the reimplemented
baseline on v1's own application and show they agree — that validates the
reimplementation, which is the part open to challenge.

### 17.8 Generated tests cannot yet be trusted unreviewed

**Limitation.** The report says so explicitly: "written against observed
behaviour and reviewed by no one".

**Cause.** No oracle. The framework cannot know intended behaviour; it can only
read code and infer.

**Improvement.** Rank generated tests by confidence — agreement between
multiple samples, closeness to an existing test's style, whether the asserted
value appears in a docstring — and present the low-confidence ones for review
rather than mixing all of them into the suite unmarked.

### 17.9 Cost scales with project size and model

**Limitation.** A full run on a large project with generation enabled can cost
several dollars and take half an hour.

**Cause.** Every stage that writes a test is one or more model calls, and a
reasoning model bills its thinking as output tokens.

**Improvement.** The signature cache already avoids re-diagnosing identical
failures. Beyond that: batch several failures into one call where their context
overlaps, and use a cheaper model for the mechanical rungs (fixing an import)
while reserving the expensive one for the hard judgement (is this a production
bug?). A two-model pipeline is a straightforward extension of the existing
per-strategy structure.

### 17.10 Repair can only edit the test

**Limitation.** AUTEF never edits source code, so a genuine source bug is
declined rather than fixed.

**Cause.** Deliberate. Editing source to make a test pass is how a framework
destroys the evidence that something is wrong.

**Improvement.** Not "fix it" but *report it better*: when `production_bug` is
diagnosed with high confidence, produce a minimal reproduction and a suggested
patch as a **proposal for a human**, clearly separated from anything applied
automatically. The information is already there; only the presentation is
missing.

---

## 18. Glossary

**Arm** — one side of a comparison. `baseline` (v1's method) or `autef2`.

**Collection error** — pytest could not import a test file. Hides every test in
it, which is why file-scoped faults are measured separately.

**Discordant pair** — an observation one arm fixed and the other did not. The
only ones McNemar uses.

**Equivalent mutant** — a mutation that does not change behaviour, so no test
can kill it.

**Killed / survived** — whether the suite noticed a mutant.

**Ladder** — the ordered strategies for one root cause, cheapest first.

**McNemar's test** — a paired significance test for before/after binary
outcomes on the same subjects. Appropriate here because both arms see the same
failing tests.

**Mutant** — one deliberately modified copy of the source.

**Mutation score** — killed ÷ scored.

**Node id** — pytest's identifier for a test, e.g.
`tests/test_x.py::TestClass::test_method`.

**Quarantine** — removing an AUTEF-authored test that could not be repaired,
preserving it in a non-collected sidecar file.

**Root cause** — one of ten categories of why a test failed.

**Rung** — one step on a ladder.

**Signature** — a hash of a failure's *shape*, with literals and paths scrubbed,
so the same defect across many tests collapses to one cache key.

**Weakening** — a "fix" that makes a test assert less than it did.

---

*AUTEF v2. Generated tests are a starting point, not a specification.*
