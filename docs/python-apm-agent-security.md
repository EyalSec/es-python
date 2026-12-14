# Runtime security next to your Python APM agent

Also on eyalsec.com: [Runtime security next to your Python APM agent](https://eyalsec.com/docs/python-apm-agent-security)

es-python is RASP and IAST for Python, made by EyalSec, and it runs beside the APM agent your team already uses for New Relic, Elastic, Splunk AppDynamics or Datadog. The APM agent tells you how fast each request was and where the time went. es-python tells you when data from outside reached a SQL query, a shell command, a file path or an outbound request, and can stop it. This page shows what each APM agent documents for Python, what es-python adds, and how to get the security events into the same stack.

## What do the Python APM agents document?

Each of the four major APM vendors publishes a Python agent with its own support matrix. The rows below are from each vendor's own page, linked under the table.

| APM agent | Python versions | Frameworks and libraries it lists |
|-----------|-----------------|-----------------------------------|
| New Relic Python agent | 3.10 to 3.14 | AIOHTTP, Bottle, CherryPy, Django, Falcon, FastAPI, Flask, GraphQL, gRPC, Pylons, Pyramid, Sanic, Starlette and Tornado 6, on Linux, macOS, Windows and other UNIX-like systems |
| Elastic APM Python agent | 3.6 to 3.13 | Django, Flask, aiohttp, Tornado, Starlette and FastAPI, Sanic and gRPC, plus database drivers, caches, Celery, HTTP clients, boto3 and template engines |
| Splunk AppDynamics Python agent | 3.9 to 3.14 | WSGI frameworks such as Django, Flask, CherryPy, Bottle and Pyramid, ASGI frameworks such as FastAPI, apps under Uvicorn, and Tornado |
| Datadog Python library (`ddtrace`) | 3.9 and later on the current `ddtrace` line | Linux on x86-64 and AArch64, macOS and Windows, with Datadog Agent 7.63.0 or later |

Sources: [New Relic Python agent compatibility and requirements](https://docs.newrelic.com/docs/apm/agents/python-agent/getting-started/compatibility-requirements-python-agent/), [Elastic APM Python agent supported technologies](https://www.elastic.co/guide/en/apm/agent/python/current/supported-technologies.html), [Splunk AppDynamics Python supported environments](https://help.splunk.com/en/appdynamics-on-premises/application-performance-monitoring/26.10.0/install-app-server-agents/python-agent/python-supported-environments) and [Datadog Python tracing compatibility](https://docs.datadoghq.com/tracing/trace_collection/compatibility/python/).

## What does es-python add to an APM agent?

An APM agent answers performance questions: which endpoint is slow, which query takes the time, which service called which. es-python answers a security question from inside the same process: which outside value reached which dangerous operation, and through which calls.

| Your APM agent shows | es-python adds |
|----------------------|----------------|
| A slow SQL query and the endpoint that ran it | Whether request data reached that query's text, with the value and the call path |
| An outbound HTTP call and its latency | Whether the address came from user input, checked on the address the program really connects to |
| An error rate and a stack trace | A security event with the source, the value, the operation and the stack trace |
| A trace through your services | Report, or Report and Raise to stop the operation at that line |

The two answer different questions about the same service, so they belong side by side.

## Can I run es-python with an APM agent installed?

Yes. es-python behaves like the Python of the same version, with the same language, the same standard library and the same packages, and every option your regular Python accepts works the same way. Your project's packages, the APM package among them, are installed into it as they are today. You change the command that starts the program, for example `es-python -m gunicorn app:app` in place of `python -m gunicorn app:app`, and leave the rest of your setup as it is. Try it on one service in Report mode first: Report mode records flows and changes nothing about how the program runs.

## How do I send es-python security events to my observability stack?

Use [event forwarding](https://eyalsec.com/docs/event-forwarding) or the open-source eyalsec-forward tool.

| Destination | How |
|-------------|-----|
| Splunk | Built-in forwarding in Splunk HEC format to the HTTP Event Collector |
| Elastic | Built-in forwarding to Elastic Agent's Custom HTTP Endpoint Logs integration, which can check the signature, or to a Logstash `http` input |
| Datadog | Built-in forwarding to the Datadog HTTP logs intake |
| Microsoft Sentinel and Google Security Operations | Built-in forwarding, with a recipe for each on the event forwarding page |
| OpenTelemetry (OTLP), Sentry, syslog, Elasticsearch ECS documents | [eyalsec-forward](https://github.com/EyalSec/eyalsec-forward) (`pip install eyalsec-forward`), which polls the events API or receives the pushes with `eyalsec-forward receive` |

Each built-in request is signed with HMAC-SHA256, and each destination has its own minimum severity and product list. Each event carries a readable `message` line plus the `machine`, `sink`, `source`, `value` and `trace` fields, so you can search and alert on them next to your traces and logs.

## Which security events will my team see?

The ones that matter to an attacker: SQL, NoSQL and LDAP injection, command injection, code injection through `eval` and `exec`, insecure deserialization, template injection, path traversal, SSRF, XXE and header injection, each with a severity. A busy service gives a short list, because a repeat of the same event raises its count instead of adding a row. [Python security operations](https://eyalsec.com/docs/python-security-operations) covers how a team works the list.

## Does it cover workers and scripts the APM agent also traces?

Yes. Celery, RQ and Dramatiq workers, cron scripts, CLIs, test suites and AI agents all run under `es-python` the same way as the web app, with the same rules and the same events list.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Datadog App and API Protection and es-python](https://eyalsec.com/docs/datadog-app-api-protection-python), [Datadog IAST for Python and es-python](https://eyalsec.com/docs/datadog-iast-python) and [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools).
