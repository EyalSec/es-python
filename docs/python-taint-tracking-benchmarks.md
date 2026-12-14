# How to evaluate a Python taint tracking tool

Also on eyalsec.com: [How to evaluate a Python taint tracking tool](https://eyalsec.com/docs/python-taint-tracking-benchmarks)

es-python is RASP and IAST for Python, made by EyalSec, and its taint tracking follows untrusted data through the running program into SQL, shell commands, file paths, deserializers and outbound connections. If you are choosing a taint tracking or taint analysis tool for Python, the most useful evidence is a test you run yourself on cases you understand. This page explains what a good data-flow benchmark contains, how to run one with es-python, and what to measure.

## What should a Python data-flow benchmark contain?

A benchmark is a set of small programs, each labeled in advance: either outside data reaches a dangerous operation (a positive case) or it does not (a negative case). A good set covers five things.

| Ingredient | What to include | Why it matters |
|------------|-----------------|----------------|
| Sources | Request parameters, headers, bodies, files, environment variables, command-line arguments, standard input, database rows read back | A tool can only follow what it marks as untrusted |
| Sinks | SQL execution, `os.system` and `subprocess`, `eval` and `exec`, `pickle` and unsafe YAML, `open` with a chosen path, outbound URLs, templates | Each sink is a class of attack |
| Sanitizers | Parameterized queries, `shlex.quote`, path normalization with a base-directory check, an allow-list, HTML escaping | Negative cases show whether a tool knows a value was made safe |
| Implicit flows | A value chosen by an `if` on tainted data, a lookup table indexed by input, a loop count | They separate tools that follow only copies of the data from tools that follow influence |
| Frameworks and dynamic code | Django, Flask and FastAPI views, ORMs, decorators, `getattr`, handler dictionaries, callbacks, values stored and read back | Most real Python flows pass through at least one of these |

Positive and negative cases should come in pairs: the same code with and without the sanitizer, so a tool that reports everything and a tool that reports nothing both score as they should.

## Which public benchmarks exist for taint analysis?

Two public projects are useful starting points, and both are worth reading for how they label cases.

- **DataFlowBench** labels every case as a positive or a negative and scores each analyzer against those labels. Its [v0.6.0 release](https://github.com/BrokkAi/dataflowbench/releases/tag/v0.6.0) has 852 frozen cases across thirteen languages, Python included, with challenge templates for callback registration, dispatch tables, reflective calls, closures and recursion. It reports inconclusive and unsupported outcomes separately rather than counting them as clean negatives, which is a good rule for any benchmark.
- **Code Safety** ([github.com/laugiov/code-safety](https://github.com/laugiov/code-safety), also listed on [awesome.ecosyste.ms](https://awesome.ecosyste.ms/projects/github.com%2Flaugiov%2Fcode-safety)) is a deliberately vulnerable Django application, VulnShop, with 16 security cases and ground-truth files that name the source, sink and sanitizer of each flow. It ships configurations for static analyzers and is meant for lab use only.

Both are designed around static analyzers, which read source. A runtime tool needs each case to be run with an input, which is a small change described below.

## How do I run a taint tracking benchmark with es-python?

Turn each labeled case into something that runs with a real input, then run it under es-python.

1. **Give each case an entry point.** Write it as a pytest test, a small script, or a route in a test application.
2. **Deliver the input through a real source.** es-python treats network input and file reads as untrusted from the start. Have the test read its payload from a file, or send it as a real HTTP request to the application running under es-python. For environment variables, command-line arguments or standard input, switch that source on in the Configure window first.
3. **Use a marker payload.** Put a distinctive string in each input, for example `bench-case-17';--`, so every event is easy to match to its case.
4. **Run it.** `es-python -m pytest benchmark/`, or start the application with `es-python -m uvicorn main:app` (or `es-python manage.py runserver`) and drive it from a separate client.
5. **Collect the events.** Export them as SARIF from [Export](https://eyalsec.com/docs/export#sarif), or read them through the API, and match each event to its case by file, line and marker.

The [Run es-python in CI](https://eyalsec.com/docs/ci) script runs the same steps on a CI runner, so the benchmark can run on every change to your own rules.

## What should I measure?

Measure correctness per case, and keep every number tied to the cases behind it.

| Measure | How to count it |
|---------|-----------------|
| Detected positives | Positive cases where the tool reported the flow at the right sink |
| Clean negatives | Negative cases where the tool reported nothing |
| False reports | Negative cases where the tool reported a flow |
| Not decided | Cases the tool could not run, did not support or did not finish; report them separately |
| Evidence quality | Does each report name the source, the value, the sink and the path between them? |
| Exploitability | Does the report say whether the input changed the operation, or only that a flow exists? |
| Effort | Code changes, configuration and rules needed before the first result |

Two habits keep the comparison honest. Read results per category (sources, sinks, sanitizers, implicit flows, frameworks) rather than as one total, because a single score hides where a tool is strong. And publish the case files with any result, so someone else can rerun them.

## What does es-python report for each case?

Each es-python event carries the operation and the full value that reached it, which part came from outside and from which source, the stack trace from the entry point to the operation, and the **Can it be exploited?** answer. A parameterized query never fires, because the statement text the driver sends carries no outside data, and a value encoded before use is marked as such. That makes the evidence column above easy to fill in: every report is a flow that happened on a known input.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python taint analysis tools](https://eyalsec.com/docs/python-taint-analysis-tools), [Taint tracking for Python](https://eyalsec.com/docs/python-taint-tracking) and [Run es-python in CI](https://eyalsec.com/docs/ci).
