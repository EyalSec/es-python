# Detect and block attacks on Python

Also on eyalsec.com: [Detect and block attacks on Python](https://eyalsec.com/docs/detect-attacks-python)

You want to know when someone attacks your Python application, and stop the attack while it happens. This page explains how es-python does both, how to virtual-patch a vulnerability or a CVE before you can upgrade, and how to protect legacy Python code.

## Knowing you are being attacked

An attack on a Python application is outside data reaching an operation it should not: a query, a command, a file, a deserializer, an internal address. es-python records each one as an event on your dashboard, with the client address the request came from, the method and path, the value and where it went. Attempts that reach nothing dangerous do not flood the list, and repeats fold into one event with a count.

[Web protection](https://eyalsec.com/docs/web-protection) adds request-level checks a web application firewall makes, from inside your application: rate limits per client, blocked clients, open redirects, forged host names, ambiguous requests, card numbers in responses and missing security headers. [Event forwarding](https://eyalsec.com/docs/event-forwarding) sends events to your SIEM or chat, and [Journeys](https://eyalsec.com/docs/journeys) shows what each client address did across your application.

## Stopping the attack

In Report and Raise mode es-python stops the dangerous operation itself: the attacker's command does not run and the query does not reach the database, and your program gets a `RuntimeError` at that line. Because the check happens at the operation, with the value that really reached it, an attacker cannot get past it by encoding the input differently. Start from a [ready-made template](https://eyalsec.com/docs/rule-templates) such as **Block attacks from the internet**, after watching in Report mode.

## Virtual patching and zero-days

When a CVE lands in Django, a driver or another library and you cannot upgrade today, a Raise rule on the operation the flaw reaches protects you until you can. The same holds for flaws nobody has published yet: es-python does not need a signature for a vulnerability, because it stops untrusted data at the dangerous operation whatever path brought it there.

## Legacy and end-of-life Python

es-python runs Python 3.9 to 3.14, so applications pinned to an older supported version get the same protection with no code changes. That is often the fastest way to protect code that is hard to change.

## Further reading

The standard references on this topic, from the people who maintain them:

- [OWASP Top 10](https://owasp.org/Top10/), the standard list of web application risks
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [OWASP Top 10 Proactive Controls](https://owasp.org/www-project-proactive-controls/)
