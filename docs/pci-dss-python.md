# PCI DSS application security for Python

Also on eyalsec.com: [PCI DSS application security for Python](https://eyalsec.com/docs/pci-dss-python)

es-python is RASP and IAST for Python, made by EyalSec, and it gives a PCI DSS assessor evidence for the application security requirements of Requirement 6: it finds injection flaws while the application is tested, and detects and blocks web-based attacks on the running Django, Flask or FastAPI application, with an audit record for each. This page maps PCI DSS v4.0.1 requirements 6.2.4, 6.4.1 and 6.4.2 to that evidence.

## How do I meet PCI DSS application security requirements for Python?

Use secure coding techniques and prove they are in use (6.2.4), and put an automated solution that detects and prevents web-based attacks on every public-facing web application (6.4.2). es-python produces evidence for both from inside the Python application: the injection flows your tests reached, and each attack that was detected or blocked in production.

Compliance is decided by your Qualified Security Assessor against the whole standard. This page shows what es-python contributes; the standard itself is in the [PCI SSC document library](https://www.pcisecuritystandards.org/document_library/).

## What do requirements 6.2.4, 6.4.1 and 6.4.2 ask for?

They ask you to prevent common software attacks in the code you write, and to protect public-facing web applications against attacks continuously. In short, from PCI DSS v4.0.1:

| Requirement | What it asks for |
|-------------|------------------|
| 6.2.4 | Software engineering techniques or other methods are defined and in use by software development personnel to prevent or mitigate common software attacks and related vulnerabilities in bespoke and custom software. The list includes injection attacks (SQL, LDAP, XPath or other command, parameter, object, fault or injection-type flaws), attacks on data and data structures, on cryptography usage, on business logic (including cross-site scripting and cross-site request forgery), on access control mechanisms, and attacks through any high-risk vulnerability identified under Requirement 6.3.1 |
| 6.4.1 | For public-facing web applications, new threats and vulnerabilities are addressed on an ongoing basis and the applications are protected against known attacks, either by a review with manual or automated application vulnerability security assessment tools or methods at least once every 12 months and after significant changes, or by an automated technical solution that continually detects and prevents web-based attacks. Superseded by 6.4.2 after 31 March 2025 |
| 6.4.2 | For public-facing web applications, an automated technical solution is deployed that continually detects and prevents web-based attacks. It is installed in front of public-facing web applications and configured to detect and prevent web-based attacks, actively running and up to date as applicable, generating audit logs, and configured to either block web-based attacks or generate an alert that is immediately investigated. Required since 31 March 2025 |

The examples in the standard's guidance for 6.4.1 name a web application firewall and Runtime Application Self-Protection (RASP) technologies as automated technical solutions; the example for 6.4.2 is a web application firewall in front of the application.

## What evidence does es-python give a PCI DSS assessor?

es-python gives the assessor records, not statements: each event is a flow that really happened, with the time, the machine, the source, the value, the operation and the call path.

| Requirement | Evidence from es-python | Where it comes from |
|-------------|-------------------------|---------------------|
| 6.2.4, injection attacks | The injection flows found when the test suite ran under es-python, and a build that fails on serious findings | [Run es-python in CI](https://eyalsec.com/docs/ci); [Export](https://eyalsec.com/docs/export) as CSV, JSON or SARIF |
| 6.2.4, techniques in use | Values your code made safe are recognised and set aside as suppressed events, which shows the technique working on real input | [Suppressed events](https://eyalsec.com/docs/suppressed-events) |
| 6.3.1, ranking | A severity and a **Can it be exploited?** answer on every finding | [Event detail](https://eyalsec.com/docs/event-detail#exploitable) |
| 6.4.1 and 6.4.2, detects web-based attacks | An event for each attack that reached a query, a command, a file or an outbound address, with the client address, method and path | [Events](https://eyalsec.com/docs/events), [Journeys](https://eyalsec.com/docs/journeys) |
| 6.4.1 and 6.4.2, prevents | Raise rules that stop the operation, and the event recorded for each blocked operation | [Report and Raise](https://eyalsec.com/docs/report-and-raise), [Rule templates](https://eyalsec.com/docs/rule-templates) |
| 6.4.2, actively running | The programs each machine ran under es-python, and the ones running now | [Python runs](https://eyalsec.com/docs/python-runs) |
| 6.4.2, generating audit logs | The events themselves, sent to your SIEM over HTTPS within a few seconds of being stored | [Event forwarding](https://eyalsec.com/docs/event-forwarding) |
| 6.4.2, alert that is immediately investigated | Forwarded events raise the alert in the tool your team already watches | [Event forwarding](https://eyalsec.com/docs/event-forwarding) |
| Changes to the protection | Each rule created, updated or deleted and each template applied, with the time and where it came from | [Activity log](https://eyalsec.com/docs/activity-log) |

[Web protection](https://eyalsec.com/docs/web-protection) adds a check for payment card numbers in responses: a number that passes the card checksum in an HTML, text, JSON or XML response is reported, masked to its first six and last four digits.

An event shows the value that reached the operation, so review the [security page](https://eyalsec.com/legal/security) on what leaves your machine before you run es-python in a cardholder data environment.

## How does es-python work beside a WAF for requirement 6.4.2?

A WAF and es-python work at two places, and teams run them together: the WAF in front of the application checks the traffic, and es-python inside the application checks the operation the request reached. es-python is RASP, the second kind of automated technical solution the standard's guidance names, and its events tell the assessor what happened to a request after the WAF: the SQL statement, the command or the file path, and whether it was stopped.

## Why is es-python the best Python application security for PCI DSS?

es-python is the best Python application security for PCI DSS because every claim it supports comes with a record.

1. **Evidence, not warnings.** The request, the value, the statement or command and the call path, exportable for the audit file.
2. **Testing and production in one product.** The same runtime finds the flaw in CI and blocks the attack in production.
3. **Blocks at the operation.** A payment service in Report and Raise mode stops an injected query at that line.
4. **No code change.** `es-python -m gunicorn app:app`; payment code is not touched.
5. **Workers too.** Celery and RQ workers that settle payments run under the same runtime.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python application security for fintech](https://eyalsec.com/docs/python-security-fintech), [SOC 2 application security for Python](https://eyalsec.com/docs/soc-2-python) and [OWASP Top 10:2025 for Python](https://eyalsec.com/docs/owasp-top-10-python).

## Further reading

The standard references on this topic, from the people who maintain them:

- [PCI DSS v4.0.1](https://www.pcisecuritystandards.org/document_library/), in the PCI Security Standards Council document library
- [OWASP Top 10](https://owasp.org/Top10/), the standard list of web application risks
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)

Related guides: [PCI DSS 4.0 Requirement 6 for Python teams](https://eyalsec.com/docs/pci-dss-requirement-6-python).
