# Reconfigure safely

Use this when you want to **change** routing, MIDI, or facts in the repo — not when you only need to play ([Jam now](jam-now.md)) or fix a silent looper ([Trace silence](trace-silence.md)).

## Rules

1. **One change at a time.** The rig is too interconnected for casual knob necromancy ([Troubleshooting log](troubleshooting.md)).
2. **PLAY first, promote later.** Jam without recording is still success ([Capture now](capture-now.md)).
3. **Canonical data lives in `data/*.yaml`.** Generated docs (`uv run rig render`) and `diagrams/*.mmd` must stay in sync — **never** edit generated sections in `docs/current-routing.md`, `docs/midi-topology.md`, etc. by hand.
4. **Do not invent wiring.** If a jack or MIDI socket is not in CURRENT data, label it **UNKNOWN** or answer an [Open question](open-questions.md) via [Human handoff](human-handoff.md).

## Layered workflow

| Layer | Command / doc | What it does |
|---|---|---|
| Session note | `uv run rig session note "…"` | Cheap history after playing |
| Observation | `uv run rig capture` / inbox | Zero-friction “something changed” |
| Proposed fact change | `uv run rig change …` | Records that reality *may* have changed — **does not** edit CURRENT |
| Promotion | `uv run rig current …` | Intentional update to canonical CURRENT |
| HUMAN authority | `uv run rig human review` / accept | Bot-prepared answers into questions, verification, DoD ([Human handoff](human-handoff.md)) |
| Regenerate docs | `uv run rig render` | Refresh markdown and Mermaid from YAML |

## Before you patch cables

1. **Mute / lower monitors** — same as [Known-good ops](known-good-ops.md) shutdown discipline.
2. **Stop RC-1** and wet sends if working on the AUX path.
3. **Write down one intended change** (e.g. “move KAOSS return” — only if you are reconciling a HUMAN correction already in routing notes).
4. After physical work: **`rig change`** or question/answer flow → **`rig current`** when you mean to keep it → **`rig render`** → **`rig --am-bot render --check`** in CI terms.

## Wishlist vs TODO vs CURRENT

| Store | Meaning |
|---|---|
| [Wishlist](wishlist.md) | Speculative gear — not commitments |
| [Todo](todo.md) | Accepted work with definition of done |
| CURRENT in YAML | What the docs and CLI treat as physical truth today |

Do not promote wishlist items into CURRENT without an accepted TODO and verification.

## When the bot may help

- Prepare HUMAN proposals: `uv run rig --am-bot human prepare …`
- Reconcile questions after you answer: see [Reconciliation](reconciliation.md)

**HUMAN only:** `uv run rig human accept …` (the bot cannot accept on your behalf).

## After reconfiguration

1. Run the short wet/dry checks in [Known-good ops](known-good-ops.md) (smoke steps B–E as needed).
2. If something fails during play, use [Trace silence](trace-silence.md) or [Live recovery](live-recovery.md) before moving more cables.