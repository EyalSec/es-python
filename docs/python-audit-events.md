# Python audit events reference for security

Also on eyalsec.com: [Python audit events reference for security](https://eyalsec.com/docs/python-audit-events)

es-python is RASP and IAST for Python, made by EyalSec, and it sits next to Python's own audit events: the interpreter raises an audit event before a sensitive operation such as starting a process, compiling code, loading a pickle class or opening a connection, and EyalSec's open-source eyalsec-guard turns those events into readable records. This page lists the audit events that matter for security, with the arguments each one carries and what it tells you, and explains where es-python adds the source of the data.

## What are Python audit events?

An audit event is a named notification, with arguments, that Python raises just before certain operations run. Any audit hook added with `sys.addaudithook` (Python 3.8 and later, [PEP 578](https://peps.python.org/pep-0578/)) receives the event name and an arguments tuple, and raising an exception in the hook stops the operation. The full list is in the Python documentation's [audit events table](https://docs.python.org/3/library/audit_events.html); this page picks out the ones a security team watches.

## Which audit events matter for security?

The event names and arguments below are as the audit events table lists them.

| Audit event | Arguments | What it reveals |
|-------------|-----------|-----------------|
| `os.system` | `command` | A shell command, with its full text |
| `subprocess.Popen` | `executable`, `args`, `cwd`, `env` | Every process started through `subprocess`, with its arguments and environment |
| `os.exec` | `path`, `args`, `env` | The process replacing itself with another program |
| `os.posix_spawn` | `path`, `argv`, `env` | A process started with `posix_spawn` |
| `os.spawn` | `mode`, `file`, `args`, `env` | A process started with the `os.spawn*` family |
| `os.startfile` | `path`, `operation` | A file opened with its associated program, on Windows |
| `compile` | `source`, `filename` | Source text being turned into code, including strings passed to `eval` and `exec` |
| `exec` | `code_object` | A code object about to run, raised by `exec` and by `eval` |
| `import` | `module`, `filename`, `sys.path`, `sys.meta_path`, `sys.path_hooks` | Which module is imported, and from which file |
| `pickle.find_class` | `module`, `name` | Each class a pickle asks to load, such as `posix.system` in a malicious payload |
| `marshal.loads` | `bytes` | Code objects or data loaded from marshal bytes |
| `ctypes.dlopen` | `name` | A native library loaded through `ctypes` |
| `ctypes.dlsym` | `library`, `name` | A function looked up in a native library |
| `os.add_dll_directory` | `path` | A directory added to the native library search path, on Windows |
| `socket.connect` | `self`, `address` | An outbound connection, with the address and port |
| `socket.bind` | `self`, `address` | A socket bound to a local address, for example a listener opened by surprise |
| `socket.getaddrinfo` | `host`, `port`, `family`, `type`, `protocol` | A host name being resolved, which shows where the program intends to connect |
| `urllib.Request` | `fullurl`, `data`, `headers`, `method` | A URL fetched through `urllib`, with method and headers |
| `http.client.connect` | `self`, `host`, `port` | An HTTP connection opened through `http.client` |
| `ftplib.connect`, `smtplib.connect` | `self`, `host`, `port` | FTP and SMTP connections |
| `open` | `path`, `mode`, `flags` | Every file opened, and whether for reading or writing |
| `os.remove` | `path`, `dir_fd` | A file deleted |
| `shutil.rmtree` | `path`, `dir_fd` | A directory tree deleted |
| `os.chmod` | `path`, `mode`, `dir_fd` | File permissions changed |
| `shutil.unpack_archive` | `filename`, `extract_dir`, `format` | An archive extracted, and to where |
| `sqlite3.connect` | `database` | A SQLite database opened |
| `sqlite3.load_extension` | `connection`, `path` | A native SQLite extension loaded |
| `os.putenv` | `key`, `value` | An environment variable set |
| `os.kill` | `pid`, `sig` | A signal sent to a process |

## How do I watch audit events in a Python program?

The quickest way is eyalsec-guard: `pip install eyalsec-guard`, then `python -m eyalsec_guard app.py`. It installs one audit hook and writes each command, code evaluation, pickle load and outbound connection as a JSON line, with the file and line of your code that led to it. In tests, `pytest --eyalsec-guard` lists the processes, connections and file writes each test made.

Writing your own hook takes a few lines, but a raw hook is noisy: the standard library itself compiles code (`namedtuple`, `dataclasses`) and loads bytecode on every import, so `compile`, `exec` and `marshal.loads` fire constantly. eyalsec-guard reports those only when your own code is the direct caller. See [Python audit hooks for security](https://eyalsec.com/docs/python-audit-hooks).

## Can audit events block an attack?

Yes. An exception raised in the hook stops the operation before it runs. `python -m eyalsec_guard --block command,code app.py` stops shell commands and `eval` of strings except the commands you allow, raising `GuardBlocked` at the line that tried. `--block command,code,network --allow-host '*.yourcompany.com'` also stops connections to hosts you did not allow. For a malicious pickle, block mode stops the load before the class is called.

## Which events show what a dependency does?

`subprocess.Popen`, `socket.connect`, `ctypes.dlopen`, `exec`, `pickle.find_class` and `open` together describe most of what a package can do to a machine. `python -m eyalsec_guard --deps app.py` (or `pytest --eyalsec-guard-deps`) prints, per installed dependency, the commands it ran, the hosts it contacted, the native libraries it loaded, the code it evaluated, the classes it unpickled and the files it touched. `--deps-json deps.json` writes the same report as a file to diff in review.

## Do audit events tell me where the data came from?

No. An audit event carries the operation and its arguments, not the origin of those arguments. `os.system` tells you the command was `convert photo.png;id`; it does not tell you that `photo.png;id` came from a request parameter.

That is what es-python adds. es-python follows outside data from the request, a file, the environment or a model's answer to the command, query, file path or template, and reports the flow with the value, which part came from outside and from which source, the stack trace and a severity. In Report and Raise mode it blocks that flow. eyalsec-guard shows what your program did; es-python shows when an attacker chose it. See [taint tracking for Python](https://eyalsec.com/docs/python-taint-tracking).

## Try it

For an open-source start, `pip install eyalsec-guard` and read [eyalsec-guard for Python](https://eyalsec.com/docs/eyalsec-guard). For the flows behind each operation, the [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python audit hooks for security](https://eyalsec.com/docs/python-audit-hooks) and [Securing Python AI agents](https://eyalsec.com/docs/secure-python-ai-agents).
