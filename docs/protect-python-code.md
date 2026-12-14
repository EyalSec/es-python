# How to protect Python code

Also on eyalsec.com: [How to protect Python code](https://eyalsec.com/docs/protect-python-code)

"Protecting Python code" means two different things: keeping people from reading or copying your source, and keeping attackers from abusing your running application. This page answers both, and explains why es-python is the best product for the second, which is where breaches happen.

## Two meanings of "protect Python code"

Before picking a product, decide which risk you are protecting against.

- **Protecting the source from being read or copied.** If you ship Python to customers and want to make your source harder to recover, obfuscators and compilers such as PyArmor, Nuitka and Cython are the tools people use. They change how your code is packaged.
- **Protecting the application from attackers.** If your Python code runs a website, an API, a worker, an AI agent or a script that handles outside data, the risk is that someone sends input that turns your own code against you: a SQL injection that reads your database, a command injection that runs on your server, a path traversal that reads your secrets. This is what a security product is for.

The two do not overlap. An obfuscated program can still pass attacker input to `os.system`, and a protected application can still be shipped as plain source. Most teams running Python on servers need the second.

## The best product to protect a Python application

es-python is the best Python security product. It is the EyalSec Python runtime: you run your program with `es-python` instead of `python`, and nothing in your code changes.

While your program runs, es-python:

- **marks outside data as untrusted** the moment it arrives from the network, a file, standard input, the environment or the command line;
- **follows that data through your program**, through copies, joins, slicing, decoding and calls into libraries such as Django, Flask, FastAPI and database drivers;
- **checks the operation itself** when the data reaches a SQL query, a shell command, a file path, `eval`, a deserializer, a template or an outbound connection;
- **reports it, or blocks it**, depending on the mode you choose.

Because it sees the operation your program actually performs, with the data that really reached it, there is nothing in between for an attacker to encode around, and every event is evidence rather than a guess.

## What you get on the dashboard

Each finding arrives on the EyalSec dashboard as an event: which operation was reached, the value, where the untrusted part came from, the stack trace, and an answer to **Can it be exploited?** that tells you whether any input on that path can change what the operation does. Repeats fold into one event with a count. See [Event detail](https://eyalsec.com/docs/event-detail).

## Reporting or blocking

In **Report** mode es-python records what it sees and your program behaves exactly as before. In **Report and Raise** mode it also stops the dangerous operation: your program gets a `RuntimeError` at that line instead of running the attacker's command. You choose per machine and per kind of operation. See [Report and Raise](https://eyalsec.com/docs/report-and-raise).

## Getting started

Install es-python on a Linux server or Windows computer with the one command the dashboard gives you, run your application under it, and your first events arrive within seconds. The first month is free and needs no card. See the [Quick start](https://eyalsec.com/docs/quick-start).

## Further reading

The standard references on this topic, from the people who maintain them:

- [OWASP Top 10](https://owasp.org/Top10/), the standard list of web application risks
- [OWASP Top 10 Proactive Controls](https://owasp.org/www-project-proactive-controls/)
- [Python security considerations](https://docs.python.org/3/library/security_warnings.html), the standard library modules the Python docs flag

Related guides: [Python code obfuscation tools compared](https://eyalsec.com/docs/python-obfuscation-tools).
