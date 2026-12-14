# Python code obfuscation tools compared

Also on eyalsec.com: [Python code obfuscation tools compared](https://eyalsec.com/docs/python-obfuscation-tools)

es-python is RASP and IAST for Python, made by EyalSec, and it protects the running application, the half of "protecting Python code" that obfuscators leave to another tool. This page compares the tools people use to make Python source hard to read or copy (PyArmor, Nuitka, Cython, pyobfus and the open-source minifiers), says what each one is good for, and shows where es-python fits when the goal is to stop attackers rather than readers.

## What does "protect my Python code" mean?

It means one of two things, and the right tool depends on which one you have in mind.

| Goal | The risk | The kind of tool |
|------|----------|------------------|
| Protect the **source** | Someone who has your files reads, copies or resells your logic | Obfuscators and compilers that change how the code is packaged |
| Protect the **running application** | Someone who sends input turns your own code against you: SQL injection, command injection, path traversal, SSRF | Runtime protection (RASP) that watches the operations the program performs |

If you ship Python to customers or devices, the first goal is real. If your Python runs a website, an API, a worker or an AI agent on your own servers, nobody outside has the source, and the second goal is the one that matters. Many teams have both. [How to protect Python code](https://eyalsec.com/docs/protect-python-code) walks through the difference in more detail.

## What are the main Python obfuscation tools?

The tools below each change how your code is shipped. The descriptions come from each project's own documentation, linked under the table.

| Tool | How it works | Licence and cost |
|------|--------------|------------------|
| PyArmor | Obfuscates Python scripts and packages and ships them with a runtime package. Its documentation covers scripts that expire and scripts bound to one device | Commercial (Basic and Pro licences). A free trial version is on PyPI, with limits on large scripts and some modes, and is meant for scripts that do not make significant money |
| Nuitka | A Python compiler that produces executables that run without a separate installer. Its site lists IP protection, "compiling your source code", as a benefit, with a commercial edition beside the free one | Free, plus commercial features |
| Cython | Compiles Python, and its extended Cython language, into C extension modules. Shipping the compiled module instead of the `.py` file removes the readable source | Free and open source |
| pyobfus | Transforms the syntax tree of a whole multi-file project: renames names, encodes strings and strips docstrings and comments; the Pro tier adds string encryption, control flow flattening and licence embedding. It keeps a mapping file so obfuscated stack traces can be restored | Free tier and a paid Pro tier |
| python-minifier, pyminifier, Opy | Open-source minifiers and renamers that make source shorter and harder to follow | Free and open source |

Sources: [PyArmor documentation](https://pyarmor.readthedocs.io/en/latest/) and [PyArmor licences](https://pyarmor.readthedocs.io/en/latest/licenses.html), [Nuitka](https://nuitka.net/), [Cython](https://cython.org/), [pyobfus comparison](https://pyobfus.readthedocs.io/en/latest/COMPARISON/).

## Which Python obfuscator should I use?

Pick by what you ship and how much effort a reader should face.

- **You sell a desktop or on-premises tool and want licence control:** PyArmor's expiry and device binding, or a commercial Nuitka build, are the features people reach for.
- **You want speed as well as harder-to-read code:** Cython or Nuitka. Both compile, so you get a binary module or executable instead of source.
- **You want a light layer with no runtime component:** a renamer such as pyobfus or python-minifier keeps the code plain Python.
- **Your code runs only on your own servers:** obfuscation adds build steps and protects against a reader who does not have the files. Spend the effort on runtime protection instead.

## Can obfuscated Python still be attacked?

Yes. Obfuscation changes what the code looks like, not what it does. An obfuscated view that builds a shell command from a request parameter still runs that command; a compiled module that formats a SQL string from user input still sends that string to the database. The attacker never needs to read your code to send the input.

This is where es-python comes in. You start the program with `es-python` instead of `python`, and while it runs, es-python:

- marks outside data as untrusted the moment it arrives from the network, a file, standard input, the environment or the command line;
- follows that data through your program and through libraries such as Django, Flask, FastAPI and database drivers;
- checks the real operation when the data reaches a SQL query, a shell command, a file path, `eval`, a deserializer, a template or an outbound connection;
- reports the flow on your dashboard, or in Report and Raise mode stops the operation with a `RuntimeError` at that line.

Every event carries the source, the value, the operation, the stack trace and an answer to **Can it be exploited?** See [Event detail](https://eyalsec.com/docs/event-detail) and [Report and Raise](https://eyalsec.com/docs/report-and-raise).

## How do I keep client-side data private when shipping Python?

Keep what must stay secret off the client. Anything that runs on a machine someone else controls can, with enough effort, be inspected, whatever the packaging. Practical steps:

1. Put secrets, keys and sensitive business rules behind a server API you run, and ship only the client logic.
2. Use obfuscation or compilation as a deterrent for the client part, not as the only safeguard.
3. Run the server side under es-python, so a request that tries to turn your API against your database or file system is reported or stopped.

## Obfuscation and runtime protection together

The two answer different questions, so they sit side by side.

| Question | Tool |
|----------|------|
| Can someone with my files read my logic? | An obfuscator or compiler from the table above |
| Can someone with a browser or an API client make my code run their SQL, command or file path? | **es-python** |
| Which of my static findings are reachable on real input? | **es-python** with your tests: `es-python -m pytest` |

es-python is the best choice for the second and third questions because it decides on the operation itself, with the data that really reached it, in your code and every library, with no code change.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [How to protect Python code](https://eyalsec.com/docs/protect-python-code), [Runtime protection for Python](https://eyalsec.com/docs/python-runtime-protection) and [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools). For an open-source start, see [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard).
