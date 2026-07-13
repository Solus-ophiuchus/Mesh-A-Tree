# Western Ghats Mesh — Resilient Off-Grid Communications

A design and proof-of-concept for a two-layer, off-grid mesh network aimed at
remote corridors of the Western Ghats in Kerala — terrain where cellular
coverage is thin or absent and infrastructure is hard to run.

The system pairs a **long-range, low-power messaging layer** (LoRa /
Meshtastic) with a **higher-bandwidth IP mesh layer** (AREDN), so that basic
text/telemetry keeps working over long distances and low power, while richer
data (web UIs, file transfer, voice) is available wherever nodes are close
enough for the IP layer to link up.

> **Status:** Design complete; three-node proof-of-concept specified and
> costed. This repository is the design record and build guide.

---

## Why

Remote stretches of the Ghats — trekking corridors, forest stations, small
settlements — often have no reliable connectivity. A mesh that runs on solar,
survives weather, and needs no carrier infrastructure can provide:

- Off-grid text messaging and position reporting between nodes.
- Local IP services (status pages, sensor dashboards) where the higher-bandwidth
  layer reaches.
- A path that degrades gracefully: if the IP layer can't link, the LoRa layer
  still carries messages.

## The two layers

| | **Layer 1 — LoRa / Meshtastic** | **Layer 2 — AREDN IP mesh** |
| --- | --- | --- |
| Purpose | Resilient long-range messaging & telemetry | Higher-bandwidth IP services |
| Range | Kilometres per hop, very low power | Line-of-sight, higher throughput |
| Band | 865–867 MHz (India ISM) | Licensed/amateur bands on Ubiquiti gear |
| Hardware | LILYGO TTGO T-Beam (LoRa + GPS) | Ubiquiti (NanoStation / airMAX) running AREDN |
| Data rate | Very low (bytes) | Mbps-class where linked |
| Role | Always-on backbone of last resort | Opportunistic rich-data layer |

The design principle: **the layer that always works carries the messages that
must get through; the layer that sometimes works carries everything else.**

See [`docs/architecture.md`](docs/architecture.md) for the full design.

## Repository layout

```
western-ghats-mesh/
├── docs/
│   ├── architecture.md        # two-layer design, topology, failure behaviour
│   ├── hardware-bom.md        # bill of materials + cost estimate (PoC)
│   ├── meshtastic-setup.md    # node config for the LoRa layer (IN region)
│   └── deployment.md          # solar, weatherproofing, siting, field notes
├── config/
│   └── meshtastic-node.yaml   # example node configuration
└── diagrams/
    └── topology.md            # network topology diagram
```

## Proof-of-concept at a glance

- **3 × LILYGO TTGO T-Beam** nodes for the LoRa/Meshtastic layer.
- Each node: solar-powered, weatherproofed (IP-rated enclosure), external
  antenna.
- Estimated PoC cost: **~₹13,100** (see [`docs/hardware-bom.md`](docs/hardware-bom.md)
  for the itemised estimate).

## Partnership angle

The largest lever on cost and coverage is **siting nodes on existing
infrastructure** rather than building new mounting/power everywhere. Co-locating
on existing towers, poles, or buildings (e.g. via a utility/infrastructure
partnership) removes the biggest recurring cost — structures and power — and
dramatically improves node placement options. This is the key strategy for
scaling the PoC beyond three nodes.

## License

MIT — see [LICENSE](LICENSE). Hardware is off-the-shelf; Meshtastic and AREDN
are open-source projects (credited in the docs).
