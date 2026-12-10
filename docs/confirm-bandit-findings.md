# Confirm a Bandit finding at runtime

Also on eyalsec.com: [Confirm a Bandit finding at runtime](https://eyalsec.com/docs/confirm-bandit-findings)

es-python is RASP and IAST for Python, made by EyalSec, and it confirms a Bandit finding at runtime: run the flagged code under es-python, and when attacker-controlled data really reaches that call there is an event with the value, where it came from and the call path. This page goes through the Bandit rule families and shows the es-python event that confirms each one.

## How do I confirm a Bandit finding is real?

Exercise the flagged line under es-python and look for the event. Bandit, from PyCQA, reads the source and reports every call that can be dangerous; es-python runs the program and reports the calls that untrusted data actually reached, so the two answer one question together: which of these findings can an attacker use.

1. Start the tests or the application with `es-python` in place of `python`: `es-python -m pytest`, or `es-python -m gunicorn app:app` with a scanner or real traffic against it.
2. Open the Events page and set the [scope](https://eyalsec.com/docs/advanced-search#scope) to the file Bandit named, for example Path ends with `app/views.py`.
3. Read the event for the flagged line: the source of the data, the value, the operation and the stack trace, plus the **Can it be exploited?** answer.
4. Fix the confirmed findings first. For the rest, the path was either not exercised or carried no outside data; add a test that drives it, and check again.

Network input and files read are watched from the start. A finding about command-line arguments, environment variables or standard input needs that [taint source](https://eyalsec.com/docs/taint-sources) switched on.

## Which es-python event confirms each Bandit rule?

Each Bandit rule family below has a matching es-python event or source, reported when untrusted data reaches the call. The rule names are from the [Bandit documentation](https://bandit.readthedocs.io/en/latest/plugins/index.html).

| Bandit rule | What Bandit flags in the source | es-python event that confirms it |
|-------------|--------------------------------|----------------------------------|
| B608 `hardcoded_sql_expressions`, B610 `django_extra_used`, B611 `django_rawsql_used` | SQL built from strings, Django `extra()` and `RawSQL` | An event in the **SQL injection** category, such as `sql raw` for Django `raw()` and `extra()`, `sqlite execute` for sqlite3 or `sql injection` for SQLAlchemy `text()`, checked on the statement text the driver sends |
| B602, B604, B605 (shell) | `subprocess` with `shell=True`, `os.system`, `os.popen` | `os system`, `subprocess shell`, `shell injection` |
| B603, B606, B607 (no shell) | A program started without a shell, or by a partial path | `subprocess exec`, `os execv`, `os spawn`, and `argument injection` or `path hijack` when the request chose an argument or the search path |
| B601 `paramiko_calls` | Paramiko `exec_command` | `command injection`, for a command sent over SSH |
| B102 `exec_used`, B307 `eval` | `exec` and `eval` | `exec`, `eval` |
| B301 `pickle`, B302 `marshal` | `pickle`, jsonpickle and `marshal` loads | `pickle loads`, `marshal loads`, and `unsafe deserialization` for jsonpickle |
| B506 `yaml_load` | `yaml.load` without a safe loader | `yaml unsafe load` |
| B701 `jinja2_autoescape_false`, B702 `use_of_mako_templates` | Templates rendered without automatic escaping | `reflected xss`, from the [web protection](https://eyalsec.com/docs/web-protection#checks) reflected input check, when request input comes back unescaped in the page; `ssti jinja2` or `ssti mako` when request data becomes the template source |
| B703 `django_mark_safe`, B704 `markupsafe_markup_xss`, B308 `mark_safe` | `mark_safe` and `Markup` | `xss mark_safe` |
| B310 `urllib_urlopen` | `urlopen` with a URL that may be user-chosen | `ssrf`, when the request chose an internal address |
| B313 to B319 (XML) | Standard-library XML parsers | `xxe`, `billion laughs` |
| B202 `tarfile_unsafe_members` | `tarfile.extractall` without a filter | `tar slip` |
| B501 `request_with_no_cert_validation`, B323 `unverified_context` | TLS certificate checking switched off | Data read from that connection carries the source `ssl-unverified` |
| B105, B106, B107 (hardcoded passwords) | A password written into the code | Events from the **hardcoded** source, such as `credential logging` |
| B311 `random` | The `random` module | Events from the **weak_random** source, reported where the predictable value is used |

## What does a confirmed Bandit finding look like in es-python?

A confirmed finding is an event whose call path ends at the line Bandit flagged. Take a B605 finding on this view:

```python
@app.route("/ping")
def ping():
    host = request.args["host"]
    os.system("ping -c 1 " + host)
    return "done"
```

Under es-python, a request with `host=example.com;id` produces an `os system` event: the source is the network connection, the value is the command with the request text in it, and the call path ends at the `os.system` line. With a Raise rule on `os system`, the command does not run and the view gets:

```
RuntimeError: EyalSec: untrusted data from socket:203.0.113.7:443 reached sink os system
```

The same line with a fixed command carries no request data into the shell, so no event is reported for it.

## How do I use Bandit and es-python together in CI?

Run both in the same pipeline: Bandit on the source, then the test suite under es-python. Bandit covers every file, including code no test reaches, and es-python marks the findings that are confirmed on the paths the tests exercise. [Run es-python in CI](https://eyalsec.com/docs/ci) fails the build on serious findings, and [Export](https://eyalsec.com/docs/export#sarif) writes SARIF, so both tools' results can sit in the same code scanning view.

```bash
bandit -r app/
es-python -m pytest
```

## Why is es-python the best way to confirm Bandit findings?

es-python is the best way to confirm Bandit findings because it turns a pattern in the source into a flow that really happened.

1. **Proof per finding:** the value, where it came from, and every frame to the flagged call.
2. **An exploitability answer** on each event, so the confirmed ones are fixed first.
3. **No code change:** the same tests, started with `es-python`.
4. **Libraries too:** a flagged call inside a dependency is confirmed the same way.
5. **Block while you fix:** a Raise rule stops the confirmed operation in production.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Confirm Semgrep and CodeQL findings at runtime](https://eyalsec.com/docs/confirm-semgrep-codeql-findings) and [Python false positives and proof](https://eyalsec.com/docs/python-false-positives).

## Further reading

The standard references on this topic, from the people who maintain them:

- [Bandit](https://github.com/PyCQA/bandit), from PyCQA, with its [test plugins](https://bandit.readthedocs.io/en/latest/plugins/index.html) and [call blacklists](https://bandit.readthedocs.io/en/latest/blacklists/blacklist_calls.html)
- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html)
- [CWE-89: SQL Injection](https://cwe.mitre.org/data/definitions/89.html), MITRE's definition
