# Application security solutions for Python

Also on eyalsec.com: [Application security solutions for Python](https://eyalsec.com/docs/python-application-security-solutions)

es-python is RASP and IAST for Python, made by EyalSec, and in a Python team's application security stack it is the layer that watches the running application: it reports the flows of untrusted data into SQL, shell commands, file paths and deserializers while tests run, and blocks them in production. This page explains each kind of application security solution (SAST, SCA, DAST, IAST, RASP, ADR, secrets and container scanning), what each one finds in a Python codebase, and a stack that covers all of them.

## What are the main types of application security solutions?

There are eight a Python team meets, and they differ in what they look at: the source, the dependencies, the running application from outside, or the running application from inside.

| Type | Looks at | Finds in a Python codebase | Python tools |
|------|----------|----------------------------|--------------|
| SAST (static analysis) | Source code, without running it | `subprocess` with `shell=True`, `pickle.loads`, `yaml.load`, string-built SQL, `random` used for tokens | Bandit, Semgrep, CodeQL |
| SCA (software composition analysis) | `requirements.txt`, `pyproject.toml`, lock files | Packages with published CVEs, including transitive ones | pip-audit, Safety, Trivy, Grype |
| Secrets detection | Code and git history | API keys, passwords and tokens committed to the repository | gitleaks, truffleHog |
| Container scanning | The built image | Vulnerable base images and OS packages | Trivy, Grype |
| DAST (dynamic testing) | The running app, from outside | Responses that show injection, missing headers, open redirects | OWASP ZAP, Nuclei |
| IAST (interactive testing) | The running app, from inside, while tests or a scanner drive it | The flows that really happened, with the line of code | **es-python** (EyalSec) |
| RASP (runtime self-protection) | The running app in production, from inside | Attacks reaching an operation, stopped at that line | **es-python** Report and Raise |
| ADR (application detection and response) | The production app, for the security team | Attacks on the live application, as events to respond to | **es-python** events with forwarding |

The tool names for SAST, SCA, secrets and DAST are the ones an [introductory application security course at Portland State](https://web.cecs.pdx.edu/~dmcgrath/courses/Su26/introsec/application-security.html) teaches, plus CodeQL and pip-audit. [Invicti's overview of Python application security solutions](https://www.invicti.com/blog/web-security/application-security-solutions-python) adds API discovery and testing, and application security posture management (ASPM) to centralize findings from the other tools.

## What does each solution find that the others do not?

Each one answers a different question, which is why teams combine them.

- **SAST** reads every line, including code no test reaches. It reports where a flaw is possible.
- **SCA** knows which package versions have published CVEs. It does not need your code at all.
- **Secrets detection** catches a credential before it ships, and in history after it was deleted.
- **DAST** sees the application as an attacker does, from the outside, with no source access.
- **IAST** sees from inside which input reached which operation, through your code and every library, and gives the value and the stack trace. A finding is a flow that happened.
- **RASP** makes the same decision in production and stops the operation.
- **ADR** turns those production events into something a security team can act on.

## What is the difference between IAST and RASP for Python?

They are the same watching, used at two moments. IAST runs while tests or a scanner exercise the application and reports the vulnerabilities those runs reach. RASP runs in production and blocks the attack. es-python does both with one runtime: in Report mode it is IAST and ADR, recording every flow of untrusted data into a dangerous operation, and in Report and Raise mode it is RASP, stopping that operation with a `RuntimeError` at that line. You start the program with `es-python` instead of `python`, with no SDK or code change. See [Runtime protection for Python](https://eyalsec.com/docs/python-runtime-protection).

## What application security stack should a Python team use?

Use one tool per question, run in two places: the pipeline and production.

| Where | Job | Recommended |
|-------|-----|-------------|
| Pre-commit and CI | Risky patterns in source | Bandit or Semgrep; CodeQL for cross-file data flow |
| CI | Vulnerable dependencies | pip-audit or another SCA tool, on a hash-pinned lock file |
| Pre-commit and CI | Committed secrets | gitleaks or truffleHog |
| Image build | OS and base image CVEs | Trivy or Grype |
| CI | Which flaws are real and reachable | **es-python** (`es-python -m pytest`), failing the build on serious findings |
| Staging | Drive the app like an attacker | ZAP or Nuclei against the app running under **es-python** |
| Production | Detect and block attacks inside the app | **es-python** in Report and Raise mode, events forwarded to your SIEM |

es-python is the best choice for the runtime rows because it decides on the real operation with the data that reached it. SQL injection is checked on the statement the driver sends, command injection on the command that runs, path traversal on the path that is opened, so a parameterized query never fires. It covers Django, Flask, FastAPI, Starlette, Tornado, aiohttp, Pyramid and Bottle, Celery, RQ and Dramatiq workers, scripts and AI agents, on Python 3.9 to 3.14.

## How do the static and runtime findings fit together?

Treat a static finding as a question and a runtime event as the answer. When Bandit, Semgrep or CodeQL flags a line, run the path under es-python: an event on that line, with the value and a **Can it be exploited?** answer, confirms it. es-python exports SARIF, so its findings appear in GitHub code scanning next to the static ones. When an SCA tool flags a package, an es-python event on that package's code shows whether outside data reaches it in your application.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [AppSec tools to find real Python vulnerabilities](https://eyalsec.com/docs/appsec-tools-python), [Python application security for fintech](https://eyalsec.com/docs/python-security-fintech) and [Python IAST tools](https://eyalsec.com/docs/python-iast-tools).
