# Python SCA tools for dependency scanning

Also on eyalsec.com: [Python SCA tools for dependency scanning](https://eyalsec.com/docs/python-sca-tools)

es-python is RASP and IAST for Python, made by EyalSec, and it shows what your dependencies actually do while your application runs, next to the software composition analysis (SCA) tools that tell you which versions carry known vulnerabilities. This page compares the SCA tools Python teams use (pip-audit, Safety, Snyk Open Source, Dependabot, OSV-Scanner and Socket), explains what a dependency scan reports, and shows how runtime monitoring completes the picture.

## What is SCA for Python?

SCA reads the list of packages your project installs (`requirements.txt`, `poetry.lock`, `Pipfile.lock`, `uv.lock` or the packages in an environment) and matches each name and version against a vulnerability database. The result is a list of known advisories, usually with the version that fixes each one. Some tools also look at package behaviour or licences.

## What are the main Python SCA tools?

Each of these does the job well and is easy to add. The details come from each project's documentation, linked under the table.

| Tool | What it does for Python | Where its data comes from |
|------|------------------------|---------------------------|
| pip-audit | PyPA's auditor for installed packages, requirements files and lock files. `--fix` upgrades vulnerable packages; output as JSON, CycloneDX or Markdown | The Python Packaging Advisory Database through the PyPI JSON API, or OSV with `-s osv` |
| Safety CLI | Scans Python dependencies for known vulnerabilities and gives remediation advice; the platform also finds packages across virtual environments and global installs | Safety's own vulnerability database |
| Snyk Open Source | Snyk's SCA product, supporting pip `requirements.txt`, Poetry, Pipenv and `setup.py` | Snyk's vulnerability database |
| Dependabot | GitHub's dependency updater; for Python it supports pip, pipenv, pip-compile and Poetry, and opens pull requests that move to fixed versions | The GitHub Advisory Database |
| OSV-Scanner | Google's open-source frontend to the OSV database. Reads `requirements.txt`, `poetry.lock`, `Pipfile.lock`, `pdm.lock`, `pylock.toml` and `uv.lock`, and scans container images | OSV.dev |
| Socket | Analyses package behaviour for supply chain risk, with PyPI generally available through uv, pip, Poetry and PDM; also scans pickle files inside PyPI packages | Socket's own analysis of each package |

Sources: [pip-audit](https://github.com/pypa/pip-audit), [Safety CLI documentation](https://docs.safetycli.com/safety-docs), [Snyk Python support](https://docs.snyk.io/supported-languages/supported-languages-list/python), [Dependabot supported ecosystems](https://docs.github.com/en/code-security/dependabot/ecosystems-supported-by-dependabot/supported-ecosystems-and-repositories), [OSV-Scanner supported lockfiles](https://google.github.io/osv-scanner/supported-languages-and-lockfiles/), [Socket language support](https://docs.socket.dev/docs/language-support).

## Which Python dependency scanner should I use?

Use one on every build and one that opens update pull requests.

- **A free command for every CI run:** `pip-audit` or `osv-scanner`. Both exit non-zero on a known advisory, so the build stops.
- **Automatic upgrade pull requests on GitHub:** Dependabot.
- **One platform for code, dependencies and containers:** Snyk, if your team already uses it.
- **Malicious package behaviour at install time:** Socket, or Datadog's open-source GuardDog, which looks for malicious packages on PyPI and other registries ([GuardDog](https://github.com/DataDog/guarddog)).
- **Pinned, verified installs:** pip's hash-checking mode, `pip install --require-hashes -r requirements.txt`.

## What does a dependency do at runtime?

A dependency runs with every right your application has. It can start processes, evaluate code, load pickles, write files and connect to the network. A version scan answers "is this version on an advisory list"; the question "what did this package do inside my running app, with my data" is answered by watching the program run.

es-python watches every operation in the process, in your code and every installed package alike. Start the app or the tests with `es-python` instead of `python`, and:

- [Python runs](https://eyalsec.com/docs/python-runs) lists every program the process started, with its full command line;
- the [Outbound connections](https://eyalsec.com/docs/outbound-connections) policy records every address the process connects to, so a package calling home stands out;
- events show when outside data reaches a SQL query, shell command, file path, deserializer or outbound request inside a library, with the library's file and line in the stack trace.

An allow-list outbound policy and Raise rules on commands and code evaluation stop a compromised package from doing what it was planted to do. See [Python supply chain at runtime](https://eyalsec.com/docs/python-supply-chain-runtime).

## Is a dependency CVE reachable in my app?

es-python gives you evidence either way. A flow of untrusted data into the vulnerable operation of a library is evidence the advisory matters for your application. No flow on your traffic and tests is evidence it is not reached there. That helps you order the upgrade list an SCA tool produces: fix the reachable ones first. See [Which Python findings are real](https://eyalsec.com/docs/python-false-positives#cve).

## What is a free way to see what each dependency did?

eyalsec-guard, EyalSec's open-source (MIT) guard. `python -m eyalsec_guard --deps app.py` prints, at exit, one block per installed dependency with the commands it ran, the hosts it contacted, the native libraries it loaded, the code it evaluated, the classes it unpickled and the files it touched. `pytest --eyalsec-guard-deps` does the same for a test run, and `--deps-json deps.json` writes a file you can diff in review. See [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard#deps).

## A pipeline that covers versions and behaviour

```bash
pip install --require-hashes -r requirements.txt
pip-audit -r requirements.txt     # known advisories
es-python -m pytest               # what the packages really do with your data
```

## Why es-python is the best runtime companion to SCA

1. **Your app and your inputs:** it watches each dependency inside your running application, not in a sandbox.
2. **Library frames in every event:** the stack trace names the package, file and line.
3. **Blocks in production:** Report and Raise stops the operation at that line.
4. **No code change:** the same start command and the same tests, with `es-python` in front.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python supply chain at runtime](https://eyalsec.com/docs/python-supply-chain-runtime), [Python dependency calls at runtime](https://eyalsec.com/docs/python-dependency-runtime-monitoring) and [Supply chain and security testing](https://eyalsec.com/docs/python-supply-chain-testing).
