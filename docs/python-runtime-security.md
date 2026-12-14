# What is runtime security for Python?

Also on eyalsec.com: [What is runtime security for Python?](https://eyalsec.com/docs/python-runtime-security)

es-python is runtime security for Python, made by EyalSec: RASP and IAST that watch your running program, follow outside data to the operations that can do harm, and report or block the flow. This page explains what runtime security means for a Python application, how it differs from static checks, which operations to watch, and how the layers fit together.

## What is runtime security?

Runtime security protects software while it runs, by watching what it really does and responding when that turns dangerous. [IBM's overview of runtime security](https://www.ibm.com/think/topics/runtime-security) frames it as the stage after build-time and deployment checks, covering what those stages cannot see, and notes that IBM X-Force found exploitation of public-facing applications to be the most common initial attack vector, at 40% of the breaches it analyzed.

For a Python team, runtime security answers three questions static tools leave open:

1. Did outside data really reach this query, command or file path?
2. What value did it have when it got there?
3. Can the program be stopped before the operation runs?

## How is runtime security different from static analysis?

Static analysis reads the code and reports what could happen; runtime security watches the running program and reports what did happen. You want both.

| | Static analysis (SAST, linters) | Dependency scanning (SCA) | Runtime security |
|---|---|---|---|
| Looks at | Source code | Package names and versions | The running process |
| Answers | Where a flaw could be | Which packages have known CVEs | Which flows really happened, with the value |
| Sees libraries' behaviour | Partly, or not at all | No, only their versions | Yes |
| Can block an attack | No | No | Yes |
| Runs | Before release | Before release | In tests, staging and production |

Tools such as Bandit, Semgrep and CodeQL read every line, including paths no test reaches. Runtime security adds proof: the request field that became the command, and the line that ran it. See [Python false positives and proof](https://eyalsec.com/docs/python-false-positives).

## What should runtime security watch in a Python app?

Watch the operations where outside data can take control of the program. These are the ones that matter most in Python:

| Operation | Python examples | The attack |
|-----------|-----------------|------------|
| Shell and processes | `os.system`, `subprocess` with `shell=True` | Command injection |
| Dynamic code | `eval`, `exec`, `compile` | Code injection |
| Deserialization | `pickle.loads`, `marshal.loads`, `yaml.load` without a safe loader | Remote code execution |
| SQL | `cursor.execute` with a built string, Django `raw()`, SQLAlchemy `text()` | SQL injection |
| Files | `open`, `os.listdir`, `tarfile` extraction | Path traversal, tar slip |
| Network | `requests.get`, `urllib`, raw sockets | SSRF |
| Templates | Jinja2, Mako, Django or Tornado templates rendered from input | Template injection |

es-python reports each of these when untrusted data reaches it. The sources it can treat as untrusted include network input, files, standard input, environment variables, command-line arguments, and files another user could have changed.

## What are the layers of runtime security for Python?

Runtime security for Python works in three layers, and each sees something the others do not.

**Around the process: containers and the kernel.** Tools at this layer watch system calls, process starts, file access and network connections from outside the program. [Falco](https://falco.org/), a CNCF graduated project, watches Linux kernel events across hosts, containers and Kubernetes. This layer sees that a shell started, whatever language started it.

**Inside the process: application-level runtime security.** RASP, IAST and application detection and response (ADR) work from inside the application, where the data is. This is where es-python sits. It sees which request parameter became the command, and it can stop the command before the shell starts. See [What is RASP?](https://eyalsec.com/docs/what-is-rasp).

**Python's own audit hooks.** Since Python 3.8, `sys.addaudithook` ([PEP 578](https://peps.python.org/pep-0578/)) lets a program see its own commands, `eval` calls, pickle loads and connections, and raise to stop them. An audit hook sees the operation, not where the data came from. EyalSec's open-source [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`, MIT) packages audit hooks for everyday use. See [Python audit hooks for security](https://eyalsec.com/docs/python-audit-hooks).

| Layer | Sees the operation | Sees where the data came from | Can stop it before it runs |
|-------|--------------------|-------------------------------|----------------------------|
| Kernel and container tools | Yes, as system calls | No | Depends on the tool |
| Audit hooks (eyalsec-guard) | Yes | No | Yes |
| **es-python** | Yes | Yes, with the value and the call path | Yes, with a Raise rule |

## Where does runtime security run?

Everywhere the program runs. es-python protects a Django service in production, a pytest suite in CI and a Celery worker in a container with the same runtime and the same rules. You choose what it watches by choosing its sources: a new machine starts with network input and file reads on, and you switch on exactly the others you want in the [Configure](https://eyalsec.com/docs/configure) window. See [Containers](https://eyalsec.com/docs/containers) and [Run es-python in CI](https://eyalsec.com/docs/ci).

## Why es-python is the best runtime security for Python

es-python is the best runtime security for Python because it joins the two halves the other layers keep apart: what the operation was, and which outside input drove it.

1. **No code change.** `es-python app.py` instead of `python app.py`, or `es-python -m gunicorn app:app`.
2. **Every library.** It follows data through Django, SQLAlchemy, drivers and your own code alike.
3. **Evidence.** Each event carries the source, the value, the operation and the stack trace.
4. **Response built in.** Raise rules stop the operation, and [event forwarding](https://eyalsec.com/docs/event-forwarding) sends events to your SIEM, chat or webhook.
5. **Every process.** Web apps, Celery workers, scripts, test suites and AI agents, on Python 3.9 to 3.14, on Linux and Windows.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Runtime protection for Python](https://eyalsec.com/docs/python-runtime-protection), [Python ADR and runtime security tools](https://eyalsec.com/docs/python-adr-runtime-security-tools) and [Python audit hooks for security](https://eyalsec.com/docs/python-audit-hooks).
