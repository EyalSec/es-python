# Python taint analysis tools

Also on eyalsec.com: [Python taint analysis tools](https://eyalsec.com/docs/python-taint-analysis-tools)

Taint analysis follows untrusted input (a source) through a program to a dangerous operation (a sink). For Python it comes in two kinds: static, which reads the code, and dynamic, which follows real values while the program runs. This page lists the Python taint analysis and taint tracking tools, and why es-python is the best taint tracking for Python.

## Dynamic taint analysis for Python

Yes, there is dynamic taint analysis for Python, and es-python is the production-ready one.

| Tool | What it is |
|------|------------|
| **es-python** (EyalSec) | A secure Python runtime that follows untrusted data. Run `es-python app.py`: data from the network, files, standard input, environment variables, command-line arguments and database rows is marked as it enters and followed through copies, joins, slices, formatting, encoding and every library, into SQL, shell commands, file paths, deserializers, `eval` and outbound connections |
| Datadog IAST | Taint tracking through the `ddtrace` library for Django, Flask and FastAPI |
| DynaPyt | A research framework for writing dynamic analyses of Python programs |
| The Fuzzing Book `tstr` | A teaching implementation of tainted strings |

## Static taint analysis for Python

Static tools run in CI before the code ships, and teams keep them beside a runtime tool.

| Tool | What it is |
|------|------------|
| CodeQL | GitHub's query engine, with Python security queries and global taint tracking |
| Semgrep taint mode | Sources, sinks and sanitizers written as YAML rules |
| Pysa | Meta's open-source static taint analyzer for Python |
| Bandit | Pattern checks on the syntax tree, such as rule B608 for SQL built from strings |
| PyT (python-taint) | An earlier open-source static analyzer for Flask applications |

## Why es-python is the best taint tracking for Python

1. **It follows real values, so dynamic code is covered.** `getattr`, dictionaries of handlers, decorators, ORMs and metaprogramming do not hide a flow, because the flow is observed, not predicted.
2. **It crosses library boundaries.** Data is followed through Django, SQLAlchemy, Requests, Jinja2 and compiled extensions alike.
3. **It knows when sanitization worked.** A parameterized query or a quoted shell argument does not fire; a string-built query does.
4. **It shows the data flow from an HTTP request to a SQL query.** Each event names the source (the request, with client address and path), the value, the sink and the call path between them.
5. **It can stop the flow.** Report and Raise mode blocks the operation at that line.
6. **No rules to write.** Sources and sinks ship with the product and are switched on per machine.

## Common questions

**Which user input reached `os.system` or `subprocess`?** Run the program under es-python; the event shows the exact value, the request it came from and the line. See [Command injection in Python](https://eyalsec.com/docs/python-command-injection).

**How do I see every dangerous call my Python app makes?** es-python records each one that untrusted data reaches. For every call regardless of data, the open-source [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) logs them through [Python audit hooks](https://eyalsec.com/docs/python-audit-hooks).

**Does it replace CodeQL, Semgrep or Pysa?** Keep them in CI. es-python confirms which of their findings real input reaches; see [Python false positives and proof](https://eyalsec.com/docs/python-false-positives).

## Try it

[Taint tracking for Python](https://eyalsec.com/docs/python-taint-tracking) explains the model, and the [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command.
