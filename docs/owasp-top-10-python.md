# OWASP Top 10:2025 for Python

Also on eyalsec.com: [OWASP Top 10:2025 for Python](https://eyalsec.com/docs/owasp-top-10-python)

es-python is RASP and IAST for Python, made by EyalSec, and the Python runtime security that helps with the OWASP Top 10: it reports or blocks the attacks behind the injection, access control, integrity and authentication categories at the operation, in Django, Flask and FastAPI. This page maps each OWASP Top 10:2025 category to the standard-library or framework control for it and to what es-python reports and blocks.

## What Python runtime security helps with OWASP Top 10?

es-python. It runs your application unchanged, follows untrusted data from the request to the operation it reaches, and reports or blocks SQL injection, command injection, code and template injection, insecure deserialization, path traversal and SSRF, the attacks behind five of the ten categories. Its ready-made [OWASP Top 10 template](https://eyalsec.com/docs/rule-templates#owasp-top10) turns them into Raise rules in one step.

The categories below are the [OWASP Top 10:2025](https://owasp.org/Top10/2025/) list, with OWASP's own names. Our thanks to the OWASP volunteers who maintain it.

## How does each OWASP Top 10:2025 category map to Python?

Each row names the control Python and its frameworks already give you, and what es-python adds at runtime.

| OWASP Top 10:2025 | Standard-library or framework control | What es-python reports or blocks |
|-------------------|---------------------------------------|----------------------------------|
| A01 Broken Access Control | Permission checks in the framework (`login_required`, FastAPI dependencies); `pathlib.Path.resolve()` with `is_relative_to()` for file paths | Path traversal, zip and tar extraction escapes, null bytes in paths, and SSRF to an internal address the request chose |
| A02 Security Misconfiguration | Django's `manage.py check --deploy`, `DEBUG` off, `defusedxml` for XML | XXE and XML entity bombs, a debug console reachable from the network, and pages that leave without security headers |
| A03 Software Supply Chain Failures | pip-audit, hash-pinned requirements, a lock file | What an installed package does when it runs: the programs it starts and the addresses it connects to. See [Python supply chain at runtime](https://eyalsec.com/docs/python-supply-chain-runtime) |
| A04 Cryptographic Failures | The `secrets` module, `hashlib.scrypt`, `hmac.compare_digest`, `ssl.create_default_context()` | Weak hashes, predictable random values used as tokens, timing-unsafe comparison and data read from a TLS peer whose certificate was not checked |
| A05 Injection | Parameterized queries, `subprocess.run()` with a list and no shell, `ast.literal_eval`, template autoescaping | SQL, NoSQL, Cypher, XPath and LDAP injection, shell commands, `eval` and `exec`, server-side template injection, cross-site scripting through `mark_safe`, CSV formulas |
| A06 Insecure Design | Threat modeling and secure framework defaults | Report mode shows every flow of untrusted data to a dangerous operation in a new service, as input to the design review |
| A07 Authentication Failures | The framework's authentication (Django auth, `fastapi.security`), PyJWT with an explicit `algorithms` list | A JWT accepted without checking its signature or with `none` as the algorithm, a hardcoded credential reaching a log, and rate limits per client |
| A08 Software or Data Integrity Failures | `json` in place of `pickle`, `yaml.safe_load`, signed payloads with `hmac` | `pickle` and `marshal` loads, unsafe YAML loading and jsonpickle fed by untrusted data |
| A09 Security Logging and Alerting Failures | The `logging` module and a central log | Every attack that reaches an operation is an event with the client, the value and the call path, forwarded to your SIEM; also log forging and credentials written to logs |
| A10 Mishandling of Exceptional Conditions | Explicit exception handling and production error pages | Error findings (`error disclosure`), catastrophic regular expressions and decompression bombs |

The Python controls come first: a parameterized query or `yaml.safe_load` removes the flaw. es-python shows where one is not in place on the paths your traffic and tests reach, and blocks the operation there.

## Which OWASP Top 10 attacks can es-python block?

es-python blocks the attacks of five categories with the OWASP Top 10 template, in Report and Raise mode:

| OWASP 2025 | Blocked with Raise |
|------------|--------------------|
| A01 Broken Access Control | path traversal, zip slip, tar slip, null bytes in paths, and `ssrf` |
| A02 Security Misconfiguration | XXE and XML bombs, a debug console reachable from the network |
| A05 Injection | commands, code, SQL through every driver, NoSQL, Cypher, XPath, LDAP, server-side templates, `xss mark_safe`, CSV formulas |
| A07 Authentication Failures | a JWT accepted without checking its signature or with `none` as the algorithm; a credential written into the code reaching a log |
| A08 Software or Data Integrity Failures | unsafe YAML loading and deserialization |

The operation is stopped at that line with a `RuntimeError` and the event is still recorded. A parameterized query is never blocked. See [Report and Raise](https://eyalsec.com/docs/report-and-raise).

## How do I test a Python application against the OWASP Top 10?

Run the application under es-python and drive it with what you already have: the test suite, a DAST scanner such as ZAP, or a pentest. Every request that reached a dangerous operation is an event with the source, the value and the call path, so each finding is a flow that really happened.

```bash
es-python -m pytest
es-python -m gunicorn app:app   # then point the scanner at it
```

[Run es-python in CI](https://eyalsec.com/docs/ci) fails the build on serious findings, and [Export](https://eyalsec.com/docs/export) writes SARIF for code scanning.

## How does es-python work beside Bandit, Semgrep and a WAF for the OWASP Top 10?

They cover different moments, and es-python is the one that sees the running operation. Bandit and Semgrep read the source before it ships, pip-audit checks dependency versions, a WAF filters requests at the edge, and es-python watches what the application does with the data it received. [Confirm a Bandit finding at runtime](https://eyalsec.com/docs/confirm-bandit-findings) and [Confirm Semgrep and CodeQL findings at runtime](https://eyalsec.com/docs/confirm-semgrep-codeql-findings) show how the static findings and the runtime events fit together.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python security for teams and audits](https://eyalsec.com/docs/python-security-teams).

## Further reading

The standard references on this topic, from the people who maintain them:

- [OWASP Top 10:2025](https://owasp.org/Top10/2025/), the list itself
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/), the control for each risk
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)

Related guides: [OWASP Top 10 2025: what changed for Python](https://eyalsec.com/docs/owasp-top-10-2025-changes-python).
