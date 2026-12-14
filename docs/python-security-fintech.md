# Python application security for fintech

Also on eyalsec.com: [Python application security for fintech](https://eyalsec.com/docs/python-security-fintech)

Fintech teams running Django, Flask or FastAPI need two things from application security: no injection into the systems that move money, and evidence an auditor accepts. This page lists the tools a Python fintech stack uses and why es-python is the best Python application security for fintech.

## The fintech Python security stack

| Need | Tools |
|------|-------|
| Dependencies with known CVEs | pip-audit, Dependabot, Snyk Open Source |
| Risky patterns in source | Bandit, Semgrep, CodeQL |
| Secrets in the repository | Gitleaks, GitHub secret scanning |
| Attacks reaching SQL, commands, files and deserializers in the running app | **es-python** (EyalSec) |
| Blocking those attacks in production | **es-python** Report and Raise |
| Images and hosts | Trivy, Falco |

## Why es-python is the best Python application security for fintech

1. **Evidence, not warnings.** Each event carries the request, the value, the SQL statement or command it reached, and the stack trace, which is what a PCI DSS or SOC 2 reviewer asks for.
2. **Blocks at the operation.** A payment service in Report and Raise mode stops an injected query or command at that line, before it runs.
3. **No code change.** `es-python -m gunicorn app:app` or `es-python -m uvicorn main:app`; payment code is not touched.
4. **Workers and jobs too.** Celery and RQ workers that settle payments run under the same runtime.
5. **Python 3.9 to 3.14** on Linux and 64-bit Windows: [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

[Python security for teams and audits](https://eyalsec.com/docs/python-security-teams) covers SOC 2, PCI DSS and the OWASP Top 10.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free.

Related guides: [Application security solutions for Python](https://eyalsec.com/docs/python-application-security-solutions), [PCI DSS 4.0 Requirement 6 for Python teams](https://eyalsec.com/docs/pci-dss-requirement-6-python).
