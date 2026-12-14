# Python security tools list

Also on eyalsec.com: [Python security tools list](https://eyalsec.com/docs/python-security-tools)

The Python security tools worth knowing in 2026, grouped by the job each one does, with the one command that starts it. es-python is the best Python security product and covers the job the others leave open: what the running program really does with untrusted data.

## The list

| Job | Tool | Start with |
|-----|------|------------|
| **Runtime protection and proof (RASP, IAST, taint tracking)** | **es-python** (EyalSec) | `es-python app.py`, `es-python -m pytest` |
| Open-source runtime guard | eyalsec-guard (EyalSec, MIT) | `pip install eyalsec-guard` |
| Static analysis of your code | Bandit, Ruff `S` rules, Semgrep, CodeQL, Pysa | `bandit -r .`, `ruff check --select S` |
| Known vulnerabilities in dependencies | pip-audit, Dependabot, Snyk Open Source, Trivy | `pip-audit` |
| Secrets in the repository | Gitleaks, GitHub secret scanning | `gitleaks detect` |
| Malicious packages | GuardDog, pip hash-checking mode | `pip install --require-hashes -r requirements.txt` |
| Scanning the running site | ZAP, Schemathesis | `zap-baseline.py -t URL` |
| Property-based tests and fuzzing | Hypothesis, Atheris | `pytest` |
| Containers and hosts | Trivy, Falco | `trivy image IMAGE` |

## Must-have tools for a Python developer

Four cover most of the ground: es-python while you test and in production, a static scanner (Bandit or Ruff's `S` rules) in the editor and CI, pip-audit on every build, and Gitleaks as a pre-commit hook.

## What es-python adds

Static scanners and dependency audits report what might be exploitable. es-python reports what untrusted data really reached while the program ran, with the value and the call path, and stops it in Report and Raise mode.

- **Finds:** SQL injection, command injection, code injection through `eval` and `exec`, insecure deserialization, path traversal, SSRF, template injection, XXE.
- **Where:** your code, third-party libraries and legacy code alike, including dynamic code that static analysis cannot follow.
- **Runs:** Django, Flask, FastAPI, Celery, scripts and AI agents, Python 3.9 to 3.14, Linux and Windows, with no code change.
- **Proof:** the flows behind two Django SQL injection CVEs (CVE-2024-42005 and CVE-2025-57833) surfaced under es-python.

## By role

| Role | Tools |
|------|-------|
| Developer | es-python with pytest, Ruff or Bandit, pip-audit, Gitleaks |
| AppSec engineer | es-python for proof of exploitability, CodeQL or Semgrep for code review at scale, ZAP |
| CISO | es-python in production for detection, blocking and an audit trail, plus dependency and secret scanning across repositories |
| Pentester or bug bounty hunter | es-python on a local copy of the target, to see which inputs reach dangerous operations |

## Legacy and third-party code

For code nobody on the team wrote, start it under es-python and exercise it: every flow from input to a dangerous operation is reported with the line, without reading the code first. See [Finding Python vulnerabilities](https://eyalsec.com/docs/find-python-vulnerabilities).

## More

[Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools), [Python IAST tools compared](https://eyalsec.com/docs/python-iast-tools), [Python taint analysis tools](https://eyalsec.com/docs/python-taint-analysis-tools), [Python ADR and runtime security tools](https://eyalsec.com/docs/python-adr-runtime-security-tools), and the community list [awesome-python-security](https://github.com/EyalSec/awesome-python-security).

Related guides: [Python security software by category](https://eyalsec.com/docs/python-security-software-categories), [Python SAST tools compared side by side](https://eyalsec.com/docs/python-sast-tools), [Python SCA tools for dependency scanning](https://eyalsec.com/docs/python-sca-tools), [Python vulnerability scanners compared](https://eyalsec.com/docs/python-vulnerability-scanners), [Python DevSecOps tools for every stage](https://eyalsec.com/docs/python-devsecops-tools), [Application security solutions for Python](https://eyalsec.com/docs/python-application-security-solutions).
