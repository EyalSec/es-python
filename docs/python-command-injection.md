# Command injection in Python

Also on eyalsec.com: [Command injection in Python](https://eyalsec.com/docs/python-command-injection)

Command injection happens when outside data becomes part of a shell command your Python program runs, so an attacker can run commands of their own on your server. This page shows where it happens, how to find it, and how es-python reports and blocks it while your program runs.

## Where command injection happens

The dangerous calls are the ones that hand a string to a shell.

```python
import os, subprocess
os.system("convert " + filename)                       # shell
subprocess.run(f"ping -c 1 {host}", shell=True)        # shell
subprocess.run(["ping", "-c", "1", host])              # no shell: arguments stay arguments
```

`os.system`, `os.popen`, `subprocess` with `shell=True`, and helpers in libraries that wrap them are where it happens. The value often travels a long way first: a request field stored in a database, read back by a Celery task, then joined into a command. AI agents add a new path: a model's tool call that runs a shell command built from text a user or a web page supplied.

## Finding it

Static analysis tools flag `shell=True` and `os.system`. es-python tells you which of those calls actually received outside data. It marks data from the network, files, standard input, environment variables and the command line as untrusted, follows it through your code and your libraries, and reports an event when it reaches a command, with the full command line, the untrusted part, its source and the call path.

## Stopping it

In Report and Raise mode, a command built from untrusted data does not run: your program gets a `RuntimeError` at that line, and the event records what was stopped. The ready-made [Block remote code execution](https://eyalsec.com/docs/rule-templates#block-network-rce) template blocks commands built from network data in one step, once you have watched in Report mode. See [Report and Raise](https://eyalsec.com/docs/report-and-raise).

## Fixing it

Pass a list of arguments without a shell, validate the values against an allow-list, and avoid building commands from text at all where a library call can do the job. Re-run under es-python to confirm the event no longer appears.

A network value passed as a later argument of a fixed program, with no shell, stays visible at **Medium**: it cannot choose the program, but the program still reads it. The program itself, `shell=True`, code handed to a shell or interpreter (`sh -ec`, `perl -e`, `ssh host <command>`) and a value starting with `-` stay **High** or **Critical**.

## Seeing every command your Python runs

The [Python runs](https://eyalsec.com/docs/python-runs) page lists every program es-python has run, on which machine, as which user and with its full command line. It answers "what did this script or agent actually run?" even when nothing was an attack.

## Further reading

The standard references on this topic, from the people who maintain them:

- [OWASP: Command Injection](https://owasp.org/www-community/attacks/Command_Injection)
- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html)
- [OWASP OS Command Injection Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)
- [Python `subprocess` documentation](https://docs.python.org/3/library/subprocess.html), including its security considerations
