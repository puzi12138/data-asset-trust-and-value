# Data Asset Trust and Value

**English** · [简体中文](README.zh-CN.md)

This project evaluates the trustworthiness of data assets and their value for a specific task.

It asks two questions. How reliable, complete, and traceable is the evidence behind the data? What benefit can the data deliver for a given task, model, and budget? The tools report trustworthiness, task fit, and measured utility separately so that a single score does not obscure the distinctions.

## Project structure

| Directory | Purpose |
|---|---|
| `src/data_asset_poc/assessment/` | Bind assets to their members, audit datasets across seven dimensions, check evidence eligibility, select data, and calculate value |
| `src/data_asset_poc/task_verification/` | Interpret tasks independently, check contract consistency, verify answers, authorize tasks, and enforce a shared evidence policy |
| Service modules in `src/data_asset_poc/` | APIs for data delivery, trust audits, task measurements, visual evidence, and joint evaluation of the same asset version |
| `frontend/` | Vue and TypeScript workbench, asset catalog, and interfaces for assessing trust and value |
| `scripts/` | Common service entry point, engineering checks, and training under resource supervision |
| `tests/` | Tests for algorithms, APIs, and edge cases, including dummy workers that perform no training |

## Setup and checks

Use Python 3.10, the version used for verification. We recommend installing the dependencies in a dedicated virtual environment.

If you are picking up existing work on another Windows computer, start with the [Windows handoff guide](docs/WINDOWS_HANDOFF.md). It lists the checks you can run on `main` without training, the pull request containing the external experiment tools, and where to resume each of the four experiments.

```sh
python -m venv .venv
# Activate the virtual environment before running the next commands.
python -m pip install -r requirements.txt
python scripts/check_engineering.py --suite core
```

The web service has its own dependency list. The current API models require Pydantic 1.

```sh
python -m pip install -r requirements-web.txt
python scripts/check_engineering.py --suite web
python scripts/serve.py --help
```

Create a new, empty workspace outside the source tree and start the local service.

```sh
python scripts/serve.py init --workspace ../data-asset-runtime --port 8040
python scripts/serve.py run --config ../data-asset-runtime/consumer.json --port 8040
```

Initialization does not import research data or contact external services. The workspace stores the local runtime identity and configuration. Keep it out of version control. Configure registration, delivery nodes, and task inputs separately. Build the frontend as described below before serving the web interface.

The resource supervisor currently supports Windows Job Objects. The following checks use dummy workers that perform no training to test handshakes, timeouts, process cleanup, and budget limits. The supervisor has yet to be verified on other operating systems.

```sh
python -m pip install -r requirements-training.txt
python scripts/check_engineering.py --suite resources
```

## Frontend

Use Node.js 18 or later and a version of pnpm that supports the lockfile format.

```sh
cd frontend
pnpm install --frozen-lockfile
pnpm test
pnpm typecheck
pnpm build
```

The development server forwards `/api` requests to `127.0.0.1:8040`. Both the service and the frontend bind only to the local machine. See `scripts/serve.py --help` for configuration options.

## Data and runtime requirements

The repository contains source code and software test fixtures. Runtime data, models, private keys, personal information, and research results are excluded from the source release. Test fixtures verify software behavior and cannot substantiate training outcomes or real-world certification claims.

Services, evidence, and task measurements that have yet to be configured remain unavailable or unevaluated. Supply data you have permission to use and an explicit task configuration. Missing evidence cannot count as a pass. The training entry point requires an input manifest, a frozen code version, member isolation, and a resource preflight check. By default, it neither starts training nor downloads models or data.

The per-record reference coverage endpoint is currently disabled. Its compatibility response does not indicate a completed content audit. You can independently register new evidence, run a general trust audit, or perform a joint evaluation of the same asset version.

Hash bindings establish that bytes and versions match. They cannot establish that the content is true. The tools report agreement with a reference separately from independent fact-checking. Data value depends on the task, model, and budget. Passing software tests alone cannot establish real training gains or show that a prediction target has been met.

Protocol identifiers, field names, signatures, and digests are tied to exact versions. Recreate existing external receipts through the current interface. Editing the text alone cannot produce a verified receipt.

Package managers fetch third-party dependencies under their respective licenses. The repository excludes installed dependency directories.

## Contributing compute resources

The community experiment tools are available on `main`. See PR #18 for the external classification and regression tools. Use the commit specified in the issue for each experiment. The repository does not yet include a code license. See the [publication notes](docs/PUBLICATION_BOUNDARY.md) for data sources and the scope of the public release.

The first batch covers Spambase, Concrete, Wine, Auto MPG, Ionosphere, and Airfoil Self-Noise, each with three fixed seeds. Classification uses logistic regression, and regression uses ridge regression. Selection baselines include a random forest (RF) working with the same information. Regression experiments also include conditional Monte Carlo Data Shapley. The evaluation data are public, so these experiments make no claim of blind testing on a hidden dataset. See the [task matrix](docs/EXPERIMENT_TASK_MATRIX.md) and [contributing guide](CONTRIBUTING.md).

Install the separate dependencies for CPU experiments, prepare and check the data, then run one seed.

```powershell
py -3.10 -m venv .venv
$Python = (Resolve-Path .venv\Scripts\python.exe).Path
& $Python -m pip install -r requirements-experiments.txt
& $Python scripts/experiments/check_env.py
& $Python scripts/experiments/prepare_data.py --task-id EXP-03 --seed 1103 --output ../community-data
& $Python scripts/experiments/run_task.py --task-id EXP-03 --seed 1103 --data-dir ../community-data --output ../community-results --max-workers 1 --timeout 300 --device cpu --dry-run
# Run the next command only if the dry run reports DRY_RUN_READY and exits with code 0.
& $Python scripts/experiments/run_task.py --task-id EXP-03 --seed 1103 --data-dir ../community-data --output ../community-results --max-workers 1 --timeout 300 --device cpu
```

Each run directory has a unique `run_id`. Before submitting, use a trusted version of the verifier to recompute the result.

```powershell
& $Python scripts/experiments/verify_result.py --result path/to/run-directory --data-root ../community-data --output ../verification-report.json
```

The current contributor experiments and CI target 64-bit Windows 10 and 11. Use PowerShell, Python 3.10, and Git. Follow the [step-by-step Windows runbook](docs/EXPERIMENT_RUNBOOK.md) or the full instructions in the issue for your experiment. CPU workers run sequentially by default. A full run requires at least 1.5 GiB of available memory at startup. We recommend reserving 4 GiB. No GPU is required. The repository retains earlier Linux and macOS implementations, but this round excludes both platforms from execution and acceptance testing.

Results use JSON and CSV with linear model parameters that allow independent recomputation. The format excludes pickle. The verifier reports `REPRODUCED` when the numerical checks pass. Scientific acceptance still requires independent review by a maintainer. Keep records of failures, timeouts, and negative results. Contributors do not need the full local project, personal information, or internal credentials. Keep large results out of `main` and follow the [result submission guide](docs/RESULT_SUBMISSION.md) for storage and submission.
