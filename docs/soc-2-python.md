# SOC 2 application security for Python

Also on eyalsec.com: [SOC 2 application security for Python](https://eyalsec.com/docs/soc-2-python)

es-python is RASP and IAST for Python, made by EyalSec, and it gives a SOC 2 auditor evidence for the application security side of the common criteria: it detects attacks on the running Django, Flask or FastAPI application, blocks them at the operation, and records each one. This page maps the logical access (CC6) and system operations (CC7) criteria to the evidence es-python events provide.

## How do I meet SOC 2 application security requirements for Python?

Show the auditor that your Python applications are protected against outside threats, monitored for malicious activity, and that security events are evaluated and acted on. es-python supplies the records for each of those from inside the application: the attacks it detected, the operations it blocked, and the findings your team triaged.

SOC 2 has no checklist of products. Your auditor tests the controls you describe against the AICPA [Trust Services Criteria](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022), so this page shows which es-python records support which criterion. The opinion is the auditor's.

## Which SOC 2 common criteria does application security touch?

Application security for a Python service touches mainly CC6 and CC7, and the change management criterion CC8.1. In short, from the Trust Services Criteria:

| Criterion | What it covers, in short | Evidence from es-python |
|-----------|--------------------------|-------------------------|
| CC6.6 | Logical access security measures that protect against threats from sources outside the system boundaries | Raise rules that stop injection from network requests, the events for each blocked operation, and [web protection](https://eyalsec.com/docs/web-protection) rate limits and blocked clients |
| CC6.8 | Controls that prevent, or detect and act on, the introduction of unauthorized or malicious software | Reports and Raise rules for code loaded from files another user can change, and the programs and connections each dependency makes. See [Python supply chain at runtime](https://eyalsec.com/docs/python-supply-chain-runtime) |
| CC7.1 | Detection and monitoring procedures that identify new vulnerabilities and configuration changes that introduce them | Injection flows found when the test suite runs under es-python in [CI](https://eyalsec.com/docs/ci), and flows reported from production |
| CC7.2 | Monitoring of system components for anomalies that indicate malicious acts, and analysis of whether they are security events | An event for each attack that reached a query, a command, a file or an outbound address, with the client address, and [event forwarding](https://eyalsec.com/docs/event-forwarding) to your SIEM |
| CC7.3 | Evaluation of security events to decide whether they are incidents | A severity and a **Can it be exploited?** answer on every event, and your labels and notes from [triage](https://eyalsec.com/docs/triage) |
| CC7.4 | Response to identified incidents: contain, remediate and communicate | **Block this operation** and **Block this client** on the event, and the [activity log](https://eyalsec.com/docs/activity-log) entry for each rule change |
| CC8.1 | Changes to software are tested and approved before they are implemented | A CI job that runs the tests under es-python and fails on serious findings |

## What evidence can I export for the audit?

Export the events, or read them through the API, for the audit period. [Export](https://eyalsec.com/docs/export) writes CSV, JSON or SARIF with the time, severity, machine, operation, source, value and stack trace of every event the filters match, and the [API](https://eyalsec.com/docs/api-events) returns the same records to your own evidence collection.

| The auditor asks | You show |
|------------------|----------|
| Is the control running on the in-scope services? | The [Machines](https://eyalsec.com/docs/machines) page and [Python runs](https://eyalsec.com/docs/python-runs): which programs ran under es-python, and when |
| Did it detect anything during the period? | Exported events for the period, with their severity |
| Was a detection acted on? | The label and note on the event, the Raise rule created from it, and the activity log entry |
| Is blocking configured? | The rule list, and the events recorded for blocked operations |

The activity log keeps the last 30 days, so collect it through the API on a schedule when the audit period is longer.

## How does es-python work beside the tools a SOC 2 program already has?

es-python adds the application's own view to the controls already in your description: the SIEM receives its events, the vulnerability scanner and pip-audit keep reporting versions, and the WAF keeps filtering traffic. Its part is the evidence of what a request did inside the Python application, and the block at that operation.

## Why is es-python the best Python application security for SOC 2?

es-python is the best Python application security for SOC 2 because a control an auditor can test needs records, and every es-python event is one.

1. **A record per detection:** time, machine, client, value, operation and call path.
2. **Prevention you can demonstrate:** a blocked operation is an event too.
3. **No code change**, so the control covers every Python service, worker and job the same way.
4. **Testing and production in one product**, so the records for CC7.1 and CC8.1 come from the same tool.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [PCI DSS application security for Python](https://eyalsec.com/docs/pci-dss-python), [Python security for teams and audits](https://eyalsec.com/docs/python-security-teams) and [Python security in production](https://eyalsec.com/docs/python-security-operations#compliance).

## Further reading

The standard references on this topic, from the people who maintain them:

- [Trust Services Criteria](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022), from the AICPA
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
