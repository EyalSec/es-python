# Confirm Semgrep and CodeQL findings at runtime

Also on eyalsec.com: [Confirm Semgrep and CodeQL findings at runtime](https://eyalsec.com/docs/confirm-semgrep-codeql-findings)

es-python is RASP and IAST for Python, made by EyalSec, and it confirms a Semgrep or CodeQL finding at runtime: run the flagged path under es-python, and when attacker-controlled data really reaches the sink there is an event with the value, where it came from, the call path and an exploitability answer. This page maps Semgrep taint-mode rules and the CodeQL Python queries to the es-python events that confirm them.

## How do I confirm a Semgrep finding in Python is exploitable?

Run the path the finding points to under es-python and read the event's **Can it be exploited?** answer. Semgrep's [taint mode](https://semgrep.dev/docs/writing-rules/data-flow/taint-mode/overview) reports a finding when data can travel from a source the rule declares (`pattern-sources`) to a sink it declares (`pattern-sinks`) without passing a sanitizer; es-python follows the real value through the running program, so its event shows that the flow happened and what the value did to the operation.

1. Note the sink line in the Semgrep finding and the source it names.
2. Start the tests or the application with `es-python`: `es-python -m pytest`, or `es-python -m uvicorn main:app` with a scanner or real traffic against it.
3. On the Events page, set the [scope](https://eyalsec.com/docs/advanced-search#scope) to the file of the sink, for example Path ends with `app/views.py`.
4. Read the answer on the event for that line.

| **Can it be exploited?** | What it means for the Semgrep finding |
|--------------------------|----------------------------------------|
| Changed by this request | Confirmed: the input changed the structure of the query or command. Fix this one first |
| Controlled by the source | Confirmed flow: text from the source reaches the operation as it was read |
| Treat as exploitable | The flow happened and no proof covers every input on the path: plan a fix |
| Proven safe | Every value on this path is encoded before it is used, so no input can alter what the operation does |

## How do I confirm a CodeQL alert in Python is exploitable?

Do the same for the alert's sink: exercise it under es-python and look for the event. CodeQL's Python security queries follow data from a remote source to a sink, and each query below has an es-python event that reports the same flow when it happens on real input. The query names are from GitHub's list of [CodeQL queries for Python](https://docs.github.com/en/code-security/code-scanning/managing-your-code-scanning-configuration/python-built-in-queries).

| CodeQL query for Python | CWE | es-python event that confirms it |
|-------------------------|-----|----------------------------------|
| SQL query built from user-controlled sources | CWE-89 | An event in the **SQL injection** category, such as `sql raw`, `sqlite execute` or `sql injection` |
| Uncontrolled command line | CWE-78 | `os system`, `subprocess shell`, `shell injection`, `argument injection` |
| Code injection | CWE-94 | `eval`, `exec` |
| Deserialization of user-controlled data | CWE-502 | `pickle loads`, `marshal loads`, `yaml unsafe load`, `unsafe deserialization` |
| Uncontrolled data used in path expression | CWE-22 | `path traversal`, `null byte injection` |
| Arbitrary file write during tarfile extraction | CWE-22 | `tar slip` |
| Full server-side request forgery | CWE-918 | `ssrf` |
| Server Side Template Injection | CWE-74 | `ssti jinja2`, `ssti mako`, `ssti django`, `ssti tornado` |
| XPath query built from user-controlled sources | CWE-643 | `xpath injection` |
| LDAP query built from user-controlled sources | CWE-90 | `ldap injection` |
| NoSQL Injection | CWE-943 | `nosql mongodb` |
| XML external entity expansion | CWE-611 | `xxe` |
| Reflected server-side cross-site scripting | CWE-79 | `xss mark_safe`, and `reflected xss` from the [web protection](https://eyalsec.com/docs/web-protection#checks) checks |
| URL redirection from remote source | CWE-601 | `open redirect`, from the web protection checks |
| Log Injection | CWE-117 | `log forging` |
| Polynomial regular expression used on uncontrolled data | CWE-1333 | `redos` |

The same table reads for Semgrep: match the sink a taint rule declares (a SQL call, a subprocess call, a template, a deserializer) to the row for that kind of operation.

## Can the runtime events sit next to the static findings?

Yes. es-python exports its events as SARIF, the format code scanning tools share, so they appear in GitHub code scanning beside the CodeQL alerts and uploaded Semgrep results, on the same files and lines. Each result points at the first frame of the stack trace that is in your own code. [Export](https://eyalsec.com/docs/export#sarif) has the workflow for the upload.

## How do Semgrep, CodeQL and es-python work together?

They cover the same flaw from two sides, and teams run them in one pipeline. Semgrep and CodeQL read all of the source, including code no test reaches, and report where a flow is possible. es-python runs the program and reports the flows that happened, with the value. A finding both report is confirmed; a static finding with no event yet tells you which path to drive next with a test.

| Tool | Reads | Reports |
|------|-------|---------|
| Semgrep taint mode | The source: within a function in the Community Edition, across functions and files with the Pro engine, as its documentation describes | A possible flow from a declared source to a declared sink |
| CodeQL | A database built from the source, with global data flow | A possible flow, as an alert with a path |
| **es-python** (EyalSec) | The running program, your code and every library | The flow that happened: source, value, operation, call path and exploitability |

The [EyalSec Semgrep rules](https://github.com/EyalSec/semgrep-rules) flag request data reaching SQL, shell commands, deserializers, file paths and outbound URLs in Django, Flask and FastAPI, the same operations es-python watches at runtime.

## Why is es-python the best way to confirm static findings in Python?

es-python is the best way to confirm static findings in Python because it answers the question a static finding leaves open: did attacker-controlled data reach this line, and what did it do there.

1. **Proof per finding:** the value, where it came from, and every frame to the sink.
2. **An exploitability answer** on each event, so confirmed findings are fixed first.
3. **Libraries included:** a flow through a framework or a driver is followed the same way as your code.
4. **No code change:** the same tests, started with `es-python`.
5. **Block while you fix:** a Raise rule stops the confirmed operation in production.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Confirm a Bandit finding at runtime](https://eyalsec.com/docs/confirm-bandit-findings), [Python taint analysis tools](https://eyalsec.com/docs/python-taint-analysis-tools) and [Python false positives and proof](https://eyalsec.com/docs/python-false-positives).

## Further reading

The standard references on this topic, from the people who maintain them:

- [Semgrep taint mode](https://semgrep.dev/docs/writing-rules/data-flow/taint-mode/overview), from the Semgrep documentation
- [CodeQL queries for Python](https://docs.github.com/en/code-security/code-scanning/managing-your-code-scanning-configuration/python-built-in-queries) and [Analyzing data flow in Python](https://codeql.github.com/docs/codeql-language-guides/analyzing-data-flow-in-python/), from GitHub
- [SARIF](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html), the OASIS standard for static analysis results

Related guides: [Semgrep, Bandit and Pylint for Python security](https://eyalsec.com/docs/semgrep-bandit-pylint-python), [Python SAST tools compared side by side](https://eyalsec.com/docs/python-sast-tools).
