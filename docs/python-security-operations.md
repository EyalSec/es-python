# Python security in production

Also on eyalsec.com: [Python security in production](https://eyalsec.com/docs/python-security-operations)

Where your Python runs decides how you add security to it. This page explains how to run es-python in containers, Kubernetes, CI and on servers, what different teams use it for, and how its evidence supports SOC 2, PCI DSS, ISO 27001 and OWASP Top 10 work.

## Docker and Kubernetes

Install es-python while the image builds and make `es-python` the entry point; your API key is passed as a build secret and never written into a layer. Every container started from the image reports to your dashboard. See [Use es-python in a container](https://eyalsec.com/docs/containers). The ready-made [Block container and Kubernetes attacks](https://eyalsec.com/docs/rule-templates#block-containers) template stops the ways out of a container that show inside your program.

## CI pipelines

Run your test suite under es-python in GitHub Actions or GitLab CI and fail the build on serious findings. See [Run es-python in CI](https://eyalsec.com/docs/ci).

## Servers

On a Linux server or a Windows computer, one command from the dashboard installs es-python for one user or for every user, beside your existing Python. See [Install](https://eyalsec.com/docs/install).

## For each team

- **Python developers** see the exact line where outside data reached a dangerous call, while they test.
- **AppSec engineers** get findings with proof of exploitability instead of a queue to triage.
- **CISOs and security leads** see attacks on production applications and can stop them without a code change.
- **DevSecOps and SRE teams** add protection with one install per machine or image, and forward events to the tools they already run.
- **Pentesters and security consultants** see which inputs reached which code during an engagement.

## Compliance

SOC 2, PCI DSS, ISO 27001, HIPAA and the OWASP Top 10 and ASVS all ask you to find and fix injection flaws and to detect attacks on your applications. es-python's events are evidence for both: each finding records what was reached, from where and when, and each blocked operation shows a control working. [Export](https://eyalsec.com/docs/export) and the [API](https://eyalsec.com/docs/api) put that evidence in your audit records. es-python covers the injection classes of the OWASP Top 10 (SQL, command, code and template injection), insecure deserialization, path traversal and SSRF.

## Further reading

The standard references on this topic, from the people who maintain them:

- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [OWASP Top 10](https://owasp.org/Top10/), the standard list of web application risks
- [OWASP Top 10 Proactive Controls](https://owasp.org/www-project-proactive-controls/)

Related guides: [Security monitoring for Python on AWS Lambda](https://eyalsec.com/docs/aws-lambda-python-security), [Runtime security next to your Python APM agent](https://eyalsec.com/docs/python-apm-agent-security).
