 ci-github-actions-demo

A small demo project showing how to use GitHub Actions for continuous integration (CI).

Project files
File	Description
main.py	Contains a simple add(a, b) function.
test_main.py	Unit tests for add, written with Python's unittest framework.
.github/workflows/	The GitHub Actions workflow definitions.
Workflows
1. check code (Task 1)
Trigger: every push to the main branch.
Steps: check out the code, then print Hello, CI with GitHub Actions!.
2. Check and Test Code (Tasks 2 and 4)
Trigger: every push to the main branch.
Steps:
Check out the code.
Set up Python with actions/setup-python@v4.
Install dependencies (upgrade pip, and install requirements.txt if it exists).
Run the tests with python -m unittest -v.
Run main.py.
Matrix build: the job runs in parallel on Python 3.7, 3.8, 3.9 and 3.10 using strategy.matrix, so the code is verified on every version.
Runner: ubuntu-22.04 is used instead of ubuntu-latest, because older Python versions (3.7 / 3.8) are not available on the newest Ubuntu images.
3. Scheduled Build (Task 3)
Trigger: a daily schedule at midnight UTC (cron: "0 0 * * *"). It can also be started manually via workflow_dispatch.
Steps: check out the code, then print Scheduled build completed successfully!.
Running locally
bash
python3 main.py              # prints 5
python3 -m unittest -v       # runs the tests
Viewing results

Open the Actions tab of the repository on GitHub to see every run, its logs, and whether it passed (green check) or failed (red X).
