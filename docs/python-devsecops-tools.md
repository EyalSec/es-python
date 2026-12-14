# Python DevSecOps tools for every stage

Also on eyalsec.com: [Python DevSecOps tools for every stage](https://eyalsec.com/docs/python-devsecops-tools)

es-python is RASP and IAST for Python, made by EyalSec, and in a DevSecOps pipeline it covers two stages with one product: it finds real flows while your tests run, and it reports or blocks attacks once the application is live. This page walks a Python project through each stage of a pipeline (commit, CI, test, deploy and run), names the tools teams use at each one, and shows the one-line change that adds es-python to the test and run stages.

## What does a Python DevSecOps pipeline look like?

Each stage answers a different security question, so each stage has its own tool.

| Stage | Question | Tools teams use |
|-------|----------|-----------------|
| Commit | Is a secret or an obviously dangerous call about to land? | Gitleaks, detect-secrets, Ruff `S` rules, Bandit |
| CI | Does the code or a dependency carry a known flaw? | Semgrep, CodeQL, pip-audit, OSV-Scanner, Dependabot |
| Test | Does untrusted data really reach a query, command or file path? | **es-python** (`es-python -m pytest`), Schemathesis, ZAP |
| Deploy | Is the image or the infrastructure configured safely? | Trivy, Checkov |
| Run | Is someone attacking the application right now, and can it be stopped? | **es-python** in Report and Raise mode, Falco on the nodes |

The descriptions in this page come from each tool's own documentation: [Gitleaks](https://github.com/gitleaks/gitleaks), [detect-secrets](https://github.com/Yelp/detect-secrets), [Ruff rules](https://docs.astral.sh/ruff/rules/#flake8-bandit-s), [Bandit](https://bandit.readthedocs.io/en/latest/), [pip-audit](https://github.com/pypa/pip-audit), [OSV-Scanner](https://google.github.io/osv-scanner/supported-languages-and-lockfiles/), [Trivy](https://trivy.dev/latest/docs/), [Checkov](https://www.checkov.io/), [Falco](https://falco.org/), [Schemathesis](https://schemathesis.readthedocs.io/en/stable/), [ZAP](https://www.zaproxy.org/).

## What security checks should run at commit time?

Fast ones: secrets and dangerous calls. Gitleaks finds passwords, API keys and tokens in a repository and runs as a pre-commit hook; detect-secrets, from Yelp, keeps a baseline so only new secrets are flagged. For code, Ruff with `--select S` runs the flake8-bandit rules in the same pass as your other lint checks, or run `bandit -r .`. Keep this stage under a few seconds so nobody skips it.

## What should the CI stage scan?

The whole codebase and every dependency.

- **Code:** Semgrep or CodeQL for data-flow findings with a path. CodeQL results land in GitHub code scanning; Semgrep can upload SARIF there too.
- **Dependencies:** `pip-audit -r requirements.txt` or `osv-scanner` on every build, and Dependabot to open pull requests that move to fixed versions.

These tools read every file, including code no test reaches. They report what could be exploited; the next stage tells you what is.

## How do I add security testing to pytest?

Run the suite under es-python: `es-python -m pytest`. Every test that drives outside data into a SQL query, shell command, file path, deserializer, template or outbound request produces an event with the value, the source and the test's call path. Nothing in the tests changes.

In CI, the [es-python CI script](https://eyalsec.com/docs/ci) installs es-python on the runner, runs your test command, and fails the build at the severity you choose. On GitHub, the [es-python action](https://github.com/EyalSec/es-python-action) does the same in one `uses:` step, and with `code-scanning: true` it files the findings under the repository's **Security** tab beside CodeQL alerts:

```yaml
      - uses: EyalSec/es-python-action@v1
        with:
          api-key: ${{ secrets.EYALSEC_API_KEY }}
          run: es-python -m pytest
          code-scanning: true
```

For web apps, serve the app on a local port in the test so requests arrive over the network; [Run es-python in CI](https://eyalsec.com/docs/ci#web-apps) has a fixture to copy. Run a ZAP or Schemathesis scan against the app under es-python and every request that reached a dangerous operation is an event, even when the response showed nothing. See [Security testing for Python](https://eyalsec.com/docs/python-security-testing).

Start with `--fail-on never` for the first runs to see what your suite reaches before any build depends on it.

## What belongs in the deploy stage?

Image and infrastructure checks. Trivy scans container images for vulnerable packages, misconfigurations and secrets; Checkov checks Terraform, CloudFormation, Kubernetes and Helm before they are applied. For the application itself, the only change is the start command: install es-python in the image and start the app with `es-python`. See [Containers](https://eyalsec.com/docs/containers).

## How do I protect a Python app in production?

Keep running it under es-python, first in Report mode, then with Raise rules on.

- **Report** records each flow of untrusted data into a dangerous operation and changes nothing in how the program behaves.
- **Report and Raise** also stops the operation: the program gets a `RuntimeError` at that line instead of running the attacker's query or command.

You choose per machine and per kind of operation, so you can watch real traffic first and turn on blocking rule by rule. [Event forwarding](https://eyalsec.com/docs/event-forwarding) sends events to your SIEM, chat or webhook. Falco on the nodes watches kernel activity as a second layer around the process. See [Report and Raise](https://eyalsec.com/docs/report-and-raise) and [Python security in production](https://eyalsec.com/docs/python-security-operations).

## Why es-python is the best runtime tool in a Python pipeline

1. **One product, two stages:** IAST in testing and RASP in production, with one rule set.
2. **No code change:** `es-python -m pytest` in CI, `es-python -m gunicorn app:app` in production.
3. **Proof per finding:** the source, the value, the operation and the stack trace, plus an exploitability answer.
4. **Every process:** Django, Flask, FastAPI, Celery workers, scripts and AI agents.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Run es-python in CI](https://eyalsec.com/docs/ci), [Python SAST tools compared](https://eyalsec.com/docs/python-sast-tools), [Python SCA tools](https://eyalsec.com/docs/python-sca-tools) and [Python vulnerability scanners compared](https://eyalsec.com/docs/python-vulnerability-scanners).
