# 48 · Ensure Entry Config — `ensure <directory>` never fails on a broken registry entry

> Ready after **0.32.0** (idea `ensure-dir-config-error`). Modules
> `src/ragraf/ensure.py`, `src/ragraf/catalog.py`, `src/ragraf/cli.py`; checks
> `tests/test_ensure_entry_config.py` (21 properties) and
> `tests/test_ensure.py` (29/29).

## Why

In the MD.Viewer.Windows A/B run (23.12.2026) the first step of the skill
instruction — `ragraf.py ensure <directory>` — failed twice with
`ConfigError: … каталог, а не файл конфигурации` (00:58:03 and 00:58:17); the
run fell back to `index -p config/md.viewer.windows.yaml`. `ensure` loaded
`load_config(entry.config)`, where the registry entry had a directory (the
project root) instead of a YAML. Such entries appeared when
`Catalog.register` received a directory or an empty string (`Path("").resolve()`
is the current directory) — one path was `cmd_register`, which passed the raw
`-p` argument even when `main` had resolved a directory to its config for
`load_config`.

## Rule

- `ensure` never passes a directory to `load_config`.
  `ensure._entry_config_path(entry, root)` returns the entry's file if it is
  a file; otherwise it looks in `paths.config_dir()` by root name, category
  and project name (`<name>.yaml`, `<slug>.yaml`) and accepts a candidate
  only when `load_config(candidate)` succeeds and its `root` equals the
  entry's root.
- A repaired entry is written back (`catalog.register(category, cfg,
  config_path)`), named in `notes` («запись реестра починена: config = …
  (было: …)»), and `outcome.config` is the real YAML.
- No suitable YAML → `status="error"`, reason names the broken value
  («запись реестра битая: config = '…' (каталог, а не файл конфигурации;
  пусто; файла нет); корпус …; подходящий YAML не найден (проверено: …);
  Укажите конфиг явно: python tools/ragraf.py -p config/<имя>.yaml
  register»). `ensure` never raises out.
- `Catalog.register` writes only an existing **file** into `config`; a
  directory, an empty string or a missing path is not written (the previous
  file is kept, else the field stays empty). `cmd_register` passes
  `cfg.config_path or args.project` — the actually loaded YAML.

## Measured (24.12.2026)

`tests/test_ensure_entry_config.py` 21/21 (isolated registry and configs):
new directory → `created` with a YAML file; broken entry (directory in the
registry) with an existing YAML → `actual`, note «запись реестра починена»,
`outcome.config` and the registry entry back to the file; broken entry with
no matching YAML → `status="error"` naming «битая» and «каталог, а не файл
конфигурации» and hinting `register`; `catalog.register` with a directory or
an empty string stores `""`, with a YAML stores the file; CLI
`ragraf.py -p <directory> register --category …` → exit 0, registry gets the
YAML. `tests/test_ensure.py` 29/29 (section 6a: broken entry healed, note,
registry and `outcome.config` back to file; `register` with a directory does
not store a directory).

Limits: the YAML search by name checks root, category and project names only
in `paths.config_dir()`; arbitrary file names are not scanned — a broken
entry without such a candidate fails with the named error; entries created
before this fix are healed by the next `ensure <directory>` or a new
`register -p <yaml>`.
