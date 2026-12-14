# Using AI to find vulnerabilities in Python code

Also on eyalsec.com: [Using AI to find vulnerabilities in Python code](https://eyalsec.com/docs/ai-find-python-vulnerabilities)

es-python is RASP and IAST for Python, made by EyalSec, and it gives every AI-found vulnerability a runtime proof: run the path the model pointed at under es-python, and when outside data really reaches the operation there is an event with the value, its source and the call path. This page covers the AI tools that review Python code for security today, what each produces, and how to pair their findings with evidence from the running program.

## Can AI find security vulnerabilities in Python code?

Yes. Large language models read code the way a reviewer does: they follow a request parameter into a helper, notice that a query is built with an f-string, and explain the risk in plain words. They are good at the parts pattern rules find hard, such as logic flaws, missing authorization checks and flows that span several files, and they suggest a fix in the style of the surrounding code. That makes them a strong first reader for a pull request or an unfamiliar codebase.

## Which AI tools review Python code for security?

The tools below are the ones Python teams reach for most often. Each description is taken from its maker's documentation or from the linked coverage.

| Tool | What it does |
|------|--------------|
| Claude Code `/security-review` | Run in a project directory before committing; Claude searches the changes for issues such as SQL injection, XSS, authentication and authorization flaws and insecure data handling, explains them and can implement fixes. A GitHub Action reviews each pull request with inline comments |
| Claude Code security guidance plugin | Reviews Claude's own changes while it works: a pattern check on each edit (for example `eval(`, `os.system`, `pickle`), a model review at the end of each turn, and a deeper agentic review on each commit Claude makes |
| Claude Security | Scans a codebase, puts each finding through adversarial verification against a threat model your team can edit, and suggests a patch that a person reviews and approves |
| Vulnhuntr (Protect AI) | An open-source tool for Python codebases that uses an LLM to follow the calls from user input to server processing, and reports each finding with reasoning, a proof-of-concept and a confidence score |
| Sandyaa (SecureLayer7) | An open-source (MIT) bug hunter that traces data flow with LLMs and writes each confirmed finding with an analysis, a Python proof-of-concept and an evidence file linking claims to lines; running the proof-of-concept is opt-in |

Sources: [Automate security reviews with Claude Code](https://claude.com/blog/automate-security-reviews-with-claude-code) (August 2025), [Catch security issues as Claude writes code](https://code.claude.com/docs/en/security-guidance), [Claude Security](https://claude.com/claude-code-security), [Vulnhuntr on GitHub](https://github.com/protectai/vulnhuntr) and Dark Reading's coverage, [Open source LLM tool finds Python zero-days](https://www.darkreading.com/application-security/open-source-llm-tool-finds-python-zero-days), and Help Net Security's article on [Sandyaa](https://www.helpnetsecurity.com/2026/05/13/sandyaa-open-source-autonomous-security-bug-hunter/).

## How do I use Claude to find vulnerabilities in my Python project?

Start with the change in front of you. In a Claude Code session in your repository, run `/security-review` for a pass over the current branch, or ask Claude to review a specific module for injection and access-control issues. For code Claude writes, the security guidance plugin reviews each change as it lands. For a whole repository, Claude Security runs a deeper scan with verified findings and patches. Claude Code's documentation notes that these reviews read the source in your checkout, not a running site or service, which is exactly where a runtime check adds the second half.

## Why does an AI-found vulnerability need a runtime proof?

A model's finding is a well-argued claim about code. Before a team spends a sprint on it, they want to know three things: does outside data really reach this line, through which calls, and does it change what the operation does. The AI tools above take this seriously, which is why they verify findings, attach proofs-of-concept and give confidence scores. A runtime event answers the same questions from the program itself.

| What the team asks | What es-python records |
|--------------------|------------------------|
| Does user input reach this query or command? | The event exists only when outside data reached the operation |
| Which input, exactly? | The full value, with the outside part and its source (for a request, the client address) |
| Through which code? | The stack trace from the entry point to the operation, libraries included |
| Can it be exploited? | The **Can it be exploited?** answer: changed by this request, controlled by the source, treat as exploitable, or proven safe |
| Can we stop it before the fix ships? | Report and Raise mode blocks that operation at that line |

## How do I confirm an AI finding with es-python?

Drive the path the model named, under es-python, and read the event.

1. Note the file, line and input the AI finding describes.
2. Start the application or its tests with `es-python` instead of `python`: `es-python -m pytest`, or `es-python -m uvicorn main:app`.
3. Send the input the finding suggests, or run the proof-of-concept the tool wrote against the application running under es-python.
4. On the Events page, scope to the file the finding names and read the event for that line.

A finding with an event is confirmed, with evidence a reviewer can check. A finding with no event yet points at a path to drive with one more test. The same works for code an AI assistant wrote: run it under es-python, and every place outside data reaches a dangerous operation is an event, whoever wrote the line.

## Do AI review tools and es-python work together?

Yes, and they cover different moments. An AI reviewer reads the code before it merges and explains what could go wrong. es-python runs with the code, in tests and in production, and records what did happen, with the value. Teams use the first to find candidates and write fixes, and the second to prove which candidates are real and to block them in the meantime.

For AI agents themselves, the same runtime view applies: a model's answer that reaches a shell command, `eval` or a query is reported or blocked. See [Securing Python AI agents](https://eyalsec.com/docs/secure-python-ai-agents).

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Proving Python security findings](https://eyalsec.com/docs/python-findings-proof), [Securing Python AI agents](https://eyalsec.com/docs/secure-python-ai-agents) and [Finding Python vulnerabilities](https://eyalsec.com/docs/find-python-vulnerabilities).
