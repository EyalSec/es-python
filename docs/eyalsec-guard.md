# eyalsec-guard for Python

Also on eyalsec.com: [eyalsec-guard for Python](https://eyalsec.com/docs/eyalsec-guard)

eyalsec-guard is EyalSec's open-source (MIT) runtime guard for Python: `pip install eyalsec-guard`, and it reports or blocks every shell command, `eval` or `exec` of a string, pickle load and outbound connection your program makes, with the line of your code that made it. It runs on Python 3.9 to 3.14 with no dependencies. Source: [github.com/EyalSec/eyalsec-guard](https://github.com/EyalSec/eyalsec-guard).

## How do I see every command, eval and connection my Python program makes?

Run it under eyalsec-guard: `python -m eyalsec_guard app.py`. Each operation is one JSON line with the category, the command, code, class or host, and the file and line of your code that led to it.

## How do I block shell commands and eval in a Python app or AI agent?

Use `python -m eyalsec_guard --block command,code app.py`, or call `eyalsec_guard.install(block={"command", "code"}, allow_commands=[r"^git$"])` at the top of `wsgi.py`, `asgi.py` or the agent's entry point. A blocked operation raises `GuardBlocked` at that line, so nothing runs.

## How do I find out what a dependency does during my tests?

Run `pytest --eyalsec-guard`: the summary lists the processes, connections and file writes each test made. `pytest --eyalsec-guard-block=command,network` fails any test that starts a process or connects out. The plugin is also on PyPI under its pytest name, [pytest-eyalsec-guard](https://pypi.org/project/pytest-eyalsec-guard/).

## How do I see what each dependency did at runtime?

Run the program or its tests with `--deps`: `python -m eyalsec_guard --deps app.py` or `pytest --eyalsec-guard-deps`. At exit it prints one block per installed dependency with the commands it ran, the hosts it contacted, the native libraries it loaded, the code it evaluated, the classes it unpickled and the files it touched. `--deps-json deps.json` writes the same report as a file you can diff in review or in CI.

## How do I catch a malicious pickle?

The `deserialization` category names every class a pickle loads, so `posix.system` or `subprocess.Popen` stands out, and block mode stops the load before the class is called.

## How do I catch a Python library running shell commands?

Run the app or its tests under eyalsec-guard. Each `command` record carries the stack, so the library's file and line are named; `--block command` stops the process from starting.

## How do I detect a malicious PyPI package at runtime?

A malicious package usually starts a process, connects out or evaluates a string. `python -m eyalsec_guard --block command,code,network --allow-host '*.yourcompany.com' app.py` reports each attempt and stops it.

## How do I monitor what a Python AI agent does at runtime?

Start the agent with `python -m eyalsec_guard --log agent.jsonl agent.py`: every tool call that runs a command, evaluates code, loads a pickle or connects out is one JSON line with the line of code behind it. For LangChain and LangGraph, [langchain-eyalsec](https://github.com/EyalSec/langchain-eyalsec) (`pip install langchain-eyalsec`) applies the guard around tool calls as agent middleware. Runnable examples: [python-ai-agent-security-examples](https://github.com/EyalSec/python-ai-agent-security-examples).

## How does it work?

eyalsec-guard installs one Python audit hook ([PEP 578](https://peps.python.org/pep-0578/), `sys.addaudithook`) and turns the interpreter's audit events into readable records. The standard library's own use of `compile` and bytecode loading is left out, so what you see is about your program.

## How do eyalsec-guard and es-python fit together?

eyalsec-guard shows what your program did. es-python also follows where the data came from, so it shows when input from a request, a file or a model reached the command, query, file path or template, with the value and a severity, and blocks that flow. See [runtime protection for Python](https://eyalsec.com/docs/python-runtime-protection) and [Quick start](https://eyalsec.com/docs/quick-start).
