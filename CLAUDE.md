# Render Selected Nodes

Autodesk Flame 2025+ Batch plugin (Python 3.11). It bypasses every Render and
Write File node that is not selected, renders, then restores each node's
bypass state. It follows the conventions of `../continue-folder/` (see the
`flame-script-refactor` skill).

## Running things

- Tests: `.venv/bin/python -m pytest -q` (`python` is not on PATH).
- Lint: `ruff check .` (ruff is installed globally, not in `.venv`).
- `flame` only imports inside Flame, so `render_selected_nodes.py` cannot be
  imported or run here. There is no model module, so `tests/test_version.py`
  is the only test; say so when a change touches anything it doesn't cover.
- `TODO.md` lists open questions to decide or test in Flame.

## Layout

`render_selected_nodes.py` is a single file: the entry function
`process_selection`, its helpers, the Flame menu hook, and the `TITLE` /
`VERSION_INFO` constants. It has no window, so it copies nothing from
pyflame-lib-knhn.

## Conventions

- Style is set in `pyproject.toml`: single quotes, Google docstrings, code
  lines <= 88, docstring lines <= 79.

## Leave as is

- The `render_selected_nodes.py` module docstring is a fixed Flame script
  header and fails D205/D212/D415 (silenced with `noqa`). Don't reformat it.
  `Written by:` is spelled that way on purpose; the Logik Portal looks for
  the exact text.
- The version appears in that header, in `VERSION_INFO` and in
  `pyproject.toml`. Bump all three together, along with `Update Date`.
  `tests/test_version.py` checks they match.
- `scope_selection_batch` returns False for an empty selection, because
  Batch shows the menu when right-clicking empty space.
