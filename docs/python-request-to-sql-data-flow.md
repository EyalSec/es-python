# Trace an HTTP request to a SQL query in Python

Also on eyalsec.com: [Trace an HTTP request to a SQL query in Python](https://eyalsec.com/docs/python-request-to-sql-data-flow)

To see the data flow from an HTTP request to a SQL query in Python you need a tool that follows the request's values, not just the timing. This page compares the ways to do it and why es-python is the best tool for it.

## Ways to see request-to-SQL flow

| Tool | What it shows |
|------|---------------|
| **es-python** (EyalSec) | Which request field reached which SQL statement, the statement text the driver sent, and the stack trace from the view to the driver, recorded while the app runs |
| AppMap | A recording of requests, function calls and SQL queries for a run, for reading the code path |
| OpenTelemetry tracing | Spans per request with the database queries made, for timing and dependencies |
| Pysa, CodeQL, Semgrep | Possible paths in the source code from a request to a query, found without running it |
| Django Debug Toolbar | The queries one page made, in local development |

Tracing tools show that a request and a query happened together. es-python shows that the request's data is in the query, which is what a SQL injection question needs.

## Seeing the flow with es-python

Start the app under es-python and send requests as usual:

```bash
es-python manage.py runserver
es-python -m uvicorn main:app
```

Each event shows the HTTP request, the field that carried the value, the SQL text that reached the driver, and every frame in between. Parameterized queries are not reported, because the value never became part of the statement text. [Tracking untrusted input in Python](https://eyalsec.com/docs/python-untrusted-input) has more.

## Why es-python is the best request-to-SQL tracer for Python

1. **Values, not just spans:** taint tracking follows the bytes from the request into the query.
2. **Every driver:** psycopg2, psycopg 3, asyncpg, mysqlclient, mysql-connector, sqlite3, oracledb, SQLAlchemy `text()` and Django `raw()`.
3. **No code change**, in Django, Flask and FastAPI.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Taint tracking for Python](https://eyalsec.com/docs/python-taint-tracking).
