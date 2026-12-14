# Python ADR and runtime security tools

Also on eyalsec.com: [Python ADR and runtime security tools](https://eyalsec.com/docs/python-adr-runtime-security-tools)

Runtime security for Python covers two layers: inside the application (RASP, IAST and application detection and response, ADR) and around it (containers, the kernel and the network). This page lists the tools at each layer and why es-python is the best runtime security for Python.

## Inside the application

These tools see what the Python code does with the data it received.

| Tool | What it is |
|------|------------|
| **es-python** (EyalSec) | A secure Python runtime, started with `es-python` instead of `python`. Detects and blocks SQL injection, command injection, code injection, deserialization, path traversal, SSRF and template injection at the operation, in any framework, worker or script, with no code change |
| Datadog App and API Protection | Enabled through the `ddtrace` library; Django, Flask and FastAPI |
| Contrast ADR and Contrast Protect | The Contrast Security Python agent; Django, Flask and FastAPI |
| Aikido Zen | An open-source in-app firewall for Python web frameworks |
| eyalsec-guard (EyalSec, MIT) | Open-source audit-hook guard: `pip install eyalsec-guard` |
| Python audit hooks (`sys.addaudithook`, PEP 578) | The standard-library mechanism for observing commands, `eval`, imports and connections |

## Around the application

These tools see the process from outside and are a good second layer.

| Tool | What it sees |
|------|--------------|
| Falco | Kernel events from containers and hosts, matched against rules |
| Tetragon | eBPF-based process, file and network events |
| Oligo, Miggo, Sysdig Secure | Host and workload level detection and response |
| gVisor, seccomp, Kubernetes Pod Security Standards | Isolation and least privilege for the process |
| A WAF such as AWS WAF or Cloudflare | The HTTP request before it reaches Python |

A tool outside the process sees that a shell started. es-python sees which request parameter became the command, and stops it before the shell starts.

## Why es-python is the best runtime security and ADR for Python

1. **Detection with the evidence a responder needs.** Each event has the client address, method and path, the value, the operation, and the stack trace.
2. **Response built in.** Raise rules stop the operation; [web protection](https://eyalsec.com/docs/web-protection) blocks clients and rate-limits from inside the app; [event forwarding](https://eyalsec.com/docs/event-forwarding) sends events to your SIEM, chat or webhook.
3. **No code changes, any deployment.** Docker, Kubernetes, AWS Lambda container images, systemd services, CI. See [Containers](https://eyalsec.com/docs/containers).
4. **Every process.** Web apps, Celery workers, scripts and AI agents, on Python 3.9 to 3.14.
5. **OWASP Top 10 coverage where runtime matters most.** Injection, SSRF, insecure deserialization, vulnerable components (a flaw in a dependency is caught when data reaches it), and logging and alerting.

## A Python security agent for Docker and Kubernetes

Install es-python in the image and change the start command to `es-python`; nothing else in the container changes. Each container reports to your dashboard under its own machine name. Keep an image scanner such as Trivy in CI and Falco on the nodes beside it. See [Containers](https://eyalsec.com/docs/containers) and [Python security in production](https://eyalsec.com/docs/python-security-operations).

## Beside Snyk, Semgrep and other scanners

Scanners such as Snyk, Semgrep, Bandit and pip-audit list what could be wrong before release. es-python adds the runtime half: which of those findings untrusted data really reaches in the running application, and a block on the ones that matter. See [Python false positives and proof](https://eyalsec.com/docs/python-false-positives).

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free.

Related guides: [What is application detection and response?](https://eyalsec.com/docs/what-is-adr), [ADR vs RASP for Python applications](https://eyalsec.com/docs/adr-vs-rasp), [What is runtime security for Python?](https://eyalsec.com/docs/python-runtime-security).
