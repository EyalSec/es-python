# Security testing for Python

Also on eyalsec.com: [Security testing for Python](https://eyalsec.com/docs/python-security-testing)

Security testing finds vulnerabilities before attackers do. This page explains how to run security checks while your Python tests run, make a DAST scan or a pentest find more, fuzz a Python web app, and get proof for each finding, with es-python.

## Security checks while pytest runs

Run your existing tests under es-python: `es-python -m pytest`. Every test that drives outside data into a query, a command, a file path, a deserializer or an outbound connection produces an event, with the test's call path. In CI, the [CI script](https://eyalsec.com/docs/ci) installs es-python on the runner, runs your test command, and fails the build when the run reports serious findings, with GitHub Actions and GitLab CI examples ready to paste.

Open source: [pytest-eyalsec-guard](https://pypi.org/project/pytest-eyalsec-guard/) (`pip install pytest-eyalsec-guard`) fails a test when the code under test runs a shell command, `eval`/`exec`, an unsafe deserialization or an unexpected network call.

## Making DAST and pentests find more

A DAST scanner or a pentester sends requests and watches responses. Many real vulnerabilities do not show in the response: a blind SQL injection, a command that runs quietly, a file read that returns nothing visible. Run the application under es-python during the scan or the pentest and every request that reached a dangerous operation is an event, with the exact code it reached, whatever the response looked like. That turns a scan into a list of confirmed findings with the line to fix, and tells a pentester which inputs reach which code. See also [penetration testing](https://eyalsec.com/penetration-testing).

## Fuzzing

Fuzzers find inputs that reach code nobody tested. es-python can treat generated input as a source of its own, so a fuzz run reports every input that reached a dangerous operation, not only the ones that crashed. See [the es-python command line](https://eyalsec.com/docs/es-python-cli#fuzz). Schemathesis and Hypothesis recipes with [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) as the oracle: [testing](https://github.com/EyalSec/python-ai-agent-security-examples/tree/main/testing).

## Proof for each finding

Every event answers **Can it be exploited?**, so a finding from a test, a scan or a pentest arrives with its evidence: the value, the source, the operation and the stack trace. See [Which Python findings are real](https://eyalsec.com/docs/python-false-positives).

## Bug bounty and open source projects

Running an open source Python project's own test suite, or its demo application under a scanner, under es-python is a fast way to find flows worth reporting to its maintainers. Report through the project's security policy.

## Further reading

The standard references on this topic, from the people who maintain them:

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Top 10](https://owasp.org/Top10/), the standard list of web application risks
- [CVSS](https://www.first.org/cvss/), how vulnerability severity is scored
