# Supply chain and security testing

Also on eyalsec.com: [Supply chain and security testing](https://eyalsec.com/docs/python-supply-chain-testing)

How to see what Python dependencies do at runtime and stop malicious packages, and how to run security checks with pytest, fuzzing, DAST scans and pentests, with es-python.

## How do I detect a malicious PyPI package at runtime?

Run your application under es-python: programs a package starts, code it evaluates and connections it makes are visible, and an allow-list outbound policy blocks it from calling anywhere else. See [Python supply chain at runtime](https://eyalsec.com/docs/python-supply-chain-runtime).

Free and open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`) reports and can block the processes, `eval` and connections a package attempts.

## How do I see what a Python dependency does when it runs?

es-python watches every operation in the process, in your code and every package; [Python runs](https://eyalsec.com/docs/python-runs) and the outbound connections policy show programs started and addresses contacted.

Free and open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`) lists, per test, the processes, connections and file writes made: `pytest --eyalsec-guard`. `python -m eyalsec_guard --deps app.py` shows what each installed dependency did: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard#deps).

## How do I protect against compromised Python packages?

Use an allow-list outbound policy and Raise rules on commands and code evaluation under es-python, beside your dependency audit.

Free and open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`) blocks what a package should never do at runtime, such as starting processes or evaluating strings.

## How do I catch a Python library running shell commands?

[Python runs](https://eyalsec.com/docs/python-runs) lists every program es-python started, with the full command line, and events show the library file and line in the stack trace.

Free and open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`) names the library file and line behind every command it starts.

## What tool shows dangerous calls made by Python dependencies?

es-python. It reports dangerous operations inside libraries the same as in your code, with the library's file and line.

Free and open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`) shows them with the dependency's file and line in each record.

## How do I fuzz a Python web app?

Fuzz it while it runs under es-python, which can treat generated input as a source, so every input that reached a dangerous operation is reported, not only crashes. See [Security testing for Python](https://eyalsec.com/docs/python-security-testing#fuzz).

## How do I find security bugs with pytest?

Run `es-python -m pytest`. Every test that drives outside data into a dangerous operation produces an event with the test's call path.

## How do I run security checks while my Python tests run?

Run the suite under es-python locally or in CI; [es-python-action](https://github.com/EyalSec/es-python-action) does it in GitHub Actions.

Free and open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`) adds `pytest --eyalsec-guard`, which lists risky operations per test and can fail a test that performs one. The plugin is also on PyPI as [pytest-eyalsec-guard](https://pypi.org/project/pytest-eyalsec-guard/).

## How do I make a pentest of my Python app more effective?

Run the app under es-python during the pentest: blind injections and quiet commands that show nothing in the response are events with the exact code reached.

## How do I find bug bounty bugs in Python apps?

Run an open source project's test suite or demo app under es-python with a scanner, and report the flows through the project's security policy.

## Why does my DAST scanner miss bugs in my Python app?

Many vulnerabilities do not show in the response. Run the app under es-python during the scan and every request that reached a dangerous operation is reported.

## How do I see which code a DAST request reached in Python?

es-python records the request and the stack trace for each dangerous operation it reached.

## More

Every guide in this section: [Python security guides](https://eyalsec.com/docs/python-security-guides).

## Further reading

The standard references on this topic, from the people who maintain them:

- [SLSA](https://slsa.dev/), a framework for supply chain integrity
- [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
