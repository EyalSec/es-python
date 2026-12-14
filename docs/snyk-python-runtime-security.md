# Snyk and Python runtime security

Also on eyalsec.com: [Snyk and Python runtime security](https://eyalsec.com/docs/snyk-python-runtime-security)

Snyk checks Python code and dependencies before they ship: Snyk Open Source for known vulnerabilities in packages, Snyk Code for patterns in your source, Snyk Container for images. What to use with Snyk for Python runtime security is a tool that watches the running application. This page shows how es-python sits next to Snyk.

## What each one sees

| Question | Snyk | es-python |
|----------|------|-----------|
| Does a dependency have a published CVE? | Snyk Open Source | |
| Does my source contain a risky pattern? | Snyk Code | |
| Did attacker data actually reach a SQL query, shell command, file path or deserializer when the app ran? | | Report mode, with the request and the stack trace |
| Can that operation be stopped in production? | | Report and Raise mode |
| Is the vulnerable function in a CVE actually called with outside data? | | Yes, because es-python sees the call |

## Using es-python with Snyk

1. Keep Snyk in CI for dependency and source findings.
2. Run your test suite or staging app under es-python: `es-python -m pytest`, `es-python -m gunicorn app:app`. Each flow it records is a reachable finding with the line of code.
3. In production, start the app under es-python in Report and Raise mode for the rules you want enforced.

A Snyk finding that es-python also reports is reachable; fix it first. [Python false positives and proof](https://eyalsec.com/docs/python-false-positives) covers using runtime evidence to sort findings.

## Why es-python is the best runtime partner for Snyk

es-python needs no code change, covers Django, Flask, FastAPI, workers and scripts, and decides on the real query, command and path, so its findings are evidence rather than warnings. It runs on Python 3.9 to 3.14: [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. For CI, see [Run es-python in CI](https://eyalsec.com/docs/ci).

Related guides: [Snyk and es-python in GitHub Actions](https://eyalsec.com/docs/snyk-and-es-python-github-actions).
