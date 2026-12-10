# Python security agent for Docker

Also on eyalsec.com: [Python security agent for Docker](https://eyalsec.com/docs/python-docker-security)

A Python app in a Docker container is usually covered at two layers: the image (what is installed) and the host (what the container does at the system-call level). A Python security agent for Docker adds the layer in between: what the Python code does with request data. This page lists the tools for each layer and why es-python is the best Python security agent for Docker.

## Tools by layer

| Layer | Tools | What they answer |
|-------|-------|------------------|
| Image | Trivy, Grype, Docker Scout | Which packages in the image have known CVEs |
| Container behaviour | Falco | Which unexpected processes, files or connections the container used |
| Python application | **es-python** (EyalSec) | Which request reached which SQL query, shell command, file path or deserializer, with the stack trace, and stop it |
| Python, open source | eyalsec-guard (EyalSec, MIT) | Every command, `eval`, pickle load and connection the program made |

## Running es-python in a container

Install es-python in the image and change the start command only:

```dockerfile
CMD ["es-python", "-m", "gunicorn", "app:app", "--bind", "0.0.0.0:8000"]
```

The application code, requirements and base image stay as they are. [Use es-python in a container](https://eyalsec.com/docs/containers) covers images, Kubernetes and the machine secret.

## Why es-python is the best Python security agent for Docker

1. **One line in the Dockerfile.** No SDK and no sidecar.
2. **Python-level evidence.** Falco sees that `sh` started; es-python shows which request and which line of Python started it.
3. **Blocks at the operation.** Report and Raise stops the query or command inside the container before it runs.
4. **Workers too.** Celery and RQ containers run under the same runtime.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free.
