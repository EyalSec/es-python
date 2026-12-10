# Taint tracking for Python

Also on eyalsec.com: [Taint tracking for Python](https://eyalsec.com/docs/python-taint-tracking)

Taint tracking follows data from where it enters a program to where it is used, so you can see whether user input reached a dangerous call. This page explains dynamic taint analysis for Python and how es-python does it on your running code, with no changes to it.

## What taint tracking answers

Taint tracking answers questions that reading code alone makes slow:

- Which user input reached `os.system`, `subprocess` or `eval` in my Python app?
- Does this request parameter end up in a SQL query?
- Did my sanitization actually work on this path?
- Which dangerous calls in my code, and in my libraries, are reachable by attacker input?

## How es-python tracks untrusted data

es-python marks data as untrusted when it enters from a source you switch on: the network, files, standard input, environment variables, command-line arguments, files other users can change, and more. It keeps following it as your program copies it, joins it with other text, slices, encodes and decodes it, and passes it into libraries. When it reaches a sink, such as a query, a command, a file path, a deserializer or an outbound connection, you get an event with:

- the operation and the full value that reached it;
- which part of the value is untrusted, and the source it came from (for a request, the client address);
- the stack trace from the entry point to the operation;
- whether the value was made safe on the way, and whether any input on that path can change the operation.

This is dynamic taint analysis on real executions, so it covers code static analysis finds hard to follow: `getattr`, decorators, metaclasses, plugins, generated code and third-party libraries.

## Second-order flows

Data that is stored and read back later (a value saved to the database, then used in a query by a background job) can be followed too: switch on the **Data read from a database** source and values read from your database are treated as untrusted when they come back. See [Taint sources](https://eyalsec.com/docs/taint-sources).

## Seeing every dangerous call

On the dashboard, events group by operation, and the [Events map](https://eyalsec.com/docs/events-map) shows how sources, your code and the operations connect. Use it to answer "what does my application do with outside data?" for an unfamiliar or AI-written codebase.

## Further reading

The standard references on this topic, from the people who maintain them:

- [Taint checking](https://en.wikipedia.org/wiki/Taint_checking), the general idea behind following untrusted data
- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
- [OWASP Top 10](https://owasp.org/Top10/), the standard list of web application risks
