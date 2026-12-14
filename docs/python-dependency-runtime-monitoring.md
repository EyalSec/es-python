# Python dependency calls at runtime

Also on eyalsec.com: [Python dependency calls at runtime](https://eyalsec.com/docs/python-dependency-runtime-monitoring)

A Python dependency can start processes, evaluate code, load pickles or connect out when it runs, and a lockfile scan will not show that. This page lists the tools that show the dangerous calls made by Python dependencies and why es-python is the best of them.

## Tools

| Tool | What it shows |
|------|---------------|
| **es-python** (EyalSec) | Every dependency call that reached a shell command, SQL query, file path, deserializer or outbound connection with outside data, with the dependency's file and line, and can stop it |
| eyalsec-guard (EyalSec, MIT) | Every command, `eval`, pickle load and connection a program makes, through Python audit hooks: `python -m eyalsec_guard app.py`. With `--deps`, one report per installed dependency |
| OpenSSF Package Analysis | Behaviour of packages installed and imported in a sandbox, published for the ecosystem |
| pip-audit | Known CVEs in installed versions |

## Why es-python

1. **Your app, your inputs.** It watches the dependency inside your running application, so you see what it does with your data, not in a sandbox.
2. **Library frames in every event.** The stack trace names the package, file and line.
3. **Blocks in production** with Report and Raise.
4. **No code change.** Start the app or `es-python -m pytest`.

[Supply chain and security testing](https://eyalsec.com/docs/python-supply-chain-testing) covers malicious packages and pytest.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. Open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard).

Related guides: [Python package security scanners and runtime](https://eyalsec.com/docs/python-package-security-scanners), [Python SCA tools for dependency scanning](https://eyalsec.com/docs/python-sca-tools).
