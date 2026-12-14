# ADR vs RASP for Python applications

Also on eyalsec.com: [ADR vs RASP for Python applications](https://eyalsec.com/docs/adr-vs-rasp)

es-python is RASP, IAST and application detection and response (ADR) for Python in one runtime, made by EyalSec: it detects attacks inside the running Python program, gives each one the evidence a responder needs, and blocks the attacked operation when you ask it to. This page explains how ADR and RASP differ, where they overlap, and what a Python team actually needs from them.

## What is the difference between ADR and RASP?

RASP is defined by blocking: it stops an attack inside the running application. ADR is defined by detection and response: it reports attacks on a running application so the team can investigate and act. Both work at the application layer, and both watch the application while it runs.

| | RASP | ADR |
|---|---|---|
| Main job | Stop the attacked operation | Detect the attack and drive the response |
| Output | A blocked operation, plus a record | An alert with context, sent to the people and tools that respond |
| Typical user | Application and platform teams | Security operations and incident response |
| Where the name came from | Coined by Gartner in the early 2010s | A newer term, modelled on EDR and CDR |

The history of the RASP name, and its relation to ADR, is told in [Rami McCarthy's essay on RASP](https://ramimac.me/rasp). Vendors that sell one or the other draw the line sharply. [Oligo's ADR vs RASP article](https://www.oligo.security/blog/adr-vs-rasp), for example, describes RASP as intercepting actions as code runs and ADR as observing behaviour and reporting anomalies to start incident response. Product listings show how blurred the line is in practice: [CyberSecTools' comparison](https://cybersectools.com/compare/oligo-cadr-vs-raven-runtime-adr) of two ADR products lists one as running inside the application and detecting attacks as they execute, the way RASP is usually described.

## Where do ADR and RASP overlap?

They overlap in the hard part: seeing, from inside the running application, that an attack is happening. Both need to know which input reached which operation, in your code and in your libraries. The difference is mostly what happens next.

| Capability | RASP | ADR | es-python |
|------------|------|-----|-----------|
| Watches the running application | Yes | Yes | Yes |
| Sees which input reached which operation | Yes | Yes | Yes, with the value and the call path |
| Records each attack with context | Usually | Yes | Yes, on every event |
| Sends alerts to SIEM or chat | Varies | Yes | Yes, with [event forwarding](https://eyalsec.com/docs/event-forwarding) |
| Stops the operation before it runs | Yes | Varies | Yes, with a Raise rule |
| Blocks abusive clients | Varies | Varies | Yes, with [web protection](https://eyalsec.com/docs/web-protection) |

Detection without blocking means an attack in progress is recorded and still runs. Blocking without context means the team cannot tell what was stopped or why. A Python team wants both from the same place.

## Which one does a Python team need?

A Python team needs detection and blocking together, decided on the real operation. In practice that is the question to ask of any product, whatever it is called:

1. **Does it see the operation?** The SQL statement the driver sends, the command that runs, the path that opens, the URL that is fetched.
2. **Does it know where the data came from?** A request field, a file, an environment variable, a database row.
3. **Does every alert carry evidence?** The value, the operation and the call path, so a responder can judge it in minutes.
4. **Can it stop the operation?** At that line, before it runs, and only where you chose.
5. **Does it cover every Python process?** Web servers, workers, scripts and AI agents, not only one framework.

es-python answers yes to all five. In Report mode it is ADR and IAST: each flow of untrusted data into a dangerous operation becomes an event with the client address, method and path, the value, the operation and the stack trace. In Report and Raise mode it is RASP: the operation does not run, the program gets a `RuntimeError` at that line, and the event is still recorded.

## How do I run detection first and blocking later?

Start every service in Report mode, then turn on blocking rule by rule.

1. Start the app under es-python: `es-python -m gunicorn app:app` or `es-python -m uvicorn main:app`.
2. Forward events to the tool your on-call team watches. See [Event forwarding](https://eyalsec.com/docs/event-forwarding).
3. Read the events for a while. Fix the code behind real findings, and hide flows you expect with a [rule](https://eyalsec.com/docs/rules).
4. Add a Raise rule for the operations you want stopped, such as command execution, code execution, deserialization and SQL injection. See [Report and Raise](https://eyalsec.com/docs/report-and-raise).

Everything a Raise rule does not match is still reported, so detection continues across the whole application while blocking covers what you chose.

## Do I still need tools outside the application?

Yes, as separate layers. A WAF filters traffic before it reaches Python, and kernel tools such as Falco watch process and file activity on the host. They see that something happened. es-python, inside the process, sees which input made it happen and stops it before it runs. See [Python ADR and runtime security tools](https://eyalsec.com/docs/python-adr-runtime-security-tools).

## Why es-python is the best ADR and RASP for Python

1. **One runtime, both jobs.** Detection with evidence, and blocking at the operation, with one rule set.
2. **No code change.** Only the start command changes.
3. **Libraries are covered like your code.** The flows behind two Django SQL injection flaws, CVE-2024-42005 and CVE-2025-57833, surfaced under es-python, and Django's security team fixed them.
4. **Every Python process**, on Python 3.9 to 3.14, on Linux and Windows, in containers and in CI.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [What is RASP?](https://eyalsec.com/docs/what-is-rasp), [What is application detection and response?](https://eyalsec.com/docs/what-is-adr) and [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools).
