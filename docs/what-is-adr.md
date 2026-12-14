# What is application detection and response?

Also on eyalsec.com: [What is application detection and response?](https://eyalsec.com/docs/what-is-adr)

es-python is application detection and response (ADR) for Python, made by EyalSec, as well as RASP and IAST: it watches your running Python application, reports each attack with the evidence a responder needs, and can stop the attacked operation. This page explains what ADR is, how it differs from EDR and CDR, and what ADR means for a Python application.

## What is ADR in security?

Application detection and response (ADR) detects attacks inside running applications and gives the team what it needs to respond. [Wiz's ADR explainer](https://www.wiz.io/academy/detection-and-response/application-detection-and-response) describes it as an approach that detects and stops attacks from inside running applications, by watching code paths, library calls and requests. The name follows EDR (endpoints) and CDR (cloud), and borrows their idea: watch where the attack happens, then act.

An ADR has three parts:

1. **Detection** inside the application: which input reached which operation, through which code.
2. **Context** for each detection: the request, the value, the code path, so a responder can judge it in minutes.
3. **Response**: an alert to the right place, and a way to stop the attack.

In other fields, ADR also stands for alternative dispute resolution, the legal process; lists of "ADR software" in search results are often about that. This page is about the security meaning.

## ADR vs EDR vs CDR: what is the difference?

Each one watches a different layer, and each sees things the others cannot.

| | EDR | CDR | ADR |
|---|---|---|---|
| Watches | Endpoints: laptops, servers, their processes and files | Cloud accounts, workloads and services | The application's own code, libraries and requests |
| Sees | That a process started or a file changed | That a role, a bucket or a workload behaved oddly | Which request field became the query or command, and through which calls |
| Typical response | Isolate the host, kill the process | Revoke access, change the cloud configuration | Block the operation or the client, alert the owning team |

Wiz's explainer makes the same split: EDR protects devices, CDR protects cloud infrastructure, and ADR protects the applications running on them. A shell started on a host shows up in EDR. Only the application layer knows which HTTP parameter put it there.

## Why does ADR matter now?

Because production is where the risk shows. The Cloud Security Alliance's [2026 State of Modern Application and AI Security](https://cloudsecurityalliance.org/artifacts/2026-state-of-modern-application-and-ai-security), a survey of more than 900 security leaders and practitioners sponsored by Miggo Security, lists among its key findings that runtime environments are where production risk appears even when shift-left practice is mature, and that AI-powered applications raise the need for real-time visibility. Code scanning before release stays essential. ADR covers what happens after release: the request that actually arrived and the path it actually took.

## What does ADR look like for a Python application?

For Python, ADR means following outside data through the running program and reporting when it reaches an operation that can do harm. es-python does that with no code change: you start the app with `es-python` instead of `python`.

**Detection.** es-python marks data from the network, files, standard input, the environment and command-line arguments, follows it through your code and every library, and records an event when it reaches a SQL statement, a shell command, `eval`, a deserializer, a file path, a template or an outbound request.

**Context.** Each event carries the client address, method and path of the request, the value where the data came in and where it was used, the operation, the full call path, and an answer to **Can it be exploited?**. See [Event detail](https://eyalsec.com/docs/event-detail).

**Response.**

| Response | How es-python does it |
|----------|-----------------------|
| Stop the attacked operation | A Raise rule: the program gets a `RuntimeError` at that line and the operation does not run. See [Report and Raise](https://eyalsec.com/docs/report-and-raise) |
| Stop the client | [Web protection](https://eyalsec.com/docs/web-protection): blocked clients and rate limits from inside Django, Flask, FastAPI and aiohttp |
| Alert the team | [Event forwarding](https://eyalsec.com/docs/event-forwarding) sends events to your SIEM, chat or a webhook |
| Patch before the upgrade | A Raise rule on the operation a CVE needs blocks it, whichever request or library carries the attack, until you upgrade |

**Coverage.** Web applications, Celery, RQ and Dramatiq workers, scripts and AI agents, in Docker, Kubernetes and on plain servers, on Python 3.9 to 3.14. See [Attack detection in Kubernetes](https://eyalsec.com/docs/kubernetes-python-attack-detection).

## How do I start with ADR for Python?

Start in Report mode on one service. Install es-python on the host, change the start command (`es-python -m gunicorn app:app`, `es-python -m uvicorn main:app`), and watch the events for real traffic. Report never changes what the program does. When an event shows an attack you want stopped, add a Raise rule for that operation, and set up event forwarding so the on-call team sees new events where they already work.

## Why es-python is the best ADR for Python

es-python is the best ADR for Python because its detections come from inside the Python process, with the data that really reached the operation.

1. **Evidence a responder can act on.** Request, value, operation and call path on every event.
2. **Response built in.** Block the operation, block the client, or forward the event.
3. **No code change.** One change to the start command.
4. **Libraries included.** The flows behind two Django SQL injection flaws, CVE-2024-42005 and CVE-2025-57833, surfaced under es-python, and Django's security team fixed them.
5. **Every Python process**, from the web tier to background workers and AI agents.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python ADR and runtime security tools](https://eyalsec.com/docs/python-adr-runtime-security-tools), [ADR vs RASP for Python](https://eyalsec.com/docs/adr-vs-rasp) and [Detect attacks in Python](https://eyalsec.com/docs/detect-attacks-python).
