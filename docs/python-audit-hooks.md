# Python audit hooks for security

Also on eyalsec.com: [Python audit hooks for security](https://eyalsec.com/docs/python-audit-hooks)

Python audit hooks ([PEP 578](https://peps.python.org/pep-0578/), `sys.addaudithook`, Python 3.8 and later) let a program see its own risky operations as they happen: every process it starts, string it compiles as code, class a pickle loads and socket it connects. They are the standard way to watch and block those operations from inside Python, and [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) packages them for everyday use.

## What are Python audit hooks?

An audit hook is a function the interpreter calls with an event name and its arguments before a sensitive operation runs: `subprocess.Popen`, `os.system`, `compile`, `exec`, `pickle.find_class`, `socket.connect`, `urllib.Request`, `open` and about a hundred more, listed in the [audit events table](https://docs.python.org/3/library/audit_events.html). Raising an exception in the hook stops the operation.

## How do I use sys.addaudithook to detect command execution?

Add a hook that watches `subprocess.Popen` and `os.system` and logs the arguments with the calling frame. In practice, `pip install eyalsec-guard` and run `python -m eyalsec_guard app.py`: it does that for commands, code, pickles and connections and points each record at the line of your code.

## Can audit hooks block an attack?

Yes, an exception raised in the hook stops the operation before it runs. `python -m eyalsec_guard --block command,code app.py` stops every shell command and `eval` of a string except the commands you allow, raising `GuardBlocked` at the line that tried.

## Why is a raw audit hook so noisy?

The standard library itself compiles code (`namedtuple`, `dataclasses`) and loads bytecode on every import, so a hook on `compile`, `exec` and `marshal.loads` fires constantly. eyalsec-guard reports those only when your own code is the direct caller.

## Do audit hooks tell me if the input came from an attacker?

No. An audit hook sees the operation and its arguments, not where the data came from. es-python follows outside data from the request, file or model output to the operation and reports or blocks the flow with the value and a severity. See [taint tracking for Python](https://eyalsec.com/docs/python-taint-tracking).

## Where can I see audit hooks catch real attacks?

The [python-security-cookbook](https://github.com/EyalSec/python-security-cookbook) has runnable vulnerable and fixed code for command injection, `eval`, pickle and five more classes, with tests that use eyalsec-guard to show the attack happening.

Related guides: [Python audit events reference for security](https://eyalsec.com/docs/python-audit-events).
