# Snyk and es-python in GitHub Actions

Also on eyalsec.com: [Snyk and es-python in GitHub Actions](https://eyalsec.com/docs/snyk-and-es-python-github-actions)

es-python is RASP and IAST for Python, made by EyalSec, and in GitHub Actions it is the IAST step: your test suite runs under it and the build fails when untrusted data reaches a SQL query, shell command, file path or deserializer. This page gives one workflow that runs Snyk on your Python dependencies and es-python on your tests, side by side, and shows how to read the two results together.

## What does each job check?

Snyk checks what you depend on; es-python checks what your code does with the data it receives. Together they answer both questions on every push.

| Question | Job |
|----------|-----|
| Does a package in `requirements.txt` have a known vulnerability? | Snyk (Snyk Open Source) |
| Did request data reach a SQL statement, a shell command, a file path or a deserializer while the tests ran? | es-python |
| Is the vulnerable function in a dependency actually called with outside data? | es-python, because it sees the call |
| Should this push fail? | Either one: Snyk on a severity threshold, es-python on findings at or above the severity you choose |

## How do I scan Python dependencies with Snyk in GitHub Actions?

Use Snyk's Python action with a `SNYK_TOKEN` repository secret. Snyk's documentation shows `snyk/actions/python@master` with the token passed in `env`, and `args: --severity-threshold=high` to check only high-severity issues. The action needs the dependencies installed to resolve them; with pip and a `requirements.txt` in the repository root, it runs `pip install -r requirements.txt` itself. Snyk Open Source reads `requirements.txt`, Pipfile and `Pipfile.lock`, `pyproject.toml` and `poetry.lock`, and `setup.py`.

The repository also publishes versioned variants such as `snyk/actions/python-3.12`, so the action's Python can match your project's.

Sources: [Snyk Python action](https://docs.snyk.io/developer-tools/snyk-ci-cd-integrations/github-actions-for-snyk-setup-and-checking-for-vulnerabilities/snyk-python-action), [snyk/actions on GitHub](https://github.com/snyk/actions) and [Snyk support for Python](https://docs.snyk.io/supported-languages/supported-languages-list/python). Snyk is also sold through [AWS Marketplace](https://snyk.io/partners/aws/), which lets AWS customers buy it on their existing AWS billing.

## How do I run my Python tests under es-python in GitHub Actions?

Add an `EYALSEC_API_KEY` repository secret (a full-access key from **Settings > API access**), set up the same Python your project uses, install the dependencies, and run the EyalSec CI script with your test command after `--`. The script installs es-python on the runner, runs the command under it, waits for the events and fails the job on findings at or above `high` by default. Each pipeline is one machine, named by you.

## The combined workflow

Save this as `.github/workflows/security.yml`. The two jobs run in parallel.

```yaml
name: security
on: [push, pull_request]

jobs:
  snyk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: snyk/actions/python@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high

  es-python:
    runs-on: ubuntu-24.04
    # One run at a time per machine: a second install would stop the first
    # run's es-python from reporting.
    concurrency:
      group: es-python-${{ github.repository }}
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.13"
      - run: pip install -r requirements.txt pytest
      - name: Tests under es-python
        env:
          EYALSEC_API_KEY: ${{ secrets.EYALSEC_API_KEY }}
        run: |
          curl -fsSL https://eyalsec.com/ci.sh -o es-python-ci.sh
          sh es-python-ci.sh run --machine ci-${{ github.event.repository.name }} \
            --distro ubuntu_24_04 --arch x86_64 \
            -- es-python -m pytest
```

The es-python job names `ubuntu-24.04` rather than `ubuntu-latest`, so the runner keeps matching `--distro ubuntu_24_04`. For the first few runs, add `--fail-on never` before `--`: the job prints the same summary and passes, so you can read what your suite reaches before the build depends on it.

## Can both results appear in the GitHub Security tab?

Yes. The [es-python action](https://github.com/EyalSec/es-python-action) replaces the `curl` step with one `uses:` step, and with `code-scanning: true` it files each run's findings under the repository's **Security** tab and on the pull request. Give the job `security-events: write`:

```yaml
  es-python:
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.13"
      - run: pip install -r requirements.txt pytest
      - uses: EyalSec/es-python-action@v1
        with:
          api-key: ${{ secrets.EYALSEC_API_KEY }}
          run: es-python -m pytest
          code-scanning: true
```

Snyk's documentation shows the matching step for its side: `args: --sarif-file-output=snyk.sarif` on the Snyk step with `continue-on-error: true`, then `github/codeql-action/upload-sarif@v3` with `sarif_file: snyk.sarif`. Each es-python alert names the operation, its CWE and the line in your repository, and **Show paths** draws the call path.

## How do I read the two results together?

Fix first what both report. A Snyk finding in a package that es-python also reports an event on is reachable: outside data from your tests reached that library's code. An es-python finding with no Snyk counterpart is a flaw in your own code or in how you call a library, shown on real input.

1. **Snyk only:** upgrade the package on your usual schedule, sooner when the finding is critical.
2. **es-python only:** fix the flow; the event shows the value, the source and every frame to the operation.
3. **Both:** fix it now.

Web request tests should send real requests to a server on a local port (pytest-django's `live_server`, or Uvicorn in a thread), so that the network source sees them. [Run es-python in CI](https://eyalsec.com/docs/ci#web-apps) has a ready fixture.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Snyk and Python runtime security](https://eyalsec.com/docs/snyk-python-runtime-security), [Run es-python in CI](https://eyalsec.com/docs/ci) and [Export](https://eyalsec.com/docs/export).
