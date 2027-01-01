---
tags:
  - no audio from looper
  - looper troubleshooting
  - RC-1 silent
  - trace silence
---

# Trace silence — no audio from looper (BOSS RC-1)

**Search terms:** no audio from looper · RC-1 silent · AUX SEND wet loop dead · looper not heard

You expected sound from the **BOSS RC-1** on the **Alesis AUX SEND** wet path but hear nothing in headphones, monitors, or Ableton. Work through this tree **one branch at a time** (same discipline as the [Troubleshooting log](troubleshooting.md)).

**Canonical path (CURRENT):** `aux_send_loop` in `data/routing.yaml` — Alesis AUX SEND → RC-1 → Cry Baby → JOYO → DIRTY or SPACE → BOSS CH-1 → **Alesis Return 1 and 2**. Full jack detail: [Current routing](current-routing.md) and [Pedal chains](pedal-chains.md).

This guide does **not** cover Ableton-internal loopers, FCB bank **01** (looper MIDI — map still partial), or gear that is owned but not in the active chain.

## Phone checklist (top causes)

| # | Check | Pass if | If fail |
|---|---|---|---|
| 1 | **Dry source** | Instrument or mixer channel is audible on a **clean** path (TASCAM 5/6/7 or mixer) or in the room | Fix instrument/preamp/A/B/Y **before** debugging the looper |
| 2 | **AUX send** | That mixer channel’s **AUX** send is up; bus/master send not muted | Turn up send; confirm you’re on a channel that feeds AUX (bass, acoustic, kazoo, Privia per [Current routing](current-routing.md)) |
| 3 | **RC-1 state** | RC-1 powered; a loop **recorded**; **PLAY** engaged; pedal volume reasonable; not left in stop/clear | Record a short loop on the footswitch; confirm LED/state |
| 4 | **JOYO path** | JOYO on intended **A (DIRTY)** or **B (SPACE)** leg, not wrong bypass | See `rig path show dirty` / `rig path show space`; [Pedal chains](pedal-chains.md) |
| 5 | **Return bus** | **Alesis Return 1/2** level up; return channel(s) not muted; CH-1 stereo out connected to return | Known-good wet check: [Known-good ops](known-good-ops.md) smoke step D |
| 6 | **Wrong path** | You are **not** debugging **KAOSS** (separate route: **TASCAM OUT 3/4 → KAOSS → TASCAM IN 15/16**) | Use KAOSS channels/tracks, not AUX/RC-1 |

If all pass and still silent: note what you tried (`uv run rig session note "…"`) and see [Live recovery](live-recovery.md) for stopping a bad loop without rewiring.

## Decision tree

```mermaid
flowchart TD
  start(["No audio from looper / RC-1"])
  start --> dry{"Dry source heard on clean path or mixer?"}
  dry -->|No| fixsrc["Fix instrument preamp cable A/B/Y first"]
  dry -->|Yes| aux{"AUX send up on that channel?"}
  aux -->|No| fixaux["Raise channel AUX and send master"]
  aux -->|Yes| rc1{"RC-1 power loop playing volume OK?"}
  rc1 -->|No| fixrc1["Record loop engage PLAY check PSU"]
  rc1 -->|Yes| joyo{"JOYO on intended A or B leg?"}
  joyo -->|No| fixjoyo["DIRTY vs SPACE see pedal chains"]
  joyo -->|Yes| ret{"Alesis Return 1/2 up unmuted?"}
  ret -->|No| fixret["Raise return check CH-1 to return"]
  ret -->|Yes| kaoss{"Expecting KAOSS not RC-1?"}
  kaoss -->|Yes| kpath["Use TASCAM OUT 3/4 to IN 15/16 path"]
  kaoss -->|No| note["One change at a time session note if still dead"]
```

## Related recovery

| Situation | Move |
|---|---|
| Bad loop / garbage phrase | [Live recovery — Bad RC-1 loop](live-recovery.md) |
| Wet runaway / feedback | Mute AUX send or RC-1 stop → [Live recovery](live-recovery.md) |
| Changing wiring | [Reconfigure safely](reconfigure-safely.md) — do not edit generated docs by hand |

## Evidence

Branches above mirror **CURRENT** routing only. ProRMP on AUX SEND was too quiet — **not** the default AUX device ([Troubleshooting log](troubleshooting.md)). Thru5 socket numbers and FCB bank **01** looper MIDI remain partially **UNKNOWN** / **INTENDED** — do not invent connections.