# Python supply chain at runtime

Also on eyalsec.com: [Python supply chain at runtime](https://eyalsec.com/docs/python-supply-chain-runtime)

A compromised or malicious PyPI package runs with all the rights of your application. Dependency scanners tell you which versions are known to be vulnerable; this page explains how to see what your dependencies actually do when they run, and how to stop them, with es-python.

## Seeing what a dependency does

es-python watches every operation in the process, in your code and in every installed package alike. When a library starts a program, runs a shell command, evaluates code, writes a file or connects somewhere, that is visible:

- [Python runs](https://eyalsec.com/docs/python-runs) lists every program es-python started, with its full command line, machine and user;
- the [Outbound connections](https://eyalsec.com/docs/outbound-connections) policy with **Every connection** and **Report only** records every address your program connects to, so a package calling home stands out;
- events show when outside data reaches a dangerous operation inside a library, with the library's file and line in the stack trace.

Open source: `python -m eyalsec_guard --deps app.py` prints one block per installed dependency with the commands it ran, the hosts it contacted, the native libraries it loaded, the code it evaluated, the classes it unpickled and the files it touched. See [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard#deps).

## Stopping a malicious package

An allow-list policy (a few **Allow** rules for the services you call, then **Deny** `*`) blocks a package from connecting anywhere else. Raise rules stop commands and code evaluation from the sources you choose. The **Files other users can change** source reports Python code loaded from files another user on the machine could have modified. See [Taint sources](https://eyalsec.com/docs/taint-sources).

## Is a dependency CVE reachable?

A flow of untrusted data into the vulnerable operation of a library is evidence the CVE matters for your application; no flow on your traffic and tests is evidence it is not reached there. See [Which Python findings are real](https://eyalsec.com/docs/python-false-positives#cve).

## Further reading

The standard references on this topic, from the people who maintain them:

- [SLSA](https://slsa.dev/), a framework for supply chain integrity
- [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/)
- [Python `pickle` documentation](https://docs.python.org/3/library/pickle.html), which warns against unpickling untrusted data
