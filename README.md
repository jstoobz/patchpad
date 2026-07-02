# patchpad

Self-contained `uv run --script` CLI for exchanging notes between two live
Claude Code sessions running in parallel. No install step beyond `uv` itself.

## Install

Symlink `bin/patchpad` onto `PATH`:

```sh
ln -s "$(pwd)/bin/patchpad" ~/.local/bin/patchpad
```

## Usage

```
patchpad new [--note "purpose"]
patchpad write <slug> "<message>" [--from <label>]
patchpad read <slug> [--tail N]
```

- `new` — creates `./.stoobz/patchpad/<slug>.md` in the current project,
  prints a collision-checked slug.
- `write` — appends a timestamped, tagged entry under a filelock.
- `read` — prints the pad; `--tail N` limits output to the last N entries.

## Files

Pads live at `./.stoobz/patchpad/<slug>.md`, project-scoped and gitignored.

For Claude Code skill behavior, see [`SKILL.md`](SKILL.md).
