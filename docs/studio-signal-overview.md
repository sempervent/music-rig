# Studio signal and MIDI overview

Readable **overview** diagrams derived from canonical YAML. If a diagram disagrees with a table in [Current routing](current-routing.md) or [MIDI Topology](midi-topology.md), the **rendered tables win** — run `uv run rig render` and fix YAML.

**Clock (CURRENT):** Ableton is MIDI clock **master** (`data/midi.yaml`, Q-014). Port-level Ableton prefs and some clock consumers remain **INTENDED** — see [MIDI clock](midi-clock.md).

## Clean capture + KAOSS (summary)

| Path | Route | Notes |
|---|---|---|
| Clean mixer | Alesis Main Out → TASCAM **1/2** | Stereo board mix |
| miniKORG | miniKORG → PB-B → TASCAM **3/4** | **IN** 3/4 — not the same as OUT 3/4 |
| Cleans | Acoustic / bass / electric → preamps → A/B/Y → TASCAM **5 / 6 / 7** | Non-clean legs to Alesis channels |
| SR-18 | SR-18 MAIN → PB-B → TASCAM **11/12** | |
| KAOSS | TASCAM **OUT 3/4** → KAOSS Replay → TASCAM **IN 15/16** | Former IN 9/10 mapping cleared |

## AUX SEND wet loop (RC-1 looper path)

Source: `diagrams/aux-send-loop.mmd` ← `data/routing.yaml` (`aux_send_loop`).

```mermaid
--8<-- "../diagrams/aux-send-loop.mmd"
```

**No audio from the looper?** → [Trace silence](trace-silence.md).

## MIDI DIN topology

Source: `diagrams/midi-topology.mmd` ← `data/midi.yaml` (physical `connections` only).

```mermaid
--8<-- "../diagrams/midi-topology.mmd"
```

Thru5 **device-level** THRU fanout is CURRENT; individual THRU jack numbers are **not** tracked (Q-015, Stage 27). Controller switch maps are in [Controller mappings](controller-mappings.md), not in this diagram.