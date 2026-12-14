# Python SAST tools compared side by side

Also on eyalsec.com: [Python SAST tools compared side by side](https://eyalsec.com/docs/python-sast-tools)

es-python is RASP and IAST for Python, made by EyalSec, and it is the runtime half of a Python SAST setup: it confirms which static findings attacker-controlled data really reaches. This page compares the static application security testing (SAST) tools Python teams use (Bandit, Ruff's security rules, Semgrep, CodeQL, Pysa, SonarQube and Snyk Code), explains what each kind of analysis finds, and shows how to turn a static finding into a confirmed one.

## What is SAST for Python?

SAST reads your source code without running it and reports places where a vulnerability is possible. For Python that means calls such as `os.system`, `subprocess` with `shell=True`, `eval`, `pickle.loads`, `yaml.load` and string-built SQL, and, in the deeper tools, data flows from a request parameter to one of those calls.

Static tools work at two depths:

| Depth | What it does | Tools |
|-------|--------------|-------|
| Pattern matching | Flags a dangerous call or construct wherever it appears | Bandit, Ruff `S` rules, Semgrep rules without taint |
| Taint analysis | Follows data from a declared source to a declared sink through the code | Semgrep taint mode, CodeQL, Pysa, Snyk Code |

Pattern matching is fast and fits in the editor and in pre-commit. Taint analysis reports fewer, more specific findings and takes longer.

## What are the best Python SAST tools?

Each tool below is widely used on Python and does its job well. The details come from each project's documentation, linked under the table.

| Tool | What it is | How it reads Python |
|------|------------|---------------------|
| Bandit | PyCQA's security linter | Builds a syntax tree for each file and runs security plugins against it, one plugin per rule family (B1xx to B7xx) |
| Ruff `S` rules | Ruff's port of the flake8-bandit rules, under the `S` prefix | The same rule families inside a fast linter you may already run |
| Semgrep | Rules written as code patterns, with a taint mode | Taint mode within a function in the Community Edition; cross-file data flow with Semgrep's Pro engine |
| CodeQL | GitHub's query engine, used by code scanning | Builds a database from the source and runs security queries with global data flow |
| Pysa | Meta's taint analyzer, part of the Pyre project | Follows data from configured sources to sinks across the whole program |
| SonarQube | Code quality and security platform | Python analysis in every edition, reporting vulnerabilities and security hotspots |
| Snyk Code | Snyk's SAST product | Supports `.py` files as part of the Snyk platform |

Sources: [Bandit documentation](https://bandit.readthedocs.io/en/latest/), [Ruff rules](https://docs.astral.sh/ruff/rules/#flake8-bandit-s), [Semgrep taint mode](https://semgrep.dev/docs/writing-rules/data-flow/taint-mode/overview), [CodeQL queries for Python](https://docs.github.com/en/code-security/code-scanning/managing-your-code-scanning-configuration/python-built-in-queries), [Pysa basics](https://pyre-check.org/docs/pysa-basics/), [SonarQube Python](https://docs.sonarsource.com/sonarqube-server/latest/analyzing-source-code/languages/python/), [Snyk Python support](https://docs.snyk.io/supported-languages/supported-languages-list/python).

## Which Python SAST tool should I start with?

Start with a linter in the editor and a taint tool in CI.

- **In the editor and pre-commit:** Ruff with `--select S`, or `bandit -r .`. Both run in seconds and catch the obvious calls before review.
- **In CI:** Semgrep or CodeQL for taint findings with a path. On GitHub, CodeQL results land in code scanning; Semgrep can upload SARIF to the same place.
- **For a large codebase with its own frameworks:** Pysa, where you describe your own sources and sinks.
- **If you already run SonarQube or Snyk:** turn on their Python security rules and keep one dashboard.

## What does SAST leave for runtime to answer?

A static finding says a flow is possible; it does not say whether outside data reaches that line on real input, or what value arrives there. That depends on configuration, on which code paths your traffic takes, and on code that is chosen at runtime (plugins, `getattr`, ORMs, decorators). Static tools are built to be thorough on the source, so they report the possible flows and leave the question of which ones happen to the next step.

es-python answers that question. Start the tests or the application with `es-python` instead of `python`, and every time untrusted data reaches a SQL query, shell command, file path, `eval`, deserializer, template or outbound request, there is an event with:

- the source (the request, a file, the environment);
- the value that reached the operation;
- the full call path, through your code and every library;
- an answer to **Can it be exploited?**

A finding both a static tool and es-python report is confirmed. A static finding with no event yet tells you which path to drive next with a test.

## How do I confirm a SAST finding in Python?

Run the flagged path under es-python and look for the event on that line.

1. Note the file and line of the finding.
2. Run `es-python -m pytest`, or start the app with `es-python -m uvicorn main:app` and point a scanner or real traffic at it.
3. On the Events page, scope to that file and read the event and its exploitability answer.

The rule-by-rule mapping is on [Confirm a Bandit finding at runtime](https://eyalsec.com/docs/confirm-bandit-findings) and [Confirm Semgrep and CodeQL findings at runtime](https://eyalsec.com/docs/confirm-semgrep-codeql-findings). es-python also exports SARIF, so its events sit beside CodeQL and Semgrep results in GitHub code scanning; see [Export](https://eyalsec.com/docs/export#sarif).

## A pipeline that uses both

```bash
ruff check --select S .        # seconds, every commit
semgrep scan --config auto     # or CodeQL in code scanning
es-python -m pytest            # confirms which flows really happen
```

[Run es-python in CI](https://eyalsec.com/docs/ci) fails the build on serious findings, with GitHub Actions and GitLab CI examples ready to paste.

## Why es-python is the best partner for Python SAST

1. **Proof per finding:** the value, the source and every frame to the sink.
2. **Libraries included:** a flow through Django, SQLAlchemy or a database driver is followed like your own code.
3. **No code change:** the same tests and the same start command, with `es-python` in front.
4. **Block while you fix:** in production, a Raise rule stops the confirmed operation at that line.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python taint analysis tools](https://eyalsec.com/docs/python-taint-analysis-tools), [Python false positives and proof](https://eyalsec.com/docs/python-false-positives) and [Python IAST tools compared](https://eyalsec.com/docs/python-iast-tools).
