# Music Rig

Living map for the studio: instruments, mixer, interface, pedals, loopers, patchbays, MIDI, Ableton tracks, and known failure modes.

Design goal: **controllable chaos** — clean captures always available, wet loops on demand, KAOSS on its own path, and enough documentation that future changes do not become a copper snake nest.

## Studio ops (phone-first)

Use these while standing at the desk:

<div class="grid cards" markdown>

-   :material-guitar-electric:{ .lg .middle } **Jam now**

    ---

    ~30 minutes — play, don’t administer

    [:octicons-arrow-right-24: Start jam](jam-now.md)

-   :material-record-circle:{ .lg .middle } **Capture now**

    ---

    Optional Scratch (OBS) or Multitrack (Ableton)

    [:octicons-arrow-right-24: Record](capture-now.md)

-   :material-volume-off:{ .lg .middle } **Trace silence**

    ---

    **No audio from looper** — RC-1 / AUX SEND fault tree

    [:octicons-arrow-right-24: Troubleshoot looper](trace-silence.md)

-   :material-shield-check:{ .lg .middle } **Reconfigure safely**

    ---

    Change cables or CURRENT without corrupting canonical data

    [:octicons-arrow-right-24: Safe changes](reconfigure-safely.md)

</div>

## Signal and MIDI at a glance

[Studio signal overview](studio-signal-overview.md) — Mermaid diagrams generated from `data/routing.yaml` and `data/midi.yaml` (same sources as [Current routing](current-routing.md) and [MIDI Topology](midi-topology.md)).

## Core principles

1. **Always preserve clean signals where possible.**  
   The TASCAM gets clean mixer, miniKORG, acoustic, bass, electric guitar, KAOSS, and SR-18 channels separately where assigned.

2. **Treat the AUX SEND as the creative wet loop.**  
   Instruments can be sent into the RC-1 (then wah / JOYO pedal chains) and stereo return without destroying the clean path.

3. **Keep KAOSS Replay as its own captured instrument.**  
   TASCAM OUT 3/4 feeds KAOSS Replay; KAOSS returns to TASCAM IN 15/16 (not the old 9/10 mapping).

4. **Keep patchbay facts separate from high-level routing.**  
   See [Patchbays](patchbays.md). Owned gear is not automatically in the current chain.

5. **Document every weird failure.**  
   The rig is complicated enough that solved problems need a tombstone — [Troubleshooting](troubleshooting.md) and [Trace silence](trace-silence.md).

## Planning layers

| Doc | Use for |
|---|---|
| [Current routing](current-routing.md) | What is physically wired now |
| [Todo](todo.md) | Accepted work to do next |
| [Wishlist](wishlist.md) | Speculative purchases and ideas (not commitments) |
| [Open questions](open-questions.md) | Unresolved facts |
| [Reconciliation](reconciliation.md) | Question ↔ CURRENT engine architecture |
| [Testing](testing.md) | Suite layout, markers, coverage gate |
| [Operational readiness](operational-readiness.md) | Stage 24 playability burn-down / human check batches |
| [Known-good ops](known-good-ops.md) | Startup, shutdown, smoke test, reference jam |
| [Stage 25 live validation](stage-25-live-validation.md) | Physical smoke / PB-B / MIDI / jam session |
| [Inventory](inventory.md) | What is owned |

