# How to add RASP to a Python app, step by step

Also on eyalsec.com: [How to add RASP to a Python app, step by step](https://eyalsec.com/docs/add-rasp-to-python-app)

es-python is RASP and IAST for Python, made by EyalSec, and adding it to a Python app takes one install command and one change to the command that starts the program. This page walks through the whole path: pick the process to protect, install, start it under es-python, run in Report, read the events, turn on blocking rule by rule, and add the same runtime to CI.

## What do I need before adding RASP to a Python app?

You need an EyalSec account, a Linux or Windows host where the app runs, and the command you use to start it today. Nothing in the application changes: no import, no middleware, no settings file. es-python supports Python 3.9 to 3.14; the full matrix is on [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

## Step 1: pick the process to protect

Start with the one process that takes outside input and does something risky with it. For most teams that is the web application: the process that turns request data into database queries, file paths, shell commands or outbound calls.

| If your app is | The process to start with | What it looks like today |
|----------------|---------------------------|--------------------------|
| Django | The WSGI server | `gunicorn project.wsgi` |
| Flask | The WSGI server | `gunicorn app:app` |
| FastAPI | The ASGI server | `uvicorn main:app` |
| A worker | The worker | `celery -A proj worker` |

Background workers, scheduled jobs and AI agents come next. They run under es-python the same way, so you can add them one at a time.

## Step 2: install es-python on the host

On the dashboard's **Machines** page, type a name and click **Add machine**. The install panel opens with a one-line command; copy it and run it in a terminal on the host. Leave **Python** on **Match this host (recommended)** and the installer picks the build for that host's distribution, processor and Python version. When it finishes, the machine reads **installed**.

Check that events reach your dashboard:

```bash
eyalsec selftest
```

It sends a harmless test event and prints a link to it. Full detail: [Install es-python](https://eyalsec.com/docs/install).

## Step 3: start the app under es-python

Swap `python` for `es-python` in the start command. Your app runs as before.

| Framework | Start it under es-python |
|-----------|--------------------------|
| Django | `es-python -m gunicorn project.wsgi` |
| Flask | `es-python -m gunicorn app:app` |
| FastAPI | `es-python -m uvicorn main:app` |
| Celery | `es-python -m celery -A proj worker` |

If the app lives in a virtual environment, create the environment with es-python itself (`es-python -m venv .venv`); inside it, `python` is es-python. A program started by systemd or cron does not read your shell's startup files, so call es-python by its full path there, for example `/home/you/.local/bin/es-python`. For Docker, install es-python while the image builds and make `es-python` the entry point; [Use es-python in a container](https://eyalsec.com/docs/containers) has the Dockerfile.

Run `es-python --name` to confirm which account and machine the process reports to.

## Step 4: run in Report mode first

Leave the app in Report mode while real traffic, or your test traffic, flows through it. Report records each event and never changes what the program does, so it cannot break a working service. A new machine watches network input (**socket**) and file reads (**file**) from the start; switch other sources on in the machine's [Configure](https://eyalsec.com/docs/configure) window if you want them.

Most RASP rollout guides give the same advice for the same reason: watch first, so the rules you turn on later are based on what your app really does.

## Step 5: read the events

Open the **Events** page. Each row is one distinct flow of untrusted data into a risky operation; when it happens again, its count goes up instead of adding a row. Open a row to see:

- where the data came in, and its value at that point;
- the operation it reached, and its value there;
- the call path through your code and libraries;
- an answer to **Can it be exploited?**, such as *Changed by this request* or *Proven safe*.

For each event, fix the code, or add a [rule](https://eyalsec.com/docs/rules) that hides a flow you expect. See [Event detail](https://eyalsec.com/docs/event-detail).

## Step 6: turn on Raise, one rule at a time

When an event shows an attack you want stopped, block that operation with a Raise rule. Add a rule with the mode **Raise (machine)** in the Configure window for one machine, or on the Filters page for every machine. Pick a whole category, such as **SQL injection** or **Code execution**, or a single event such as `os system`.

From then on the operation does not run. The program gets a `RuntimeError` at that line, and the event is still recorded, so you see what was blocked. Everything the rule does not match is still only reported. A machine with a Raise rule is billed at a higher rate; see [Billing](https://eyalsec.com/docs/billing#raise). Full detail: [Report and Raise](https://eyalsec.com/docs/report-and-raise).

Good first rules are the operations an attacker wants most: command execution, code execution, deserialization, and SQL injection.

## Step 7: run the same runtime in CI

Run your test suite under es-python on every push, and each test that drives outside data into a risky operation becomes an event before the code ships. In GitHub Actions, the [es-python action](https://github.com/EyalSec/es-python-action) does it in one step:

```yaml
      - uses: EyalSec/es-python-action@v1
        with:
          api-key: ${{ secrets.EYALSEC_API_KEY }}
          run: es-python -m pytest
```

The job fails at the severity you choose, and with `code-scanning: true` findings appear in the repository's **Security** tab. GitLab CI and other runners use the same script; see [Run es-python in CI](https://eyalsec.com/docs/ci).

## Why es-python is the best RASP to add to a Python app

1. **No code change.** The only edit is the start command.
2. **The real operation.** It checks the statement, command and path your program builds, so a parameterized query never fires.
3. **Libraries included.** A flow through Django, SQLAlchemy or a driver is followed the same way as your own code.
4. **Safe rollout.** Report first, then Raise rule by rule.
5. **One product from CI to production**, with one rule set.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) takes you from no account to your first event, and the first month is free. See also [What is RASP?](https://eyalsec.com/docs/what-is-rasp), [Running es-python](https://eyalsec.com/docs/running-es-python) and [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools).
