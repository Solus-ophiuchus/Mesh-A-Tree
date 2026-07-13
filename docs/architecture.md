# Architecture

## Design goal

A communications mesh for remote corridors that:

1. Works **off-grid** (solar) and needs **no carrier infrastructure**.
2. Survives weather and long unattended runtimes.
3. **Degrades gracefully** — losing the high-bandwidth layer must not mean
   losing all communication.

The answer is two cooperating layers with very different trade-offs.

## Layer 1 — LoRa / Meshtastic (the backbone of last resort)

**Hardware:** LILYGO TTGO T-Beam (ESP32 + LoRa radio + GPS + 18650 holder),
running [Meshtastic](https://meshtastic.org/) firmware.

**Band:** 865–867 MHz — the India ISM allocation. Meshtastic's `IN` region
preset targets this range.

**What it does:**
- Store-and-forward text messaging across many kilometres per hop, at very low
  power.
- Position reporting from the on-board GPS (useful for tracking assets or
  people across a corridor).
- Self-forming, self-healing mesh: nodes relay for each other automatically, so
  adding a node extends range without central configuration.

**Why it's the backbone:** LoRa trades bandwidth for range and power. You get
bytes, not megabytes — but you get them over distances and at power budgets the
IP layer can't match. So this layer is the one guaranteed to carry the messages
that *must* get through.

## Layer 2 — AREDN IP mesh (the opportunistic rich-data layer)

**Hardware:** Ubiquiti airMAX gear (e.g. NanoStation) flashed with
[AREDN](https://www.arednmesh.org/) firmware.

**What it does:**
- Forms a routed **IP** mesh between line-of-sight nodes.
- Carries real IP services — web dashboards, file transfer, VoIP — at Mbps-class
  rates where nodes can see each other.

**Why it's opportunistic:** AREDN needs line-of-sight and more power, and its
range per hop is shorter. Where the terrain and node spacing allow it, you get a
proper network. Where they don't, you fall back to Layer 1.

## How the layers cooperate

```
   Node A                     Node B                     Node C
 ┌────────┐                 ┌────────┐                 ┌────────┐
 │ T-Beam │◄── LoRa 865MHz ─┤ T-Beam │─ LoRa 865MHz ──►│ T-Beam │   Layer 1
 │  +GPS  │   (always on)   │  +GPS  │   (always on)   │  +GPS  │   messaging
 └────────┘                 └────────┘                 └────────┘
      ┊                          ┊                          ┊
 (co-located where             (LoS?)                  (co-located where
  bandwidth is needed)           │                      bandwidth is needed)
 ┌────────┐                 ┌────────┐                 ┌────────┐
 │ AREDN  │═══ IP link ═════│ AREDN  │  (only where     │ AREDN  │   Layer 2
 │ node   │  (if line-of-   │ node   │   line-of-sight   │ node   │   IP / rich
 └────────┘   sight exists) └────────┘   permits)       └────────┘   data
```

- **Layer 1 is always running.** Every site has a T-Beam; the messaging mesh is
  continuous.
- **Layer 2 is added where it pays off** — at sites that need bandwidth and can
  see each other. The AREDN nodes ride alongside the LoRa nodes at those sites.

## Failure behaviour

| Failure | Effect |
| --- | --- |
| A single node dies | Mesh reroutes around it (both layers are self-healing). |
| AREDN link drops (weather, obstruction) | Rich data pauses; **messaging continues on LoRa.** |
| Power dip at a site | Solar + battery ride through; node resumes when charged. |
| Whole IP layer unavailable | System still delivers text + telemetry end-to-end. |

This is the core value: **there is no single failure that silences the
network** — only failures that reduce it from "rich data + messaging" down to
"messaging only."

## Node siting

Range on both layers is dominated by placement — height and line-of-sight
matter far more than transmit power. Nodes go on high points and existing tall
structures. See [`deployment.md`](deployment.md) for siting, solar, and
weatherproofing, and the [partnership angle](../README.md#partnership-angle) for
why co-locating on existing infrastructure is the biggest lever on both cost and
coverage.
