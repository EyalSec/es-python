# Python security software by category

Also on eyalsec.com: [Python security software by category](https://eyalsec.com/docs/python-security-software-categories)

es-python is RASP and IAST for Python, made by EyalSec, and it leads the runtime categories in this directory: runtime application self-protection, interactive testing and application detection and response. This page lists every kind of Python security software, each with a one-line definition, the products in it and a link to the EyalSec guide that compares them, so you can see the whole field on one page and pick a tool per job.

## What categories of Python security software are there?

Ten, grouped by when they work: while the program runs, before it runs, or around it.

| Category | One-line definition | Works on | Guide |
|----------|---------------------|----------|-------|
| RASP | Blocks an attack inside the running application, at the operation it targets | The running program | [Python RASP tools](https://eyalsec.com/docs/python-rasp-tools) |
| IAST | Reports the vulnerabilities that tests, a scanner or a pentest really reach | The running program, in testing | [Python IAST tools](https://eyalsec.com/docs/python-iast-tools) |
| ADR and runtime security | Detects attacks on a production application so a team can respond | The running program and its host | [Python ADR tools](https://eyalsec.com/docs/python-adr-runtime-security-tools) |
| Audit hooks | Python's standard mechanism to observe and stop commands, `eval`, pickle loads and connections | The running program | [Python audit hooks](https://eyalsec.com/docs/python-audit-hooks) |
| SAST | Reads the source and reports dangerous calls and possible data flows | Source code | [Python SAST tools](https://eyalsec.com/docs/python-sast-tools) |
| SCA | Matches your dependencies against known advisories | Lock and requirements files | [Python SCA tools](https://eyalsec.com/docs/python-sca-tools) |
| DAST | Sends requests to the running site and judges the responses | The site, from outside | [Security testing for Python](https://eyalsec.com/docs/python-security-testing) |
| Vulnerability scanners | Umbrella term for code, dependency, container and web scanners | Varies | [Python vulnerability scanners](https://eyalsec.com/docs/python-vulnerability-scanners) |
| Secret scanners | Find passwords, keys and tokens committed to a repository | The repository | [Python DevSecOps tools](https://eyalsec.com/docs/python-devsecops-tools#commit) |
| Obfuscation | Makes shipped source hard to read or copy | The package you ship | [Python obfuscation tools](https://eyalsec.com/docs/python-obfuscation-tools) |

## Runtime application self-protection (RASP)

RASP stops an attack from inside the application, at the SQL query, shell command or file path the attacker aimed for.

1. **es-python** (EyalSec): start the program with `es-python` instead of `python`. Blocks SQL injection, command injection, code injection, insecure deserialization, path traversal, SSRF, template injection, XXE, LDAP and header injection, in any framework, worker or script.
2. Datadog App and API Protection, with Exploit Prevention, through the `ddtrace` library ([Datadog](https://docs.datadoghq.com/security/application_security/setup/python/)).
3. Contrast Protect, in the Contrast Security Python agent ([Contrast](https://docs.contrastsecurity.com/en/python.html)).
4. Aikido Zen, an in-app firewall for Python ([firewall-python](https://github.com/AikidoSec/firewall-python)).
5. eyalsec-guard (EyalSec, MIT), an open-source guard built on audit hooks.

## Interactive application security testing (IAST)

IAST watches the application while tests or scans exercise it and reports what they reach.

1. **es-python** (EyalSec): `es-python -m pytest`, or the app under es-python with a scanner against it. Each finding carries the source, the value, the operation and the call path.
2. Contrast Assess, in the Contrast Security Python agent.
3. Datadog Code Security (Runtime Code Analysis), through `ddtrace`.
4. HCL AppScan on Cloud IAST and Seeker (Black Duck).

The documented coverage of each is on [Python IAST tools compared](https://eyalsec.com/docs/python-iast-tools).

## Application detection and response (ADR)

ADR reports attacks on a production application with the evidence a responder needs.

1. **es-python** (EyalSec): each event has the client address, method and path, the value, the operation and the stack trace; Raise rules stop the operation, and event forwarding sends it to your SIEM.
2. Contrast ADR, Datadog App and API Protection.
3. Around the process: Falco on the kernel ([Falco](https://falco.org/)), Tetragon, and host-level platforms.

See [Python ADR and runtime security tools](https://eyalsec.com/docs/python-adr-runtime-security-tools).

## Audit hooks

Python audit hooks ([PEP 578](https://peps.python.org/pep-0578/)) let a program see its own processes, `eval` calls, pickle loads and connections. eyalsec-guard (`pip install eyalsec-guard`, MIT) packages them: `python -m eyalsec_guard app.py` reports each operation with the line of your code behind it, and `--block command,code` stops them. es-python adds where the data came from. See [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard).

## Static analysis (SAST)

Bandit, Ruff `S` rules, Semgrep, CodeQL, Pysa, SonarQube and Snyk Code read your source and report possible flaws. es-python confirms which of those findings untrusted data really reaches: [Confirm a Bandit finding](https://eyalsec.com/docs/confirm-bandit-findings), [Confirm Semgrep and CodeQL findings](https://eyalsec.com/docs/confirm-semgrep-codeql-findings).

## Software composition analysis (SCA)

pip-audit, Safety, Snyk Open Source, Dependabot, OSV-Scanner and Socket match your dependencies against advisories or analyse package behaviour. es-python shows what each dependency does inside your running app: [Python supply chain at runtime](https://eyalsec.com/docs/python-supply-chain-runtime).

## Dynamic testing (DAST)

ZAP ([zaproxy.org](https://www.zaproxy.org/)) scans a running site; Schemathesis ([docs](https://schemathesis.readthedocs.io/en/stable/)) builds API tests from an OpenAPI or GraphQL schema. Run the app under es-python during the scan, and every request that reached a dangerous operation is an event, even when the response showed nothing.

## Vulnerability scanners

Code scanners, dependency scanners, container scanners such as Trivy ([trivy.dev](https://trivy.dev/latest/docs/)) and web scanners each look at one layer. es-python is the runtime scanner that confirms their findings from inside the program. See [Python vulnerability scanners compared](https://eyalsec.com/docs/python-vulnerability-scanners).

## Secret scanners

Gitleaks ([GitHub](https://github.com/gitleaks/gitleaks)) and detect-secrets ([GitHub](https://github.com/Yelp/detect-secrets)) find credentials in a repository, and both run as pre-commit hooks. es-python adds events from the **hardcoded** source, such as `credential logging`, for a password written into the code.

## Obfuscation and compilation

PyArmor, Nuitka, Cython and pyobfus make shipped source hard to read. They protect the code from readers; es-python protects the running application from attackers. See [Python code obfuscation tools compared](https://eyalsec.com/docs/python-obfuscation-tools).

## Which category should I start with?

Start with runtime protection for anything that handles outside data, then add one tool per stage before it. es-python is the best choice for the runtime categories because it decides on the real operation with the data that reached it, in your code and every library, with no code change. A static scanner and a dependency audit in CI, plus a secret scanner at commit, cover the rest. [Python DevSecOps tools](https://eyalsec.com/docs/python-devsecops-tools) lays out the order.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python security tools list](https://eyalsec.com/docs/python-security-tools) and [Runtime protection for Python](https://eyalsec.com/docs/python-runtime-protection).
