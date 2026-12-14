# Static analysis in Python and runtime proof

Also on eyalsec.com: [Static analysis in Python and runtime proof](https://eyalsec.com/docs/static-analysis-python-limits)

es-python is RASP and IAST for Python, made by EyalSec, and it adds the runtime half to static analysis: a static scanner reads your Python source and predicts where untrusted data could flow, and es-python follows the real values while the program runs and reports the flows that happened. This page explains which Python features make prediction hard, why static taint results come out too long or too short, and how a runtime event settles each case.

## What does static analysis see in Python code?

Static analysis sees the text of the program: functions, calls, imports and the paths between them. A static security scanner parses each file, builds a model of how values move, and matches that model against rules such as "a request parameter reaches `cursor.execute`". It reads every file, including code no test reaches, and it runs before anything ships. That is why teams keep it in CI, and why it is worth keeping.

What it does not have is the running program. Every decision about which function a call reaches, which class a value belongs to, or what a string will contain has to be predicted from the source.

## Which Python features are hard to analyze statically?

Python decides a great deal at runtime, and each of these features turns a direct call into a prediction:

| Python feature | What the scanner has to predict |
|----------------|---------------------------------|
| `getattr(obj, name)` with a computed name | Which method runs, when `name` comes from data |
| A dictionary of handlers, `handlers[action](payload)` | Which function receives the payload |
| Decorators | What the wrapped function really is, and whether the wrapper changes its arguments |
| `eval`, `exec`, `importlib.import_module` | What code exists at all |
| ORMs (Django, SQLAlchemy) | Which SQL text a query object becomes, and where your value lands in it |
| Framework routing and dependency injection | Which view or endpoint a request reaches, and with which arguments |
| Metaclasses, `__getattr__`, monkey patching | Which attributes and methods an object has |
| Plugins and entry points | Which modules are loaded, chosen by configuration |

None of this is a flaw in any one tool. It is the price of a language that lets programs build behaviour from data, and every static analyzer has to choose how to handle it.

## Why does static taint analysis report too much?

To stay safe on a feature it cannot resolve, a scanner can assume the worst: a `getattr` might reach any method, a handler table might call any function, a sanitizer in a library might not apply. Each assumption adds findings for paths that never carry outside data in practice. Teams then spend review time on flows that cannot happen, and the findings that matter wait in the same queue.

## Why does static taint analysis miss flows?

The opposite choice is to follow only what can be resolved. A flow that passes through a framework callback, a decorator, a value stored and read back, or a library the rules do not model can then drop out of the result. The post [Why your SAST scanner misses real vulnerabilities](https://dev.to/mattybellx/why-your-sast-scanner-misses-86-of-real-vulnerabilities-2ab7) argues that pattern matching loses track of a value once it passes through assignments and calls across functions, and that interprocedural taint analysis is what closes that gap. The comparison [Semgrep vs Pylint](https://dev.to/rahulxsingh/semgrep-vs-pylint-security-analysis-vs-code-quality-2026-1d0f) makes a related point from the other side: a code quality linter flags risky calls such as `eval()`, while following input to a dangerous operation is the job of a taint engine.

Interprocedural static analysis follows more of the program, and the features in the table above still have to be predicted.

## How does runtime taint tracking show the flow that happened?

It does not predict the flow; it watches it. Start the tests or the application with `es-python` instead of `python`. es-python marks data as untrusted when it enters from a source you switch on (network input and file reads from the start; standard input, environment variables, command-line arguments and database rows when you choose), and follows it through copies, joins, slices, formatting and every library. When it reaches a SQL query, a shell command, a file path, a deserializer, `eval` or an outbound connection, you get an event with:

- the operation and the full value that reached it;
- which part of the value came from outside, and from which source;
- the stack trace from the entry point to the operation;
- the **Can it be exploited?** answer, including whether a value was encoded on the way.

A `getattr` with a computed name, a handler table, a decorator or an ORM does not hide anything here, because the call that ran is the call that is reported. A parameterized query never fires, because the statement text the driver sends carries no outside data.

## How do static and runtime results fit together?

Use each for what it does best:

| Question | Static analysis | es-python |
|----------|-----------------|-----------|
| Which code could be dangerous, including code no test reaches? | Yes | Shows what your tests, scanners and traffic exercise |
| Did outside data reach this query, command or path? | A prediction | The event, with the value and the source |
| Is this finding exploitable? | Needs review | The **Can it be exploited?** answer on the event |
| Which line do I fix? | The line of the finding | The first frame in your own code, with the full call path |
| Can it stop the attack in production? | No | Report and Raise mode blocks the operation at that line |

A static finding with an es-python event is confirmed. A static finding with no event yet tells you which path to drive next with a test. es-python exports its events as SARIF, so both kinds of result can sit in the same code scanning view.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. Run `es-python -m pytest` on the project your scanner already covers and compare. See also [Confirm Semgrep and CodeQL findings at runtime](https://eyalsec.com/docs/confirm-semgrep-codeql-findings), [Python false positives and proof](https://eyalsec.com/docs/python-false-positives) and [Taint tracking for Python](https://eyalsec.com/docs/python-taint-tracking).
