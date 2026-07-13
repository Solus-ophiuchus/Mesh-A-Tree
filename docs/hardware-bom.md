# Hardware — Bill of Materials (Proof of Concept)

A three-node proof-of-concept for the **Layer 1 (LoRa / Meshtastic)** backbone.
This is the layer that must exist first — it's the always-on mesh. The AREDN
(Layer 2) hardware is listed separately at the bottom as the next expansion, not
part of the minimal PoC.

> **Costs are planning estimates in INR.** Prices for hobbyist RF hardware in
> India vary significantly by vendor, import timing, and availability — treat
> these as a budgeting baseline, not quotes. Verify current prices before
> ordering.

## Layer 1 PoC — 3 LoRa nodes

Per node:

| Item | Qty | Purpose | Est. unit (₹) |
| --- | --- | --- | --- |
| LILYGO TTGO T-Beam (LoRa + GPS + 18650 holder) | 1 | Core node — radio, MCU, GPS | ~2,600 |
| 18650 Li-ion cell | 1 | On-board battery | ~250 |
| Small solar panel (~6 V) + charge handling | 1 | Off-grid power | ~450 |
| External antenna (higher gain, 868 MHz) | 1 | Range | ~350 |
| IP-rated weatherproof enclosure | 1 | Outdoor protection | ~450 |
| Cabling, connectors, mounting bits | 1 | Assembly | ~250 |
| **Per-node subtotal** | | | **~4,350** |

Three nodes:

| | Est. (₹) |
| --- | --- |
| 3 × per-node subtotal (3 × ~4,350) | ~13,050 |
| **PoC total (rounded)** | **~13,100** |

This matches the target PoC budget of roughly **₹13,100**.

## Notes on the choices

- **T-Beam over a bare LoRa module:** the T-Beam bundles the ESP32, LoRa radio,
  GPS, and an 18650 holder on one board — far less wiring for a field node, and
  GPS gives free position reporting via Meshtastic.
- **Solar sizing:** the PoC panels only need to keep a low-duty-cycle LoRa node
  topped up. LoRa's low power budget is exactly what makes solar practical here.
- **Antenna + siting beat transmit power:** most range comes from a decent
  antenna and good placement (height, line-of-sight), not from pushing power.
- **Enclosure rating:** Western Ghats weather means monsoon. Enclosures should be
  properly IP-rated with sealed cable entries; see
  [`deployment.md`](deployment.md).

## Layer 2 (AREDN) — next expansion, not in the PoC

When extending to the higher-bandwidth IP layer at sites that need it:

| Item | Purpose | Note |
| --- | --- | --- |
| Ubiquiti airMAX node (e.g. NanoStation) | Runs AREDN firmware; forms IP mesh | One per IP-layer site; needs line-of-sight |
| PoE injector / adapter | Power + data over one cable | Per AREDN node |
| Mount + outdoor cabling | Siting | Per site |

AREDN nodes draw more power and need line-of-sight, so they're added only where
the bandwidth is worth the extra cost and siting constraints — the LoRa layer
covers everywhere else.

## Credits

- [Meshtastic](https://meshtastic.org/) — open-source LoRa mesh firmware.
- [AREDN](https://www.arednmesh.org/) — Amateur Radio Emergency Data Network,
  open-source IP-mesh firmware.
