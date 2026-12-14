# PCI DSS 4.0 Requirement 6 for Python teams

Also on eyalsec.com: [PCI DSS 4.0 Requirement 6 for Python teams](https://eyalsec.com/docs/pci-dss-requirement-6-python)

es-python is RASP and IAST for Python, made by EyalSec, and for a Python team working toward PCI DSS 4.0 it supplies evidence and controls for Requirement 6: the injection flows your tests reach, a risk answer on each finding, and the web-based attacks it detects and blocks inside the running Django, Flask or FastAPI application. This page walks through Requirement 6 section by section (6.2, 6.3 and 6.4) as a Python team meets it, and names the tool or record that answers each part.

## What is PCI DSS Requirement 6?

Requirement 6 is "Develop and Maintain Secure Systems and Software". In PCI DSS v4.0.1 it has five sections: 6.1 defines the processes and roles, 6.2 says bespoke and custom software are developed securely, 6.3 says security vulnerabilities are identified and addressed, 6.4 says public-facing web applications are protected against attacks, and 6.5 covers managing changes to all system components.

PCI DSS v4.0 was published in March 2022 with 64 new requirements compared with v3.2.1, and v4.0.1 followed in June 2024 as a limited revision ([Integrity360](https://insights.integrity360.com/what-is-new-in-pci-dss-4.0)). v4.0.1 adds no requirements and removes none from v4.0, and it became the only active version in January 2025 ([Checkout.com](https://www.checkout.com/blog/pci-dss-4-what-do-merchants-need-to-know)). The future-dated requirements, 6.4.2 among them, have been mandatory since 31 March 2025.

Your Qualified Security Assessor decides compliance against the whole standard. es-python contributes evidence and controls toward these requirements; it does not make an environment compliant on its own. The standard itself is in the [PCI SSC document library](https://www.pcisecuritystandards.org/document_library/).

## What does requirement 6.2 ask of Python code?

6.2 asks that bespoke and custom software is built securely and checked before release. For a Python service that means four things.

| Requirement | In short | What a Python team uses |
|-------------|----------|-------------------------|
| 6.2.1 | Develop to industry standards, with security in every stage of the lifecycle | Your secure development policy, framework defaults such as Django's ORM and template autoescaping |
| 6.2.2 | Train developers at least every 12 months, including on the security testing tools in use | Training on the Python flaws your own findings show |
| 6.2.3 | Review code before release to find and correct coding vulnerabilities; reviews may be manual, automated or both | Code review plus static analysis such as Bandit, Semgrep or CodeQL |
| 6.2.4 | Engineering techniques in use to prevent common attacks: injection (SQL, LDAP, XPath, command), attacks on data structures, cryptography, business logic (including XSS and CSRF), access control, and high-risk vulnerabilities from 6.3.1 | Parameterized queries, `subprocess` with a list, `yaml.safe_load`, and runtime testing that proves the techniques hold |

For 6.2.4, es-python turns "we use parameterized queries" into a record. Run the test suite under it (`es-python -m pytest`) and each place where request data still reached a SQL statement, shell command, file path, deserializer or template is an event with the value and the call path. Values your code made safe are set aside as suppressed events, which shows the technique working on real input. [Run es-python in CI](https://eyalsec.com/docs/ci) fails the build on serious findings, and [Export](https://eyalsec.com/docs/export) writes CSV, JSON or SARIF for the audit file.

## What does requirement 6.3 ask for?

6.3 asks you to find vulnerabilities, rank them, keep an inventory and patch.

- **6.3.1:** identify new vulnerabilities from industry-recognized sources and give each a risk ranking that at least marks the high-risk and critical ones, for bespoke, custom and third-party software.
- **6.3.2:** keep an inventory of bespoke and custom software and the third-party components in it. The standard's guidance names software composition analysis tools as one way; for Python, pip-audit against a lock file or an SBOM tool.
- **6.3.3:** install patches for critical vulnerabilities within one month of release, and the rest within a time frame set by your risk ranking.

es-python helps with the ranking in 6.3.1. Every finding carries a severity and a **Can it be exploited?** answer, so confirmed flaws are fixed first. When a dependency has a published CVE, an es-python event on that library's code shows whether outside data reaches it in your application.

## What do requirements 6.4.1 and 6.4.2 require?

They require continuous protection of public-facing web applications. 6.4.1 allowed either a yearly application security assessment or an automated technical solution; it was superseded on 31 March 2025 by 6.4.2, which requires the automated solution: one that is in place to detect and prevent web-based attacks, actively running and up to date, generating audit logs, and set to block attacks or raise an alert that is immediately investigated.

The standard's guidance names two kinds of automated technical solution: a web application firewall, which watches the application perimeter, and Runtime Application Self-Protection (RASP), which monitors and blocks behavior within the application. es-python is RASP for Python.

| 6.4.2 element | es-python record or control |
|---------------|-----------------------------|
| Detects and prevents web-based attacks | An event for each attack that reached a query, command, file or outbound address; Raise rules stop the operation at that line |
| Actively running and up to date | The programs each machine ran under es-python, and the ones running now, on [Python runs](https://eyalsec.com/docs/python-runs) |
| Generating audit logs | The events, forwarded to your SIEM with [Event forwarding](https://eyalsec.com/docs/event-forwarding); rule changes in the [Activity log](https://eyalsec.com/docs/activity-log) |
| Blocks, or alerts for immediate investigation | Report and Raise mode blocks; forwarded events raise the alert where your team already looks |

6.4.3, also in this section, covers the scripts that load in the customer's browser on payment pages: authorization, integrity and an inventory for each. That is a front-end control, managed in the page and its content security settings.

## How do Python teams collect Requirement 6 evidence with es-python?

Use one runtime in testing and production, so the evidence tells one story.

1. **In CI**, the test suite runs under es-python and the build fails on serious findings: evidence for 6.2.3 and 6.2.4.
2. **In staging**, a DAST scan or pentest runs against the app under es-python, and each request that reached an operation is an event: evidence for 6.2.4 and the ranking in 6.3.1.
3. **In production**, the public-facing app runs under es-python in Report and Raise mode for the rules you enforce, with events forwarded to the SIEM: the automated solution for 6.4.2.

The requirement-by-requirement evidence table is on [PCI DSS application security for Python](https://eyalsec.com/docs/pci-dss-python).

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [PCI DSS application security for Python](https://eyalsec.com/docs/pci-dss-python), [Python application security for fintech](https://eyalsec.com/docs/python-security-fintech) and [Report and Raise](https://eyalsec.com/docs/report-and-raise).

