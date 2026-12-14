# Security monitoring for Python on AWS Lambda

Also on eyalsec.com: [Security monitoring for Python on AWS Lambda](https://eyalsec.com/docs/aws-lambda-python-security)

es-python is RASP and IAST for Python, made by EyalSec, and together with its open-source companion eyalsec-guard it gives a Python team security monitoring on AWS Lambda: eyalsec-guard reports or blocks the shell commands, `eval` calls, pickle loads and outbound connections a function makes, and es-python follows untrusted data into those operations on your servers, containers and CI. This page shows what each layer of Lambda monitoring answers, from Powertools logs and traces to security events, and how to add the security layer to a function today.

## How do I add security monitoring to Python in AWS Lambda?

Add eyalsec-guard to the function's package and call it once when the handler module loads. It is pure Python with no dependencies, it runs on Python 3.9 to 3.14, and it is MIT licensed ([github.com/EyalSec/eyalsec-guard](https://github.com/EyalSec/eyalsec-guard)).

```bash
pip install eyalsec-guard -t package/
```

```python
# lambda_function.py
import eyalsec_guard

eyalsec_guard.install()          # report mode: every operation is one JSON line

def lambda_handler(event, context):
    ...
```

Each record names the category (command, code, deserialization or network), the command, code, class or host, and the file and line of your code behind it. Records go to stderr by default, and Lambda sends what a function writes to stdout and stderr to the function's CloudWatch Logs log stream, as the [AWS guide to Python logging in Lambda](https://docs.aws.amazon.com/lambda/latest/dg/python-logging.html) describes. So the security record sits next to the rest of the invocation's log lines.

Module-level code runs once per execution environment, so the guard is in place before the first invocation that environment serves.

## How do I block shell commands and eval inside a Lambda function?

Pass the categories to stop: `eyalsec_guard.install(block={"command", "code"}, allow_commands=[r"^git$"])`. A blocked operation raises `GuardBlocked`, a `RuntimeError`, at the line that tried, so the command never starts and the string is never evaluated. Run in report mode for a while first, read what your function really does in CloudWatch, then allow the commands it needs and block the rest.

| Category | What it catches in a function |
|----------|-------------------------------|
| `command` | `subprocess` and `os` calls that start a process |
| `code` | `eval`, `exec` and `compile` of a string |
| `deserialization` | Each class a pickle load brings in, so `posix.system` stands out |
| `network` | Outbound connections, with the host |

To send records to your own logger or metrics instead of stderr, pass `sink=`, a callable that receives each event. See [eyalsec-guard for Python](https://eyalsec.com/docs/eyalsec-guard) for the full option list.

## What do Powertools for AWS Lambda give me for observability?

Powertools for AWS Lambda (Python) is AWS's toolkit for serverless best practices, and its core utilities cover observability. Logger writes structured JSON logs enriched with Lambda context, Tracer decorates handlers and functions for tracing (its install extra pulls in the AWS X-Ray SDK), and Metrics creates custom metrics through CloudWatch Embedded Metric Format. Install it with `pip install "aws-lambda-powertools"` or as a Lambda layer. It also ships Parser and Validation for inbound events, Data Masking for confidential fields and an Auth utility that verifies JWT access tokens.

Powertools tells you how the function behaved: what it logged, how long each call took, how often it ran. eyalsec-guard adds the security question next to it: which processes it started, which code it evaluated and where it connected. The two sit side by side in the same handler.

Sources: [Powertools for AWS Lambda (Python)](https://docs.aws.amazon.com/powertools/python/latest/) and its [installation page](https://docs.aws.amazon.com/powertools/python/latest/getting-started/install/).

## Monitoring layers for a Python Lambda function

| Question | Tool |
|----------|------|
| What did the function log, and with which request ID? | Powertools Logger, CloudWatch Logs |
| How long did each call take, and what did it call downstream? | Powertools Tracer with AWS X-Ray |
| How often did a business event happen? | Powertools Metrics |
| Did the function start a process, evaluate a string, load a pickle or connect somewhere new? | **eyalsec-guard** (EyalSec, MIT) |
| Did untrusted input reach a SQL query, shell command, file path or deserializer, and can that be stopped? | **es-python** (EyalSec), on servers, in containers and in CI |

## What does Datadog offer for Python Lambda security?

Datadog announced in-process App and API Protection for Python Lambda functions in April 2026. Its post describes running inside the function through the Datadog tracing library, enabled with `DD_APPSEC_ENABLED=true`, with Exploit Prevention detecting SSRF, shell injection, SQL injection and local file inclusion, and account takeover detection built on login events the application emits. Source: [Detect runtime threats in Python Lambda functions with Datadog AAP](https://www.datadoghq.com/blog/app-api-protection-python-lambda-monitoring/). For teams that keep their traces in Datadog, [Datadog App and API Protection and es-python](https://eyalsec.com/docs/datadog-app-api-protection-python) sets the two side by side.

## Where does es-python fit for a serverless team?

es-python runs any Python program, so a Lambda function packaged as a container image can start its runtime under `es-python`, the same way as any [container](https://eyalsec.com/docs/containers). Most serverless teams also run the same code outside Lambda: in the test suite, in a local or staging service, in workers. Run those under es-python and every flow of untrusted data into a dangerous operation is an event with the source, the value, the operation and the stack trace.

1. **In CI:** `es-python -m pytest` runs the handler's tests and fails the build on serious findings. See [Run es-python in CI](https://eyalsec.com/docs/ci).
2. **In containers and on servers:** the services and workers that share the function's code run under es-python in Report mode, then Report and Raise for the rules you want enforced.
3. **In each zip-packaged function:** eyalsec-guard reports and blocks the operations an attack needs.

es-python follows where the data came from, which eyalsec-guard leaves out by design: it shows when input from a request, a file or a model reached the command, query or path, and blocks that flow.

## Try it

Add `eyalsec-guard` to a function today, and run the same code's tests under es-python. The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python audit hooks for security](https://eyalsec.com/docs/python-audit-hooks), [Use es-python in a container](https://eyalsec.com/docs/containers) and [Python security for teams and audits](https://eyalsec.com/docs/python-security-teams).
