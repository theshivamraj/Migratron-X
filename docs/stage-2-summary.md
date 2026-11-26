# Stage 2 Summary — Polyglot Sandbox & Execution Harnesses

**Commit:** `feat(stage-2): dockerized polyglot sandbox, harnesses, and comparator`

## What Stage 2 Solves
Stage 2 provides an **isolated, deterministic, polyglot execution environment** and a **migration-aware differential comparator**. Instead of trusting that migrated code merely compiles, the pipeline can run identical test cases side-by-side against legacy and migrated implementations across 10 languages and compare return values, exceptions, mutated arguments, receiver state (`self_after`), and `stdout`.

## Key Components & Data Flow
1. **Docker Images (`sandbox/images/`, `sandbox/build_images.py`):**
   Nine language runtime images (`py27`, `py3`, `node18`, `java17`, `go121`, `gcc`, `dotnet7`, `rust`, `octave`) built locally under `acm-sandbox/<name>`.
2. **Host-Side Executors (`sandbox/executor.py`, `sandbox/polyglot.py`):**
   - `executor.py` handles Python (`run_cases`), Java (`run_java_cases`), and full test suites (`run_suite`) inside hardened, network-less containers (`--network none`, `--cap-drop ALL`, `--security-opt no-new-privileges`, `--pids-limit`, `--memory`, `--cpus`, `--read-only`).
   - `polyglot.py` generalizes `run_cases(language, code_dir, cases, ...)` across all languages in `langs/catalog.py`, dispatching to either reflective harnesses or generated drivers (`drivers.py`, `drivers_c.py`).
3. **Language Harnesses (`sandbox/harness/`):**
   - **Reflective:** `runner.py` (Python 2.7 & 3.x), `AcmHarness.java` (Java 17), `csharp/AcmHarness.cs`, `node/acm_harness.js`, `octave/acm_harness.m`, `go/acm_harness_test.go.tmpl`.
   - **Generated Drivers:** `drivers.py` and `drivers_c.py` parse target signatures (via tree-sitter) and emit typed literal drivers for `rust`, `cpp`, and `c`.
   - Every harness emits a uniform `__HARNESS_RESULT__<JSON>` record with type-tagged values (`{"t": ..., "v": ...}`), exception hierarchies, `args_after`, `self_after`, and `stdout`.
4. **Differential Comparator (`sandbox/compare.py`):**
   - `compare_results(legacy, migrated, profile=...)` compares two harness records using profiles (`strict`, `py2to3`, or `cross:<source>-><target>`).
   - Resolves cross-language differences via `langs/` (e.g., matching `ValueError` and `IllegalArgumentException` under the `value` error category, normalizing field/class names via `norm_name()`, and flagging non-equivalent vs. hazard-note differences).
5. **Verification & Logging (`sandbox/logs.py`, `sandbox/acceptance.py`, `sandbox/polyglot_verify.py`, `sandbox/rtb_smoke.py`, `sandbox/examples/`):**
   - Structured timestamped run logs under `logs/` (`ACM_LOG_DIR` override).
   - End-to-end acceptance suite (`python -m sandbox.acceptance`) verifying interpreters, differential bug detection, container isolation (OOM, fork-bomb, read-only code, no network), determinism, and RepoTransBench smoke tests.

## How It Plugs Into Other Stages
- **Consumes Stage 1 (`langs/`):** Uses `langs.get()` and `Language.categories_of()` in `compare.py` (`resolve`, `profile_for`, `exception_matches`) and matches `harness` / `toolchain` names from `langs/catalog.py`.
- **Feeds Stage 6–8 (`layer1/` & `layer2/`):** `layer2/servers/sandbox.py` exposes `run_cases`, `run_suite`, and `differential` as MCP tools for the Executor, Repair, and Verdict agents.
