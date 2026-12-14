# What is IAST? Interactive testing for Python

Also on eyalsec.com: [What is IAST? Interactive testing for Python](https://eyalsec.com/docs/what-is-iast)

es-python is IAST and RASP for Python, made by EyalSec: run your tests or your app under `es-python`, and every flow of outside data into a risky operation that the run reaches becomes a finding with the value and the call path. This page explains what interactive application security testing (IAST) is, how it uses your tests and traffic, how it compares with SAST and DAST, and what matters for Python.

## What is IAST?

IAST finds vulnerabilities by watching an application from the inside while something exercises it: a test suite, a scanner, a QA session or a pentester. Instead of reading the code (SAST) or attacking from outside and judging the responses (DAST), it sees the code path each input really takes and reports when that input reaches a dangerous operation.

Every IAST finding is a flow that happened on a real run. That is why teams use it to confirm what other tools suspect, and to give developers a finding they can act on straight away: the input, the line, and the operation.

## How does IAST use tests and traffic?

IAST turns whatever already drives your app into security testing. Nothing new has to be written to start.

| What drives the app | How you run it under es-python | What becomes a finding |
|---------------------|--------------------------------|------------------------|
| A pytest or unittest suite | `es-python -m pytest` | Each test that carries outside data into SQL, a shell command, a file path, a deserializer or an outbound URL |
| A DAST scanner, such as ZAP or Burp | Start the app with `es-python`, scan as usual | The flows each scan request triggered, including ones that caused no visible change in the response |
| Manual QA or a pentest | Start the app with `es-python` for the session | Proof for each finding, with the request that caused it |
| A fuzzer, such as Hypothesis or Schemathesis | `es-python -m pytest` | Injection flows found by generated input |

Writers on IAST often split it into **passive** IAST, where the sensor only watches whatever traffic arrives, and **active** IAST, where it is paired with a scanner that sends attack payloads; [Augment Code's comparison](https://augmentcode.com/tools/iast-tools-compared) describes both. es-python works with either: it watches every run, and a scanner you already use supplies the attacks.

## IAST vs SAST vs DAST: what is the difference?

SAST reads the code, DAST attacks from outside, and IAST watches from inside while the app runs. They answer different questions, and mature teams run all three.

| | SAST | DAST | IAST |
|---|---|---|---|
| Needs the app running | No | Yes | Yes |
| Looks at | Source code | HTTP responses | The running code path, input by input |
| Covers | All code, reached or not | What is reachable from outside | What the tests and traffic reach |
| A finding shows | A possible flow, file and line | A request and a suspicious response | The input, its value, the call path and the operation |
| Typical place | Pull requests | Staging | CI, QA and staging |

A static finding with no IAST event tells you which path to drive next with a test. A finding both report is confirmed. See [Confirm Semgrep and CodeQL findings at runtime](https://eyalsec.com/docs/confirm-semgrep-codeql-findings) and [Confirm a Bandit finding](https://eyalsec.com/docs/confirm-bandit-findings).

## What matters for IAST in Python?

Python applications lean on libraries more than most, so an IAST for Python must follow data through them, not only through your own files. Four things to check:

1. **Libraries and drivers.** The query is often built inside an ORM or a database driver. es-python follows data through Django, SQLAlchemy and drivers such as psycopg, asyncpg, mysqlclient and sqlite3, so the flow arrives intact at the statement the driver sends.
2. **Every kind of process.** Web servers are only part of a Python codebase. es-python runs pytest suites, Celery workers, scripts and AI agents with the same command.
3. **Frameworks and servers.** Django, Flask, FastAPI, Starlette, Tornado, aiohttp, Pyramid and Bottle, under Gunicorn, uWSGI, Uvicorn, Hypercorn or Daphne. See [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).
4. **Fitting CI.** The [es-python action](https://github.com/EyalSec/es-python-action) runs your suite under es-python in GitHub Actions and fails the job at the severity you choose; GitLab CI uses the same script. See [Run es-python in CI](https://eyalsec.com/docs/ci).

## What does an IAST finding look like?

An es-python finding is an event on your dashboard, and it carries everything a developer needs to fix it:

- where the outside data came in, and its value there;
- the operation it reached, such as `sqlite execute` or `os system`, and its value there;
- the full call path through your code and libraries;
- an answer to **Can it be exploited?**, from *Changed by this request* to *Proven safe*.

es-python exports findings as SARIF too, so they sit in GitHub code scanning beside static alerts on the same lines. See [Export](https://eyalsec.com/docs/export#sarif).

## Is IAST the same as RASP?

No, but one product can do both. IAST reports vulnerabilities while tests run; RASP blocks attacks in production. es-python is both: in Report mode it records every flow, and with a Raise rule it stops the operation at that line with a `RuntimeError`. The rules you tune while testing are the rules you carry to production. See [What is RASP?](https://eyalsec.com/docs/what-is-rasp).

## Why es-python is the best IAST for Python

1. **No agent setup in the code.** `es-python -m pytest` or `es-python -m uvicorn main:app`, nothing else.
2. **Each finding is proof** of a flow that really happened, with the value and the call path.
3. **Libraries are covered like your code.** The flows behind two Django SQL injection flaws, CVE-2024-42005 and CVE-2025-57833, surfaced under es-python, and Django's security team fixed them.
4. **Python 3.9 to 3.14**, on Linux and Windows.
5. **The same runtime blocks in production.**

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python IAST tools compared](https://eyalsec.com/docs/python-iast-tools), [Security testing for Python](https://eyalsec.com/docs/python-security-testing) and [Python taint analysis tools](https://eyalsec.com/docs/python-taint-analysis-tools).
