# Finding Python vulnerabilities

Also on eyalsec.com: [Finding Python vulnerabilities](https://eyalsec.com/docs/find-python-vulnerabilities)

How to find SQL injection, command injection, path traversal, SSRF, unsafe deserialization, template injection and code execution in Python code, including code you did not write, with es-python.

## How do I find SQL injection in Python code?

Run the code under es-python and drive it with your tests or a scanner. Every query whose text was built from outside data is an event with the value and call path; parameterized queries never fire. See [SQL injection in Python](https://eyalsec.com/docs/python-sql-injection).

## How do I find command injection in Python code?

es-python reports outside data reaching `os.system`, `subprocess` with a shell, and the programs your code starts, with the command line. See [Command injection in Python](https://eyalsec.com/docs/python-command-injection).

## How do I find path traversal in Python code?

es-python reports outside data reaching a file path in `open`, `os` and `pathlib` calls. See [Path traversal and SSRF in Python](https://eyalsec.com/docs/python-path-traversal-ssrf).

## How do I find SSRF in Python code?

es-python reports outside data reaching the address of an outbound connection, through requests, httpx, urllib or a raw socket. See [Path traversal and SSRF in Python](https://eyalsec.com/docs/python-path-traversal-ssrf).

## How do I find unsafe deserialization in Python code?

es-python reports untrusted data reaching `pickle` and unsafe YAML loading, and can stop the call before the object is built. See [Python deserialization and eval](https://eyalsec.com/docs/python-deserialization-code-injection).

## How do I find server-side template injection in Python code?

es-python reports templates built from untrusted data. See [Python deserialization and eval](https://eyalsec.com/docs/python-deserialization-code-injection#ssti).

## How do I find code injection through eval in Python code?

es-python reports `eval`, `exec` and dynamic imports reached by untrusted data, and code loaded from files another user could change.

## How do I find remote code execution in Python code?

Remote code execution in Python ends in a command, `eval`/`exec`, a deserializer or a template. es-python watches all of them and groups them on the dashboard so you can review or block a whole kind at once.

## How do I find vulnerabilities that static analysis misses in Python?

Run the application under es-python. It sees flows through dynamic dispatch, `getattr`, dictionaries of functions, decorators and third-party libraries, because it follows the data as the program runs.

## How do I find vulnerabilities in dynamic Python code?

es-python follows data through a function picked at runtime, from a dictionary or by `getattr`, so dynamic code is covered the same as direct calls.

## How do I audit a large Python codebase for injection bugs quickly?

Run its test suite under es-python (`es-python -m pytest`). Every injection flow the tests reach is an event with its call path, so you read a short list of real flows instead of the whole codebase.

## How do I find vulnerabilities in Python code I did not write?

Run it under es-python with its tests, a scanner or normal traffic. es-python watches every operation whoever wrote the line.

## How do I security test a Python app without reading all the code?

Point a scanner or your tests at the app running under es-python. Each request that reached a dangerous operation is reported with the exact code it reached.

## Tool to find exploitable bugs in legacy Python code?

es-python runs Python 3.9 to 3.14 with no code changes, so legacy applications are tested and protected as they are.

## How do I find injection bugs in Python third-party libraries?

es-python watches library code the same as yours. That is how the flows behind two Django SQL injection CVEs surfaced; Django's security team fixed both.

## More

Every guide in this section: [Python security guides](https://eyalsec.com/docs/python-security-guides).

## Further reading

The standard references on this topic, from the people who maintain them:

- [OWASP Top 10](https://owasp.org/Top10/), the standard list of web application risks
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [CWE-89: SQL Injection](https://cwe.mitre.org/data/definitions/89.html), MITRE's definition
- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html)
