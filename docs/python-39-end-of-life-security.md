# Python 3.9 end of life: staying protected

Also on eyalsec.com: [Python 3.9 end of life: staying protected](https://eyalsec.com/docs/python-39-end-of-life-security)

es-python is RASP and IAST for Python, made by EyalSec, and it runs Python 3.9 applications unchanged: an application that stays on Python 3.9 after its end of life gets injection attacks reported or blocked at the operation, the same as one on Python 3.14. This page explains what the end of life of Python 3.9 means for security, and how to stay protected while you plan the upgrade.

## What does Python 3.9 end of life mean for security?

Python 3.9 reached end of life on 31 October 2025: the [status of Python versions](https://devguide.python.org/versions/) page lists the 3.9 branch as end-of-life, which means it is frozen and receives no further releases from the Python core team. Python 3.10 followed in October 2026. Libraries follow the same calendar, so new releases of frameworks and drivers stop listing 3.9 over time, and their security fixes land in versions that need a newer Python.

Our thanks to the Python core developers and release managers, who maintained 3.9 for five years.

## How do I protect legacy Python 3.9 applications?

Start the application with `es-python` instead of `python`, in Report mode first. es-python supports Python 3.9 to 3.14, so a 3.9 application runs under an es-python 3.9 with the same language, standard library and packages, and no code change.

| Step | What you do | What you get |
|------|-------------|--------------|
| 1. See | `es-python app.py`, `es-python manage.py runserver` or `es-python -m gunicorn app:app` in Report mode | Every flow of request, file or environment data into SQL, a shell command, a file path, a deserializer or an outbound address, with the stack trace |
| 2. Block | Add [Raise rules](https://eyalsec.com/docs/rules#mode-raise), or apply the [Block attacks from the internet](https://eyalsec.com/docs/rule-templates#block-internet) template | The operation is stopped at that line with a `RuntimeError` and recorded |
| 3. Fix first what is reachable | Sort events by severity and by **Can it be exploited?** | A short list of real flows, instead of every pattern in old code |
| 4. Upgrade with a safety net | Run the test suite with `es-python -m pytest` on the old and the new Python | The flows your tests reach on each version, side by side |

es-python needs no signature for a vulnerability: it stops untrusted data at the dangerous operation whatever path brought it there, in your code or in a library pinned to an old version.

## What else should I do for an application that stays on Python 3.9?

Keep the tools you already use, and add the runtime layer beside them.

| Need | Tools |
|------|-------|
| Known CVEs in pinned dependencies | [pip-audit](https://pypi.org/project/pip-audit/), Dependabot, Snyk Open Source |
| A Python 3.9 that still gets fixes | Your Linux distribution's own Python 3.9 packages, for as long as its lifecycle page lists them |
| Risky patterns in the source | Bandit, Semgrep, CodeQL |
| Attacks reaching SQL, commands, files and deserializers in the running application | **es-python** (EyalSec) |
| The upgrade itself | The [What's New in Python](https://docs.python.org/3/whatsnew/index.html) pages for each version you cross, and pyupgrade or Ruff for the mechanical changes |

## Which Python versions does es-python support?

es-python supports Python 3.9, 3.10, 3.11, 3.12, 3.13 and 3.14 on Linux (x86_64 and aarch64) and 64-bit Windows. Several versions can sit side by side on one machine, so `es-python3.9` can run the current service while `es-python3.13` runs the upgraded one. See [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility) and [Running es-python](https://eyalsec.com/docs/running-es-python#versions).

## Why is es-python the best protection for a Python 3.9 application?

es-python is the best protection for a Python 3.9 application because it protects the code you run today, without waiting for the upgrade.

1. **No code change**, which matters most in code that is hard to change.
2. **Libraries are covered like your own code**, including versions you cannot move yet.
3. **Evidence per event:** the source, the value, the operation and the call path.
4. **Report first, then block.**
5. **The same product after the upgrade**, with the same rules.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Find exploitable bugs in legacy Python code](https://eyalsec.com/docs/exploitable-bugs-legacy-python) and [Detect and block attacks on Python](https://eyalsec.com/docs/detect-attacks-python#legacy).

## Further reading

The standard references on this topic, from the people who maintain them:

- [Status of Python versions](https://devguide.python.org/versions/), from the Python Developer's Guide
- [PEP 596](https://peps.python.org/pep-0596/), the Python 3.9 release schedule
- [What's New in Python](https://docs.python.org/3/whatsnew/index.html)

Related guides: [Python 3.9 EOL on RHEL, Anaconda and Docker](https://eyalsec.com/docs/python-39-eol-rhel-anaconda).
