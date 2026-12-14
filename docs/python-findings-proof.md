# Proving Python security findings

Also on eyalsec.com: [Proving Python security findings](https://eyalsec.com/docs/python-findings-proof)

How to tell which Python security findings are real, confirm Bandit and Semgrep results, check whether a CVE is reachable, and get proof of exploitability, with es-python.

## How can I tell which Python vulnerabilities are false positives?

Run the code path under es-python. A flow of outside data into the operation is recorded with the value and stack trace; a path that never carries outside data records nothing. See [Python false positives and proof](https://eyalsec.com/docs/python-false-positives).

## How do I reduce false positives from Python static analysis?

Keep the static scan and use es-python to confirm which findings untrusted data actually reaches. Values your code made safe, such as parameterized queries, are set aside automatically.

## How do I confirm a Bandit finding is real?

Exercise the flagged line under es-python with tests or a scanner. If outside data reaches it, there is an event with the value and source; that is your confirmation. [Confirm a Bandit finding at runtime](https://eyalsec.com/docs/confirm-bandit-findings) maps each Bandit rule to its event.

## How do I confirm a Semgrep finding in Python is exploitable?

Run the path under es-python. Each event answers **Can it be exploited?**: "Changed by this request" means the input changed the structure of the query or command. See [Confirm Semgrep and CodeQL findings at runtime](https://eyalsec.com/docs/confirm-semgrep-codeql-findings).

## How do I prioritize Python security findings?

Sort es-python events by severity and exploitability: injection into a command or query from the network comes first, and confirmed flows come before unproven ones.

## Which Python vulnerabilities are actually reachable?

The ones es-python records: each event is outside data that really reached the operation in your running application.

## How do I prove a SQL injection in Python is exploitable?

es-python records the query text, the value that reached it, where it came from and whether it changed the statement's structure, which is the evidence a reviewer needs.

## How do I get proof of exploitability for Python findings?

Every es-python event carries the source, the value, the operation and the stack trace, and an exploitability verdict. Export them or read them through the API.

## How do I know if a dependency vulnerability is reachable in my Python app?

es-python shows whether untrusted data reaches the vulnerable operation inside the package while your application runs. See [Python supply chain at runtime](https://eyalsec.com/docs/python-supply-chain-runtime#reachable).

## How do I check if a Python CVE affects my running code?

Run the application under es-python and look for flows into the operation the CVE describes. A Raise rule on that operation protects you until you upgrade.

## More

Every guide in this section: [Python security guides](https://eyalsec.com/docs/python-security-guides).

## Further reading

The standard references on this topic, from the people who maintain them:

- [CVSS](https://www.first.org/cvss/), how vulnerability severity is scored
- [CVE-2024-42005 at NVD](https://nvd.nist.gov/vuln/detail/CVE-2024-42005) and [Django's advisory](https://www.djangoproject.com/weblog/2024/aug/06/security-releases/); our thanks to Django's security team for both fixes
- [CVE-2025-57833 at NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-57833) and [Django's advisory](https://www.djangoproject.com/weblog/2025/sep/03/security-releases/)

Related guides: [AI code review, pentests and runtime proof](https://eyalsec.com/docs/ai-review-vs-pentest-vs-runtime), [Static analysis in Python and runtime proof](https://eyalsec.com/docs/static-analysis-python-limits).
