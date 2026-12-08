# ci-github-actions-demo

A small demo project showing how to use GitHub Actions for continuous integration (CI).

## Project files

| File | Description |
|------|-------------|
| `main.py` | Contains a simple `add(a, b)` function. |
| `test_main.py` | Unit tests for `add`, written with Python's `unittest` framework. |
| `.github/workflows/` | The GitHub Actions workflow definitions. |

## Workflows

### 1. Check Code (Task 1)
- **Trigger:** every push to the `main` branch.
- **Steps:** check out the code, then print `Hello, CI with GitHub Actions!`.
- **Runner:** this is the workflow that runs on the self-hosted runner (see below).

### 2. Check and Test Code (Tasks 2 and 4)
- **Trigger:** every push to the `main` branch.
- **Steps:**
  1. Check out the code.
  2. Set up Python with `actions/setup-python@v4`.
  3. Install dependencies (upgrade `pip`, and install `requirements.txt` if it exists).
  4. Run the tests with `python -m unittest -v`.
  5. Run `main.py`.
- **Matrix build:** the job runs in parallel on Python **3.7, 3.8, 3.9 and 3.10**
  using `strategy.matrix`, so the code is verified on every version.
- **Runner:** `ubuntu-22.04` is used instead of `ubuntu-latest`, because older
  Python versions (3.7 / 3.8) are not available on the newest Ubuntu images.

### 3. Scheduled Build (Task 3)
- **Trigger:** a daily schedule at midnight UTC (`cron: "0 0 * * *"`).
  It can also be started manually via `workflow_dispatch`.
- **Steps:** check out the code, then print `Scheduled build completed successfully!`.

## Running locally

```bash
python3 main.py              # prints 5
python3 -m unittest -v       # runs the tests
```

## Viewing results

Open the **Actions** tab of the repository on GitHub to see every run,
its logs, and whether it passed (green check) or failed (red X).

## Self-hosted runner

A self-hosted runner is a machine you own (here: a local Ubuntu machine) that
runs workflow jobs instead of GitHub's cloud runners.

### Setup process

1. In the repository go to **Settings → Actions → Runners → New self-hosted runner**.
2. Select **Linux** and the **x64** architecture.
3. Run the commands that GitHub shows on that page, in the terminal of the machine:
   ```bash
   mkdir actions-runner && cd actions-runner
   curl -o actions-runner-linux-x64.tar.gz -L <URL shown by GitHub>
   tar xzf actions-runner-linux-x64.tar.gz
   ./config.sh --url https://github.com/tomerrusso/ci-github-actions-demo --token <TOKEN shown by GitHub>
   ```
   During `config.sh`, accept the default runner group, name and labels
   (`self-hosted`, `Linux`, `X64`), and the default work folder.

   > If `./run.sh` fails with an error about a missing ICU package (`libicu`), install the
   > dependencies first with `sudo ./bin/installdependencies.sh`, then run `config.sh` again.
4. Start the runner:
   ```bash
   ./run.sh
   ```
   The terminal shows `Listening for Jobs`, and the runner appears as **Idle**
   under Settings → Actions → Runners.

> The registration token is short-lived and secret, so it is not stored in this repository.

### Workflow using the runner

I chose the **Task 1 workflow (Check Code)** and changed its `runs-on` line so it runs on
the self-hosted runner instead of GitHub's cloud runner:

```yaml
name: Check Code

on:
  push:
    branches:
      - main

jobs:
  hello:
    runs-on: self-hosted   # was: ubuntu-latest
    steps:
      - name: Check out the code
        uses: actions/checkout@v4

      - name: Print greeting
        run: echo "Hello, CI with GitHub Actions!"
```

`runs-on: self-hosted` makes GitHub send the job to our own machine.
After pushing to `main`, the **Actions** tab shows the run, and the runner's terminal prints
`Running job` and `Job ... completed with result: Succeeded`.
All the other workflows still run on GitHub-hosted runners.

### Notes
- The runner must be running (`./run.sh`) for jobs to start; otherwise they stay queued.
- Stop it with `Ctrl+C`. To run it as a background service: `sudo ./svc.sh install && sudo ./svc.sh start`.
- Use self-hosted runners only with trusted code. In public repositories, pull requests
  from forks could run code on your machine.
