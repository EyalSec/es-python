# Python package security scanners and runtime

Also on eyalsec.com: [Python package security scanners and runtime](https://eyalsec.com/docs/python-package-security-scanners)

es-python is RASP and IAST for Python, made by EyalSec, and next to the scanners that read PyPI packages before you install them it shows what each dependency really does inside your running application, and stops it when outside data steers it into a command, query, file path or connection. This page sorts the Python package security scanners by what they check, with each tool's facts taken from its own page, and shows how to add the runtime view.

## What do Python package security scanners check?

They answer four different questions: does an installed version have a known vulnerability, does a package look malicious, is a dependency risky to rely on, and does your own code reach the dangerous part. Most teams want at least the first two in CI.

| Question | Tools |
|----------|-------|
| Known vulnerabilities in installed versions | pip-audit, PatchSight, package-doctor |
| Malicious or suspicious package code | GuardDog, Socket |
| Supply chain and reputation risk | depenemy, Socket, package-doctor |
| Dangerous code paths in source you review | Codexray, rce-path |
| What each dependency did when it ran | **es-python** (EyalSec), eyalsec-guard `--deps` (EyalSec, MIT) |

## Which tools scan PyPI packages for vulnerabilities?

- **pip-audit** audits environments and requirements files against the Python Packaging Advisory Database and OSV, can apply fixes with `--fix`, and can emit a CycloneDX SBOM. It is maintained under the PyPA, in part by Trail of Bits. Source: [pip-audit on PyPI](https://pypi.org/project/pip-audit/).
- **PatchSight** (Apache 2.0) goes one step further: it records which functions carry each fixed bug and checks whether your code references them, with SARIF output for code scanning. Only package names and versions are sent to OSV. Source: [patchsight on PyPI](https://pypi.org/project/patchsight/).
- **package-doctor** (MIT) ranks advisories on your pinned versions by CISA's known-exploited list and FIRST EPSS, flags packages at a trust boundary that nobody maintains any more, and can act as a hook that checks installs proposed by a coding agent. Source: [package-doctor on PyPI](https://pypi.org/project/package-doctor/).

## Which tools detect malicious Python packages?

- **GuardDog** (Datadog, Apache 2.0) identifies malicious PyPI and npm packages, among other ecosystems, with YARA rules over package source and checks on package metadata. A finding is rated high risk when a capability, such as network access, and a threat indicator appear together in the same file. Source: [guarddog on PyPI](https://pypi.org/project/guarddog/).
- **Socket** supports Python through uv, pip, Poetry and Anaconda. Its documentation lists alerts for known malware, new install scripts, use of shell, network, filesystem and environment APIs, obfuscated code and likely typosquats, and it scans pickle files inside PyPI packages. Sources: [Socket introduction](https://docs.socket.dev/docs/introduction) and [language support](https://docs.socket.dev/docs/language-support).

## Which tools check dependency risk and reputation?

**depenemy** (MIT) audits npm, Python, Rust and Solidity dependencies in one command. It flags behaviour such as unpinned version ranges, a missing lockfile or no release cooldown, and reputation signals such as a new package, a young author account or low download counts, and it ships as a GitHub Action. Source: [depenemy on PyPI](https://pypi.org/project/depenemy/).

## Which static tools find RCE paths in Python source?

- **Codexray** (MIT) analyses `.py` files and Jupyter notebooks locally and flags shell execution and dangerous builtins, with no telemetry and no code upload. Source: [codexray-analyser on PyPI](https://pypi.org/project/codexray-analyser/).
- **rce-path** traces modeled inputs, such as Flask request fields and function parameters, through assignments, f-strings and branches to `eval`, `exec`, `os.system` and shell `subprocess` calls, using Python's abstract syntax tree. It reads the target as source and never imports or runs it, and each finding lists the assumptions a reviewer still has to check. Source: [Python RCE static analysis with rce-path](https://dzone.com/articles/python-rce-static-analysis), DZone, November 2026.

These tools are a good fit for reviewing a package's source before you adopt it.

## How do I see what a Python dependency actually does at runtime?

Run your program or its tests with eyalsec-guard's `--deps` option: at exit it prints one block per installed dependency with the commands it ran, the hosts it contacted, the native libraries it loaded, the code it evaluated, the classes it unpickled and the files it touched.

```bash
pip install eyalsec-guard
python -m eyalsec_guard --deps app.py
pytest --eyalsec-guard-deps
```

`--deps-json` writes the same report as a file, so a pull request that bumps a dependency can show a diff of what it does. To stop a package as it acts, `python -m eyalsec_guard --block command,code,network --allow-host '*.yourcompany.com' app.py` reports each attempt and refuses it. See [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard#deps).

## Why add es-python to a package scanner?

A scanner reads a package; es-python watches it inside your application, with your data. Start the application or `es-python -m pytest` and every dependency call that carries outside data into a shell command, SQL query, file path, deserializer or outbound connection becomes an event, with the package's file and line in the stack trace. In Report and Raise mode the operation is stopped at that line, which also covers a flaw nobody has published yet.

| Layer | When it runs | Tools |
|-------|--------------|-------|
| Before install | On the package or lockfile | pip-audit, GuardDog, Socket, depenemy, package-doctor, PatchSight |
| In review | On source | Codexray, rce-path |
| In tests and production | In the running process | **es-python** (EyalSec); eyalsec-guard (EyalSec, MIT) |

Keep the scanners in CI and add es-python where the code runs. [Python dependency calls at runtime](https://eyalsec.com/docs/python-dependency-runtime-monitoring) and [Supply chain and security testing](https://eyalsec.com/docs/python-supply-chain-testing) go further.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python dependency calls at runtime](https://eyalsec.com/docs/python-dependency-runtime-monitoring), [Python supply chain at runtime](https://eyalsec.com/docs/python-supply-chain-runtime) and [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard).
