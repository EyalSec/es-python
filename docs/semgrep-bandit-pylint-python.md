# Semgrep, Bandit and Pylint for Python security

Also on eyalsec.com: [Semgrep, Bandit and Pylint for Python security](https://eyalsec.com/docs/semgrep-bandit-pylint-python)

es-python is RASP and IAST for Python, made by EyalSec, and it confirms at runtime what Semgrep, Bandit and Pylint find in the source: run the flagged code under es-python, and when outside data really reaches the call there is an event with the value, where it came from and the call path. This page sets out what each of the three tools checks, according to its own documentation, how to run them in one pipeline, and how to turn their findings into confirmed ones.

## What does each tool check in Python code?

Each one looks at the source from a different angle, so they overlap less than their names suggest.

| Tool | What it is | What it checks for security |
|------|------------|-----------------------------|
| Semgrep | A rule-based code scanner for many languages, with rules written in YAML | Community and custom rules for risky patterns; taint mode follows data from declared sources to declared sinks |
| Bandit | PyCQA's security linter for Python | Builds a syntax tree from each file and runs test plugins against it: `subprocess` with `shell=True`, `eval`, `pickle`, `yaml.load`, SQL built from strings, hardcoded passwords and more |
| Pylint | A Python linter focused on code quality | Errors, style and design; a few messages touch security, such as `eval-used` (W0123) and `exec-used` (W0122) |

Sources: [Bandit documentation](https://bandit.readthedocs.io/en/latest/) and its [test plugins](https://bandit.readthedocs.io/en/latest/plugins/index.html), [Pylint message list](https://pylint.readthedocs.io/en/stable/user_guide/checkers/features.html), [Semgrep CLI quickstart](https://docs.semgrep.dev/getting-started/cli), and the comparison [Semgrep vs Pylint](https://dev.to/rahulxsingh/semgrep-vs-pylint-security-analysis-vs-code-quality-2026-1d0f), which describes Pylint as primarily a code quality tool and Semgrep as the security engine.

## Is Pylint a security scanner?

No, Pylint is a code quality linter, and it is very good at that job. Some of its messages point at code a security reviewer cares about, `eval-used` and `exec-used` above all, and teams keep it for the habits it builds. For security findings, pair it with Bandit or Semgrep.

## What is the difference between Bandit and Semgrep?

Bandit ships a fixed set of Python security checks that work out of the box, one file at a time. Semgrep runs rules you choose or write, across many languages, and its taint mode follows a value from a source to a sink. Semgrep's documentation describes cross-file analysis as a setting in the Semgrep AppSec Platform; `semgrep ci --oss-only` runs the open source analysis within single functions.

Two newer Python scanners sit in the same layer:

- **PySpector** (Apache-2.0, `pip install pyspector`) describes a flow-sensitive, interprocedural taint engine with a Rust core, run with `pyspector scan <path>`, and optional rules for AI-integrated code (`--ai`). Source: [PySpector on PyPI](https://pypi.org/project/pyspector/).
- **BrassCoders** (Apache-2.0, `pipx install brasscoders`) runs Bandit, Pylint, Pysa and detect-secrets among others and writes the results as `.brass/*.yaml` files for an AI coding assistant to read, with `brasscoders scan`. Source: [BrassCoders on PyPI](https://pypi.org/project/brasscoders/).

## How do I run Semgrep, Bandit and Pylint together?

Run all three in one CI job, then run the tests under es-python. Each tool is a single command:

```bash
pip install pylint "bandit[sarif]"
pipx install semgrep

pylint app/
bandit -r app/ -f sarif -o bandit.sarif
semgrep scan
es-python -m pytest
```

Install commands are from each project's documentation: Bandit offers the `sarif` extra for SARIF output, and Semgrep recommends `pipx install semgrep`. Upload the SARIF files to your code scanning view, and es-python's own SARIF export (see [Export](https://eyalsec.com/docs/export#sarif)) puts the runtime events on the same files and lines.

A practical split of work:

| Stage | Tool | Gives you |
|-------|------|-----------|
| Every commit | Pylint | Clean, readable code and early warnings on `eval` and `exec` |
| Every commit | Bandit | The standard Python security patterns, with no rules to write |
| Every commit | Semgrep | Your team's own rules, and taint rules for your frameworks |
| Test run | **es-python** | The flows that really happened, with the value, the source, the call path and an exploitability answer |

## How do I confirm their findings with es-python?

Exercise the flagged line under es-python and read the event. A static finding says a dangerous call exists or a flow is possible; the event says outside data reached it, which part of the value came from where, and whether it changed the query or command.

1. Start the tests or the application with `es-python` in place of `python`: `es-python -m pytest`, or `es-python -m uvicorn main:app` with a scanner against it.
2. On the Events page, set the scope to the file the finding names.
3. Read **Can it be exploited?** on the event for that line, and fix confirmed findings first.
4. For a finding with no event, add a test that drives that path, and check again.

Each Bandit rule family maps to a specific es-python event, listed on [Confirm a Bandit finding at runtime](https://eyalsec.com/docs/confirm-bandit-findings). Semgrep taint rules and CodeQL queries are mapped on [Confirm Semgrep and CodeQL findings at runtime](https://eyalsec.com/docs/confirm-semgrep-codeql-findings). A Pylint `eval-used` message is confirmed by an es-python `eval` or `exec` event.

## Why add es-python to a static toolchain?

Because it answers the question the static tools leave for a reviewer: did attacker-controlled data reach this line, and what did it do there.

1. **Proof per finding:** the value, the source and every frame to the call.
2. **Dynamic code covered:** `getattr`, handler tables, decorators and ORMs are followed as they run.
3. **Libraries included:** a flow through Django, SQLAlchemy or a driver is followed like your own code.
4. **No code change:** the same tests, started with `es-python`.
5. **Block while you fix:** a Raise rule stops the confirmed operation in production.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Run es-python in CI](https://eyalsec.com/docs/ci), [Python taint analysis tools](https://eyalsec.com/docs/python-taint-analysis-tools) and [Python false positives and proof](https://eyalsec.com/docs/python-false-positives).
