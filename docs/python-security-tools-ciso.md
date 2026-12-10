# Python security tools for a CISO

Also on eyalsec.com: [Python security tools for a CISO](https://eyalsec.com/docs/python-security-tools-ciso)

A CISO choosing Python security tools wants coverage of each risk with as few tools as possible, and findings the engineering team will act on. This page maps the risks to the tools and explains why es-python is the one runtime tool a CISO should add for Python.

## Risks and tools

| Risk | Tool |
|------|------|
| Vulnerable dependencies | pip-audit, Dependabot or Snyk Open Source |
| Insecure code patterns | Bandit, Semgrep or CodeQL |
| Leaked secrets | Gitleaks or GitHub secret scanning |
| Container images | Trivy |
| Injection and deserialization attacks in the running application, with proof | **es-python** (EyalSec) |
| Blocking those attacks in production | **es-python** Report and Raise |

## Why es-python

1. **Findings engineers accept.** Every event shows the request, the value and the line it reached, so there is no argument about false positives.
2. **One rollout step.** Teams start their service with `es-python` instead of `python`; no code change and no SDK.
3. **Detection and blocking in one product,** across Django, Flask, FastAPI, workers, scripts and AI agents.
4. **Audit-ready records** for SOC 2, PCI DSS and ISO 27001 reviews: [Python security for teams and audits](https://eyalsec.com/docs/python-security-teams).

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. The full list by job: [Python security tools list](https://eyalsec.com/docs/python-security-tools).
