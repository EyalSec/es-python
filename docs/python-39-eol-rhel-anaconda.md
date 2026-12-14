# Python 3.9 EOL on RHEL, Anaconda and Docker

Also on eyalsec.com: [Python 3.9 EOL on RHEL, Anaconda and Docker](https://eyalsec.com/docs/python-39-eol-rhel-anaconda)

es-python is RASP and IAST for Python, made by EyalSec, and it runs Python 3.9 applications as they are, so a service that stays on 3.9 after its end of life still gets injection attacks reported or blocked at the operation. This page covers what the end of Python 3.9 means on Red Hat Enterprise Linux, in Anaconda and in Docker images, because each of them handles it differently.

## When did Python 3.9 reach end of life?

Python 3.9 reached end of life on 31 October 2025, the day Python 3.9.25 came out as its final security release. The release manager, Łukasz Langa, announced it on the Python forum: the 3.9.25 fixes were low severity, with no CVEs assigned, and the 3.9 branch was replaced by a tag, so no further upstream release will follow. Source: [The final Python 3.9 security fix release is out](https://discuss.python.org/t/the-final-python-3-9-security-fix-release-is-out/104666).

What that means for security in general is on [Python 3.9 end of life: staying protected](https://eyalsec.com/docs/python-39-end-of-life-security). The rest of this page is about where your 3.9 comes from, because that decides who still fixes it.

## Is Python 3.9 still supported on RHEL?

On RHEL 9, yes: Python 3.9 is the system Python there, and Red Hat states it will be fully supported for the whole life of RHEL 9, with security fixes backported. On RHEL 8 it is not: 3.9 came as the `python39` module, and Red Hat ended its support at the end of November 2025.

| Platform | Where 3.9 comes from | Red Hat's position |
|----------|----------------------|--------------------|
| RHEL 9 | The default system interpreter | Supported for the lifetime of RHEL 9 |
| RHEL 8 | The `python39` module, beside the default 3.6 | Support ended at the end of November 2025 |
| RHEL 8, newer streams | Python 3.11 and 3.12 | 3.11 was listed until May 2026; 3.12 until the end of RHEL 8 |
| RHEL 8 hosts, containers | RHEL 9 based images (UBI, S2I) | Suggested route to keep a 3.9 workload on a supported 3.9 |

Source: [Python 3.9 reaches end of life: What it means for RHEL users](https://developers.redhat.com/articles/2025/12/04/python-39-reaches-end-life-what-it-means-rhel-users), Red Hat Developer.

So an application on RHEL 9's own Python 3.9 still receives interpreter fixes from Red Hat. What it does not receive is new releases of the libraries it depends on: as frameworks and drivers drop 3.9, their fixes land in versions it cannot install.

## What does Anaconda do with Python 3.9 after end of life?

Anaconda set 31 October 2025 as its end of support date for Python 3.9 and stopped building new 3.9 packages in the main channel of Anaconda Distribution. The `python=3.9` interpreter packages and the existing `py39` builds stay available, so environments you already have keep working, but no new `py39` variants are produced and no further 3.9 security patches will come from Anaconda. Its recommendation is to move to a newer Python, with 3.13 as its pick for the longest window of security updates, and to test the move in a separate conda environment. Source: [Python 3.9 end of life](https://www.anaconda.com/blog/python-3-9-end-of-life), Anaconda.

## Are there still official python:3.9 Docker images?

The tags are still on Docker Hub, but they are no longer rebuilt. The Docker official image repository removed the 3.9 series on 31 October 2025, right after updating it to 3.9.25, so a `python:3.9` or `python:3.9-slim` image you pull today is that final build on its base OS of that date. Sources: the [docker-library/python commit](https://github.com/docker-library/python/commit/59e4abf1fb132d2f7be0b808bdc0b3e616519eeb) that removed it, and the repository's [current version list](https://github.com/docker-library/python).

Two consequences for a 3.9 image: the operating system packages inside it stop getting updates unless you rebuild on a maintained base, and the Python packages you pin stay at whatever last supported 3.9.

## Which path should I take for each platform?

Upgrade when you can, and protect what still runs on 3.9 in the meantime. A practical order:

| You run | First move | While 3.9 stays |
|---------|------------|-----------------|
| RHEL 9 system Python | Nothing urgent for the interpreter; track library support | Run the service under es-python 3.9 in Report mode, then add Raise rules |
| RHEL 8 `python39` module | Move to a supported stream, or to a RHEL 9 based container | Same, on the host or image you move to |
| Conda environment on 3.9 | Create a 3.13 environment beside it and run the tests there | Same, for the service still on 3.9 |
| `python:3.9` Docker image | Rebuild on a maintained `python:3.X` base | Build es-python into the image you ship |

es-python supports Python 3.9, 3.10, 3.11, 3.12, 3.13 and 3.14 on Linux (x86_64 and aarch64) and 64-bit Windows, and its supported platforms include RHEL, Rocky Linux and AlmaLinux 9. Several versions sit side by side on one machine, so `es-python3.9` can run today's service while `es-python3.13` runs the upgraded one. See [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

## How do I protect a 3.9 service while I migrate?

Start it with `es-python` in place of `python`. es-python follows data from requests, files and the environment into SQL, shell commands, file paths, deserializers and outbound requests, in your code and in every library, including the old versions you cannot move yet. In Report mode you see each flow with its stack trace; with a [Raise rule](https://eyalsec.com/docs/rules#mode-raise) the operation is stopped at that line.

```bash
es-python3.9 -m gunicorn app:app
```

For images, [Use es-python in a container](https://eyalsec.com/docs/containers) has the Dockerfile recipe; start from the `python:3.X` image you use and pass the matching Python version. During the move itself, `es-python -m pytest` on the old and the new version shows the flows your tests reach on each.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python 3.9 end of life: staying protected](https://eyalsec.com/docs/python-39-end-of-life-security), [Find exploitable bugs in legacy Python code](https://eyalsec.com/docs/exploitable-bugs-legacy-python) and [Python security agent for Docker](https://eyalsec.com/docs/python-docker-security).
