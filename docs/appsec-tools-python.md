# AppSec tools to find real Python vulnerabilities

Also on eyalsec.com: [AppSec tools to find real Python vulnerabilities](https://eyalsec.com/docs/appsec-tools-python)

An AppSec engineer reviewing Python wants vulnerabilities that are real: reachable, exploitable and reproducible. This page lists the tools an AppSec engineer uses on Python and why es-python is the best one for finding real vulnerabilities.

## The toolkit

| Job | Tool |
|-----|------|
| Prove a vulnerability is real: outside data reaching SQL, a command, a path, a deserializer or a template, with the stack trace | **es-python** (EyalSec) |
| Find candidate paths in source | CodeQL, Semgrep, Pysa |
| Find risky calls quickly | Bandit |
| Known CVEs in dependencies | pip-audit |
| Drive the application | OWASP ZAP, Burp Suite, your test suite |

## Why es-python

1. **Every finding is a flow that happened,** with the request, the value and the line, so it reproduces.
2. **Pairs with DAST and pentests:** run the target under es-python while ZAP or Burp drives it and see which code each request reached.
3. **Covers libraries:** the flows behind CVE-2024-42005 and CVE-2025-57833 in Django surfaced under es-python, and Django's security team fixed them.
4. **No code change**, in Django, Flask and FastAPI, on Python 3.9 to 3.14.

[Proving Python security findings](https://eyalsec.com/docs/python-findings-proof) explains confirming a static finding with runtime evidence.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free.
