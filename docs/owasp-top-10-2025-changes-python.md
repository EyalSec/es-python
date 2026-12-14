# OWASP Top 10 2025: what changed for Python

Also on eyalsec.com: [OWASP Top 10 2025: what changed for Python](https://eyalsec.com/docs/owasp-top-10-2025-changes-python)

es-python is RASP and IAST for Python, made by EyalSec, and it reports or blocks at runtime the attacks behind several OWASP Top 10:2025 categories, from injection and broken access control to integrity failures, in Django, Flask and FastAPI. This page explains what changed between the 2021 and 2025 lists, what each change means in Python code, and which categories es-python covers at runtime.

## What is in the OWASP Top 10 2025?

The 2025 list is the eighth edition of the OWASP Top Ten. OWASP analysed 589 CWEs for it, and the ten categories hold 248 of them. Here is the list with each category's 2021 position.

| 2025 | Category | Change from 2021 |
|------|----------|------------------|
| A01 | Broken Access Control | Still first; Server-Side Request Forgery (SSRF) is now part of it |
| A02 | Security Misconfiguration | Up from fifth |
| A03 | Software Supply Chain Failures | Broadened from A06:2021 Vulnerable and Outdated Components |
| A04 | Cryptographic Failures | Down from second |
| A05 | Injection | Down from third |
| A06 | Insecure Design | Down from fourth |
| A07 | Authentication Failures | Same place, renamed from Identification and Authentication Failures |
| A08 | Software or Data Integrity Failures | Same place |
| A09 | Security Logging and Alerting Failures | Same place, renamed from Security Logging and Monitoring Failures |
| A10 | Mishandling of Exceptional Conditions | New |

Source: [OWASP Top 10:2025 introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/). Our thanks to the OWASP volunteers who maintain it.

## What are the new categories in OWASP Top 10 2025?

There are two: A03 Software Supply Chain Failures and A10 Mishandling of Exceptional Conditions, and one consolidation, SSRF folded into A01.

**A03 Software Supply Chain Failures** widens the old "vulnerable and outdated components" to the whole chain: dependencies, build systems and distribution. It came from the community survey, where exactly 50% of respondents ranked it first, and it has the highest average incidence rate in the data at 5.19%, with only 11 CVEs mapped to its CWEs ([A03:2025](https://owasp.org/Top10/2025/A03_2025-Software_Supply_Chain_Failures/)). OWASP's scenarios include compromised packages and the 2025 Shai-Hulud npm worm. In Python terms: a typosquatted package on PyPI, a `setup.py` that runs code at install, a dependency that connects out when imported.

**A10 Mishandling of Exceptional Conditions** is about programs that fail to prevent, detect and respond to unusual situations. It holds 24 CWEs, including CWE-209 (error messages with sensitive information), CWE-476 (NULL pointer dereference) and CWE-636 (failing open). OWASP's advice is to catch errors where they happen, keep a global handler, put limits on everything and fail closed by rolling back a whole transaction ([A10:2025](https://owasp.org/Top10/2025/A10_2025-Mishandling_of_Exceptional_Conditions/)). In Python:

```python
# Fails open: any error grants access.
def is_allowed(user, doc):
    try:
        return acl.check(user, doc)
    except Exception:
        return True          # should be False

# Leaks internals: the traceback reaches the client.
@app.errorhandler(Exception)
def oops(e):
    return traceback.format_exc(), 500
```

## What changed for each category in Python code?

| 2025 | A Python example of the flaw | The usual Python control |
|------|------------------------------|--------------------------|
| A01 | `open(BASE + request.args["f"])`; `requests.get(request.args["url"])` (SSRF, now here) | `Path.resolve()` with `is_relative_to()`; an allow list of hosts |
| A02 | `DEBUG = True` in production; `xml.etree` on untrusted XML | `manage.py check --deploy`; `defusedxml` |
| A03 | An unpinned dependency that runs code at import | Hash-pinned requirements, pip-audit, an SBOM |
| A04 | `hashlib.md5(password)`; `random.random()` for a reset token | `hashlib.scrypt`; the `secrets` module |
| A05 | `cursor.execute(f"... '{name}'")`; `os.system("ping " + host)` | Parameterized queries; `subprocess.run([...])` |
| A06 | A payment flow with no limit on retries | Threat modeling, secure defaults |
| A07 | `jwt.decode(token, options={"verify_signature": False})` | PyJWT with an explicit `algorithms` list |
| A08 | `pickle.loads(request.data)`; `yaml.load(body)` | `json`; `yaml.safe_load`; signed payloads |
| A09 | An attack that reaches the database and leaves no log line | `logging` to a central store, with alerts |
| A10 | `except Exception: return True`; tracebacks in responses | Fail closed; production error pages |

## Which OWASP Top 10 2025 categories does es-python detect at runtime?

es-python reports and blocks the attacks of five categories, and reports findings in the others. With its OWASP Top 10 rule template, Report and Raise mode blocks:

- **A01:** path traversal, zip and tar extraction escapes, null bytes in paths, and SSRF to an address the request chose.
- **A02:** XXE and XML entity bombs, and a debug console reachable from the network.
- **A05:** shell commands, `eval` and `exec`, SQL through every driver, NoSQL, Cypher, XPath, LDAP, server-side template injection, `xss mark_safe` and CSV formulas.
- **A07:** a JWT accepted without its signature checked or with `none` as the algorithm, and a hardcoded credential reaching a log.
- **A08:** unsafe YAML loading and deserialization of untrusted data.

For the two new categories, es-python reports what an installed package does when it runs, the programs it starts and the addresses it connects to (A03), and error disclosure, catastrophic regular expressions and decompression bombs (A10). For A09, every attack that reaches an operation becomes an event with the client, the value and the call path, which you can forward to your SIEM. The full mapping is on [OWASP Top 10:2025 for Python](https://eyalsec.com/docs/owasp-top-10-python).

## What should a Python team do first about the 2025 changes?

Start with the two new categories, because they are the ones older checklists do not cover.

1. **A03:** pin and hash your requirements, run pip-audit in CI, and watch what dependencies do at runtime with `pytest --eyalsec-guard-deps` from the open-source [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard).
2. **A10:** search for broad `except` blocks that return a permissive value, and make sure production never returns a traceback.
3. **A01:** move your SSRF checks into the access control review, since OWASP now files them there.
4. **Everything at once:** run the test suite and a DAST scan against the app under es-python (`es-python -m pytest`, `es-python -m gunicorn app:app`) and read which flows really happened.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [OWASP Top 10:2025 for Python](https://eyalsec.com/docs/owasp-top-10-python), [Python supply chain at runtime](https://eyalsec.com/docs/python-supply-chain-runtime) and [Python security for teams and audits](https://eyalsec.com/docs/python-security-teams).

## Further reading

- [OWASP Top 10:2025](https://owasp.org/Top10/2025/), the list itself
- [What changed in OWASP Top 10 2025](https://blog.qualys.com/qualys-insights/2026/06/15/what-changed-in-owasp-top-10-2025-and-recommendations-for-each-category), from Qualys
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/), the control for each risk
