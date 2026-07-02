# patchpad

A deliberate, human-triggered dead-drop between two live Claude Code sessions
running in parallel — separate terminals, same or related work, trading
curated notes while both stay open.

Not a relay baton. [session-kit](https://github.com/jstoobz/session-kit)'s
`/relay` + `/pickup` hand a baton across *time* — one session ends, the next
resumes it. `patchpad` is for two sessions open at the *same* time. Different
axis of concern, kept standalone on purpose.

Nothing here auto-delivers or auto-polls. Each write is explicit; a human
still decides when to say "check the pad" in the other window. That's
deliberate — the value is the curation step, not something to engineer away.

## Usage

Self-contained `uv run --script` CLI — no install step beyond `uv` itself.

```
patchpad new [--note "purpose"]
patchpad write <slug> "<message>" [--from <label>]
patchpad read <slug> [--tail N]
```

- `new` creates `./.stoobz/patchpad/<slug>.md` in the current project and
  prints a short, collision-checked slug — hand that to the other session.
- `write` appends a timestamped, tagged entry under a filelock, safe for two
  sessions writing around the same moment.
- `read` prints the pad; `--tail N` shows just the last N entries once it
  gets long.

## Install

Symlink `bin/patchpad` onto `PATH`:

```sh
ln -s "$(pwd)/bin/patchpad" ~/.local/bin/patchpad
```

As a Claude Code skill, see [`SKILL.md`](SKILL.md).

## Design notes

Pads are project-scoped (`./.stoobz/patchpad/`), gitignored session artifacts
— not committed history, not a cross-project mailbox. Born out of manually
copy-pasting between two Claude sessions cross-analyzing the same problem
from different angles; automating away the "check the pad" step was
considered and explicitly rejected — see `SKILL.md`'s Rules section.
