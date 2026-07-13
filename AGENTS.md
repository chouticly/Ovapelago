# AGENTS.md

## Cursor Cloud specific instructions

Archipelago is a Python multiworld randomizer framework (~90 game "worlds") plus a Flask
website. It is a pip / `requirements.txt` project (no venv is used in this environment).
See `docs/running from source.md` and `docs/tests.md` for the canonical developer docs.

### Environment layout
- The interpreter is the system **`python3` (3.12)**; there is no `python` alias — always use `python3`.
- Dependencies are installed to the **user site** (`~/.local`). The startup update script runs
  `pip3 install -r ci-requirements.txt` and `python3 ModuleUpdate.py --yes --force --append WebHostLib/requirements.txt`
  (the same steps CI uses), so you do not need to reinstall them.
- Console entry points (`pytest`, `ruff`, `flake8`) land in `~/.local/bin`. If it is not on `PATH`,
  either `export PATH="$HOME/.local/bin:$PATH"` or invoke via `python3 -m <tool>`.
- `host.yaml` is created by `python3 Launcher.py --update_settings` and is required by some tests.

### Non-obvious gotchas
- The `_speedups not available ... Python.h: No such file` warning at startup is **expected and harmless** —
  the pure-Python fallback is used. Compiling the optional Cython speedups needs a C compiler + Python
  headers (`python3-dev`); it is not required to run or test anything.
- The GUI entry-point scripts (`Generate.py`, `Launcher.py`, `WebHost.py` help, clients, etc.) print
  **"Press enter to close." and block on stdin** when run in a terminal. Run them non-interactively by
  piping input, e.g. `echo "" | python3 Generate.py ...` or `python3 Generate.py ... < /dev/null`.
- Lint tools (`ruff`, `flake8`, `mypy`) are **dev-only and not pinned** in the repo requirements; `pip3 install`
  them if missing. `ruff.toml` holds the ruff config, but the repo does **not** enforce ruff across the whole
  tree — running `ruff check .` reports thousands of pre-existing findings. CI (`.github/workflows/`) only lints
  **modified** files with flake8/mypy. The blocking gate is the flake8 syntax check:
  `flake8 --count --select=E9,F63,F7,F82 --ignore F824 .` (passes clean).

### Running the pieces (dev mode)
- **Tests:** `python3 -m pytest -n auto` (`testpaths = test/`, `worlds/`). The full suite across all worlds is
  very large; scope it, e.g. `python3 -m pytest test/general -n auto` or a single world's `test` dir.
- **CLI multiworld loop:** put player YAMLs in `Players/` (generate templates with
  `python3 -c "from Options import generate_yaml_templates; generate_yaml_templates('Players/Templates', False)"`),
  then `python3 Generate.py` → archive lands in `output/*.zip` (contains the `.archipelago` multidata) →
  host with `python3 MultiServer.py <path>.archipelago` (default port 38281) → connect a text client with
  `python3 CommonClient.py --nogui --connect localhost:38281 --name <SlotName>`.
- **WebHost (website):** the default `PORT` is 80 (needs root). Set `PORT` in a `config.yaml` in the repo root
  (gitignored), e.g. `PORT: 8080`, then run `python3 WebHost.py`. It defaults to SQLite (`ap.db3`, auto-created)
  with `SELFHOST`/`SELFGEN`/`SELFLAUNCH` on, so uploading YAMLs on `/generate` rolls a seed and can host a room
  with no external DB. Startup spawns worker processes and generates static assets, so give it ~1 minute.
