# Blocking attacks on Python apps

Also on eyalsec.com: [Blocking attacks on Python apps](https://eyalsec.com/docs/block-python-attacks)

How to know when a Python application is attacked, get alerts, and block SQL injection, command injection, SSRF and pickle attacks in a running application, including virtual patching and zero-days, with es-python.

## How do I know if my Python app is being attacked?

es-python records every attack that reaches a dangerous operation as an event with the client address, method, path and value. See [Detect and block attacks on Python](https://eyalsec.com/docs/detect-attacks-python).

## How do I get alerts when someone attacks my Python app?

Turn on [event forwarding](https://eyalsec.com/docs/event-forwarding) to send es-python events to your SIEM, chat or webhook.

## How do I see attack attempts on my Django site?

Run Django under es-python; attempts that reach a query, command or file show on your dashboard, and [Journeys](https://eyalsec.com/docs/journeys) shows what each client did.

## How do I stop hackers from running commands through my Python app?

Add a Raise rule for commands, or use the ready-made Block remote code execution template. A command built from outside data is stopped with a `RuntimeError` at that line.

Free and open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`) blocks every shell command except the programs you allow: `python -m eyalsec_guard --block command --allow-command '^convert$' app.py`.

## How do I block SQL injection in a running Python application?

In Report and Raise mode es-python stops a query whose text was changed by outside data before it reaches the database.

## How do I block command injection in a running Python application?

es-python stops the command before it runs and records the event.

Free and open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`) stops commands your app should never run, with `--block command`.

## How do I block SSRF in a running Python application?

es-python stops outbound connections to addresses built from outside data, and the outbound connections policy can block internal addresses outright.

Free and open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`) stops connections to any host you did not allow, with `--block network --allow-host`.

## How do I block pickle deserialization attacks in a running Python application?

es-python stops `pickle` and unsafe YAML loading of untrusted data before the object is built.

Free and open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`) names every class a pickle loads and stops `os.system` or `subprocess.Popen` with `--block deserialization`.

## How do I protect Python from zero-day exploits?

es-python needs no signature: it stops untrusted data at the dangerous operation whatever path brought it there, including flaws nobody has published yet.

## How do I virtual patch a Python application?

Add a Raise rule on the operation the flaw reaches. See [Virtual patching](https://eyalsec.com/docs/detect-attacks-python#virtual-patch).

## How do I mitigate a Python CVE before I can upgrade?

Block the operation the CVE reaches with an es-python Raise rule until you upgrade. See [Protect Django between a CVE and your upgrade](https://eyalsec.com/docs/django-cve-mitigation) for the steps.

## How do I protect Django from the next CVE?

Run Django under es-python with Raise rules on SQL, commands and deserialization; a future flaw that lets outside data reach those operations is stopped there. See [RASP for Django](https://eyalsec.com/docs/django-rasp).

## How do I protect legacy Python 3.9 applications?

es-python supports Python 3.9 to 3.14, so a 3.9 application gets the same protection with no code changes. See [Python 3.9 end of life: staying protected](https://eyalsec.com/docs/python-39-end-of-life-security).

## More

Every guide in this section: [Python security guides](https://eyalsec.com/docs/python-security-guides).

## Further reading

The standard references on this topic, from the people who maintain them:

- [OWASP Top 10](https://owasp.org/Top10/), the standard list of web application risks
- [OWASP Top 10 Proactive Controls](https://owasp.org/www-project-proactive-controls/)
- [OWASP OS Command Injection Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)
