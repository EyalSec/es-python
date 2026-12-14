# Moving off the Sqreen Python agent

Also on eyalsec.com: [Moving off the Sqreen Python agent](https://eyalsec.com/docs/sqreen-python-agent-migration)

es-python is RASP and IAST for Python, made by EyalSec, and it is the runtime protection to move to when a Django, Flask or Pyramid application still carries the Sqreen Python agent. This page is the migration how-to: how to find every trace of the old agent in a codebase, what to remove, and how to bring the same services up under es-python in Report mode first and blocking after. For the wider list of tools, see [Sqreen alternatives for Python](https://eyalsec.com/docs/sqreen-alternatives-python).

## What happened to Sqreen?

Datadog acquired Sqreen, and Datadog announced that the acquisition closed on April 12, 2021. On PyPI, the `sqreen` package's last stable release is 1.27.4, published on October 4, 2021, followed by a single pre-release, 1.28.0b1, in November 2022. The package description still points to a sign-up on `my.sqreen.com` to get a token.

Sources: [Datadog's announcement of the completed acquisition](https://www.datadoghq.com/about/latest-news/press-releases/datadog-completes-acquisition-of-sqreen/), [sqreen release history on PyPI](https://pypi.org/project/sqreen/#history) and [vibe-eval's Sqreen page](https://vibe-eval.com/alternatives/sqreen/).

## Is the Sqreen Python agent still updated?

The PyPI release history above is the place to check, and it shows no stable release after October 2021. The agent's own description lists compatibility with Python 2.7 and 3.4 and higher and with Flask, Django and Pyramid, which is the stack it was written for. A team that wants protection on the Python versions it runs today, 3.9 to 3.14, should plan the move.

## How do I find the Sqreen agent in my codebase?

The agent was set up in one of two ways, plus a config file. Search the repository and the deployment files for each:

| Look for | Where it usually sits |
|----------|----------------------|
| `sqreen` in `requirements.txt`, `pyproject.toml`, `Pipfile` or `setup.py` | The dependency list |
| `sqreen.ini`, which holds the token | The project root |
| `sqreen-start` in front of the server command | Dockerfiles, Procfiles, systemd units, Kubernetes manifests |
| `import sqreen` and `sqreen.start()` | The top of `app.py` or `wsgi.py` |

A one-line search covers most of it: `grep -rnE 'sqreen' --include='*.py' --include='*.txt' --include='*.toml' --include='*.ini' --include='Dockerfile' --include='Procfile' .`

## How do I replace the Sqreen agent with es-python?

1. **Install es-python on the machine.** Add a machine on the dashboard and run the install command from the [Quick start](https://eyalsec.com/docs/quick-start). For containers, see [Containers](https://eyalsec.com/docs/containers).
2. **Remove the Sqreen pieces.** Delete the `sqreen` dependency, the `sqreen.ini` file and its token, and the `import sqreen` and `sqreen.start()` lines.
3. **Change the start command.** Where the command was `sqreen-start gunicorn project.wsgi`, it becomes `es-python -m gunicorn project.wsgi`. es-python needs no import, middleware or token in the code.
4. **Run in Report mode.** Every machine starts in Report mode, which records each flow and changes nothing in how the program runs. Let real traffic and your test suite run for a while.
5. **Read the events.** Each event names the source, the value, the operation it reached and the stack trace. Fix the real flows, and add a [rule](https://eyalsec.com/docs/rules) for flows you expect.
6. **Turn on blocking.** Switch on [Report and Raise](https://eyalsec.com/docs/report-and-raise) for the classes you want stopped. The [Block attacks from the internet](https://eyalsec.com/docs/rule-templates#block-internet) template holds ready-made rules.

| Before, with Sqreen | After, with es-python |
|---------------------|------------------------|
| `sqreen-start gunicorn project.wsgi` | `es-python -m gunicorn project.wsgi` |
| `import sqreen; sqreen.start()` in `wsgi.py` | Remove the lines; start the server with `es-python` |
| Flask app started with `python app.py` | `es-python -m flask run`, or `es-python app.py` |

## What else does es-python cover after the move?

es-python covers the whole Python process, so the move is a chance to protect more than the web tier.

- **Workers and jobs.** Celery, RQ and Dramatiq workers and cron scripts run under `es-python` the same way as the web app.
- **Data from more places.** Network input and files are on from the start; environment variables, command-line arguments, standard input and database rows can be switched on as [sources](https://eyalsec.com/docs/taint-sources).
- **The real operation.** SQL injection is decided on the statement the driver sends, so a parameterized query never fires.
- **Tests.** `es-python -m pytest` in CI reports the same flows before release.
- **Newer frameworks.** FastAPI, Starlette, aiohttp and Tornado are covered alongside Django, Flask and Pyramid.

## Where do the security events go after the move?

To your EyalSec dashboard, and from there to your SIEM if you want them there. [Event forwarding](https://eyalsec.com/docs/event-forwarding) sends each event over HTTPS to Splunk, Elastic, Datadog, Microsoft Sentinel or Google Security Operations, signed so your receiver can check it.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Sqreen alternatives for Python](https://eyalsec.com/docs/sqreen-alternatives-python), [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools) and [Django RASP](https://eyalsec.com/docs/django-rasp).
