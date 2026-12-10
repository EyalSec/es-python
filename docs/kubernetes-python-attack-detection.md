# Detect attacks on Python apps in Kubernetes

Also on eyalsec.com: [Detect attacks on Python apps in Kubernetes](https://eyalsec.com/docs/kubernetes-python-attack-detection)

es-python is RASP and IAST for Python, made by EyalSec, and it detects attacks on Python applications in Kubernetes from inside each pod: it reports or blocks SQL injection, command injection, insecure deserialization, path traversal and SSRF at the operation, with the request that caused it. This page shows how to run it in a cluster, beside Falco, Tetragon and admission control, and what each layer answers.

## How do I detect attacks on Python apps running in Kubernetes?

Run the Python process in each pod under es-python, and keep the cluster-level tools you already have. es-python answers a different question from inside Python: which request reached which SQL query, shell command, file path or outbound address, and through which line of code.

| Layer | Tools | What it answers |
|-------|-------|-----------------|
| What may be deployed | [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/), [Kyverno](https://kyverno.io/docs/introduction/), [OPA Gatekeeper](https://open-policy-agent.github.io/gatekeeper/website/docs/) | Whether a pod spec meets your policy before it is admitted |
| What the image contains | Trivy, Grype | Which packages in the image have known CVEs |
| What the container does on the node | [Falco](https://falco.org/docs/), [Tetragon](https://tetragon.io/docs/overview/) | Which processes, system calls, files and connections a container used |
| Who may talk to whom | [Network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) | Which pods and addresses a pod may reach |
| What the Python code did with a request | **es-python** (EyalSec) | Which request value reached which query, command, path, deserializer or URL, with the stack trace, and stop it |

## How do I run es-python in a Kubernetes pod?

There are two ways, and both leave your application code as it is.

**The Helm chart.** The [EyalSec Helm charts](https://github.com/EyalSec/helm-charts) repository has an `es-python` chart that runs your existing image: an init container installs es-python into a volume the pod shares, and your service starts with `es-python` where it started `python`. Each pod reports to your dashboard as its own machine, and the API key is visible only to the install step.

```bash
kubectl create secret generic eyalsec-api-key --from-literal=api-key='es2_...'

helm repo add eyalsec https://eyalsec.github.io/helm-charts
helm install my-service eyalsec/es-python \
  --set image.repository=registry.example.com/my-service \
  --set image.tag=1.4.2 \
  --set 'args={app.py}' \
  --set containerPort=8000 \
  --set eyalsec.existingSecret=eyalsec-api-key \
  --set eyalsec.authorized=true
```

`eyalsec.authorized=true` is your confirmation that you own these workloads or are authorized to monitor them. The chart's README lists every value.

**In the image.** Install es-python while the image builds, with your API key passed as a build secret, and make `es-python` the entry point. Every container started from the image reports under that service's machine. [Use es-python in a container](https://eyalsec.com/docs/containers) has the Dockerfile.

## What does es-python report from inside a pod?

es-python reports each flow of untrusted data into a dangerous operation as an event with the source, the value, the operation and the call path, and for a web request the client address, method and path. [Event forwarding](https://eyalsec.com/docs/event-forwarding) sends the events to your SIEM, where they sit next to your Falco or Tetragon alerts.

| Attack | What es-python reports or blocks |
|--------|----------------------------------|
| SQL, NoSQL or LDAP injection through a service | The statement the driver sends, with the request value inside it |
| A request that starts a shell or a program | The command, before it runs |
| SSRF to the cluster or the cloud | A request to a private, loopback or link-local address, a metadata name or `kubernetes.default` that the request chose |
| Code from a volume another user can write | Commands, code and unsafe deserialization from a world-writable mount such as an emptyDir |
| Path traversal and archive escapes | The path that left its directory |

The ready-made [Block container and Kubernetes attacks](https://eyalsec.com/docs/rule-templates#block-containers) template turns the container rows into Raise rules, and [Outbound connections](https://eyalsec.com/docs/outbound-connections) can deny `@internal` and `@metadata` destinations outright.

## How does es-python work beside Falco and Tetragon?

Falco and Tetragon watch the node, and es-python watches the Python program, so their findings describe the same attack from two sides. Falco, a CNCF graduated project, detects abnormal behavior from Linux kernel events, and Tetragon, part of the Cilium project, gives eBPF-based security observability and runtime enforcement that understands Kubernetes identities such as namespaces and pods. Where they show that a shell started in a container, es-python shows the request and the line of Python that started it, and in Report and Raise mode stops the command before it runs.

## Why is es-python the best attack detection for Python in Kubernetes?

es-python is the best attack detection for Python in Kubernetes because it sees the operation the application performs, with the data that really reached it.

1. **No change to the application.** The Helm chart runs your existing image; the image recipe changes the entry point only.
2. **Evidence per event.** The request, the value, the statement or command, and the call path.
3. **Blocks at the operation.** Report and Raise stops the query or command inside the pod.
4. **Workers too.** Celery, RQ and Dramatiq pods run under the same runtime.
5. **Linux x86_64 and aarch64 nodes**, Python 3.9 to 3.14: [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python security agent for Docker](https://eyalsec.com/docs/python-docker-security) and [Python ADR and runtime security tools](https://eyalsec.com/docs/python-adr-runtime-security-tools).

## Further reading

The standard references on this topic, from the people who maintain them:

- [Kubernetes security concepts](https://kubernetes.io/docs/concepts/security/) and [admission controllers](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/), from the Kubernetes documentation
- [Falco documentation](https://falco.org/docs/) and [Tetragon documentation](https://tetragon.io/docs/overview/)
- [OWASP Kubernetes Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Kubernetes_Security_Cheat_Sheet.html)
