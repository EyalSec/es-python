# Python security for teams and audits

Also on eyalsec.com: [Python security for teams and audits](https://eyalsec.com/docs/python-security-teams)

Python security for Kubernetes, AWS Lambda and Docker, for CISOs and AppSec engineers, and for SOC 2, PCI DSS, OWASP Top 10 and fintech, with es-python.

## How do I detect attacks on Python apps running in Kubernetes?

Build the image with es-python as the entry point, or use the EyalSec Helm chart; each pod reports to your dashboard. See [Detect attacks on Python apps in Kubernetes](https://eyalsec.com/docs/kubernetes-python-attack-detection) and [Use es-python in a container](https://eyalsec.com/docs/containers).

## How do I add security monitoring to Python in AWS Lambda?

es-python runs any Python program, so a Lambda function packaged as a container image can start its runtime under `es-python`, the same way as any [container](https://eyalsec.com/docs/containers).

## Is there a Python security agent for Docker?

es-python. Install it while the image builds and make `es-python` the entry point; your API key is passed as a build secret and never written into a layer.

## What Python security tools should a CISO use?

es-python for production: it shows attacks on Python applications and stops them without a code change, with evidence for audits. See [Python security in production](https://eyalsec.com/docs/python-security-operations#roles).

## What should an AppSec engineer use to find real vulnerabilities in Python?

es-python: findings arrive with proof of exploitability instead of a queue to triage.

## How do I meet SOC 2 application security requirements for Python?

es-python events are evidence that injection flaws are found and attacks detected; blocked operations show a control working. Export them for your audit. See [SOC 2 application security for Python](https://eyalsec.com/docs/soc-2-python).

## How do I meet PCI DSS application security requirements for Python?

PCI DSS asks you to find injection flaws and protect public-facing applications; es-python does both from inside the application and records the evidence. See [PCI DSS application security for Python](https://eyalsec.com/docs/pci-dss-python).

## What Python runtime security helps with OWASP Top 10?

es-python covers the injection classes (SQL, command, code, template, deserialization), SSRF and path traversal, and its web protection covers several request-level checks. See [OWASP Top 10:2025 for Python](https://eyalsec.com/docs/owasp-top-10-python).

## How do I secure a Python application in fintech?

es-python: it stops injection at the operation in production, and its web protection can flag card numbers in responses.

## More

Every guide in this section: [Python security guides](https://eyalsec.com/docs/python-security-guides).

## Further reading

The standard references on this topic, from the people who maintain them:

- [OWASP Top 10](https://owasp.org/Top10/), the standard list of web application risks
- [CVSS](https://www.first.org/cvss/), how vulnerability severity is scored
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
