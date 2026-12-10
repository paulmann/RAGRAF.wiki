# 21 · Interpreter and Dependencies

> **What this page is about.** RAGRAF can be run straight from a checkout —
> `python tools/ragraf.py …` — but the interpreter you call it with has to have the
> dependencies. When it does not, the product used to answer with a bare
> `ConfigError` and nothing else. Since 0.22.1 the entry points check this first.

## The defect that made this page necessary

Measured 2026-12-11, on this machine. The settings panel was started with a full
Python 3.14 that had no project dependencies:

```text
C:\Program Files\Python314\python.exe
```

The panel showed *“failed to check: ConfigError”* for **62 of 70 corpora**, while the
same corpus configs loaded fine through the CLI. The reason was not in the corpora:
`config.load` raised `ConfigError("PyYAML is not installed")` on every one of them,
and the panel put only the **class name** into the answer — so the reason was
invisible.

Why PyYAML and not “all dependencies”: every other dependency degrades honestly and
says so in the answer — no `tree-sitter`, no parsing; no `sqlite-vec`, no vectors; no
`fastembed`, no model; no PyNaCl, `crypto_missing`. Without PyYAML **not a single
corpus config can be read**, so there is nothing to degrade to.

## What happens now (0.22.1)

Every entry point — CLI, MCP server, settings panel — runs the same check as its
first statement:

1. **Check.** `yaml` must be importable by the *current* interpreter.
2. **Re-run.** If it is not, the process re-executes itself under an interpreter that
   has it, in this order:
   * `RAGRAF_PYTHON` (explicit),
   * the `.interpreter` marker — written by RAGRAF itself after a successful run,
   * `<repo>/.venv`,
   * `~/.ragraf/venv`.
   The re-run uses `sys.orig_argv`, so `python -m ragraf.cli` stays `-m`, and `os.execv`
   keeps open files: the MCP stdio channel is not broken and the panel keeps its port.
3. **Refuse.** When there is nothing to re-run with, it prints the reason, the
   interpreter, what is missing and the exact command, then exits with **code 3**.

```text
ragraf: интерпретатор не готов к работе
  интерпретатор: C:\Program Files\Python314\python.exe
  python:        3.14.7
  не хватает:    PyYAML

Поставить зависимости в этот интерпретатор:
  "C:\Program Files\Python314\python.exe" -m pip install -r "…\requirements.txt"
```

Help and `--version` are never blocked: they do not read a config, and losing the only
way to learn the version would be worse than the problem.

| Variable | Effect |
|---|---|
| `RAGRAF_PYTHON` | names the interpreter explicitly; wins over every other candidate |
| `RAGRAF_BOOTSTRAP_REEXEC=1` | set by the re-run itself — prevents a loop |
| `RAGRAF_NO_BOOTSTRAP=1` | disables the check entirely (diagnostics, not work) |

## What to point clients at

The `command` field of an MCP client must name the interpreter that has the
dependencies, not `python` from `PATH`:

```json
{
  "mcpServers": {
    "ragraf": {
      "command": "C:\\path\\to\\RAGRAF\\.venv\\Scripts\\python.exe",
      "args": ["C:\\path\\to\\RAGRAF\\tools\\ragraf-mcp.py", "--agent", "my-harness"]
    }
  }
}
```

One check tells you whether an interpreter is usable:

```text
<interpreter> -c "import yaml"
```

## Where the reason became visible

`check_error` in the panel and in the registry now carries **the type and the text**
(`ConfigError: не установлен PyYAML для …`), and `config.load` names the interpreter
and the install command. The panel no longer needs a manual investigation to say what
went wrong.

## Boundaries

* The check does **not** install anything and does not touch the network — it only
  chooses an interpreter or refuses.
* A dependency that is missing but *optional* (vectors, model, Joern) is still a
  degradation with a named reason, not a refusal.
* An installed package (`pip install ragraf`) has no checkout next to it: the
  `requirements.txt` hint is replaced by the package extra, and the `.interpreter`
  marker is not used.

## Checks

* `tests/test_bootstrap.py` — 27 properties, canaries: `--version` without
  dependencies, `RAGRAF_NO_BOOTSTRAP=1`, no candidates at all, a marker pointing
  nowhere, a console stream without `reconfigure`.
* `docs/02_architecture/INSTALL.md` §1.5 — the rule for installs from git.
* `integrations/HARNESS-INTEGRATION.md` §0 and §9 — the recipe and the refusal table.
