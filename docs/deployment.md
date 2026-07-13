# Deployment — Solar, Weatherproofing & Siting

Field notes for putting nodes outdoors in Western Ghats conditions and keeping
them running unattended.

## Siting (the thing that matters most)

Range on both layers is dominated by **placement, not power**:

- **Height + line-of-sight** win. A node on a ridge or tall structure beats a
  higher-power node in a hollow.
- For **LoRa (Layer 1):** aim for line-of-sight between neighbouring nodes where
  possible; the mesh will relay, so intermediate high points effectively extend
  reach.
- For **AREDN (Layer 2):** line-of-sight is essentially required — plan these
  links between points that can actually see each other.
- Survey candidate sites for obstructions (ridges, dense canopy) before
  committing mounts.

> The single biggest lever on both cost and coverage is co-locating on
> **existing** tall infrastructure (towers, poles, buildings) rather than
> building new structures — see the
> [partnership angle](../README.md#partnership-angle).

## Power (solar)

LoRa's low duty cycle is what makes off-grid solar realistic:

- Size the panel + battery to survive the **worst case**, not the average — in
  the Ghats that's extended monsoon overcast, not a sunny day.
- Keep the battery within its temperature range; enclosure ventilation vs.
  waterproofing is a real trade-off (see below).
- AREDN nodes draw materially more than LoRa nodes — budget their power (and
  therefore panel/battery) separately and only where the bandwidth justifies it.

## Weatherproofing (monsoon-grade)

Monsoon is the design case:

- Use a properly **IP-rated enclosure** — and remember the rating only holds if
  cable entries are sealed with proper glands. An IP65 box with an unsealed hole
  is not IP65.
- Mount so water runs **off**, not into seams; put cable entries on the
  underside.
- Keep the **antenna outside** the enclosure (metal boxes kill RF); seal where
  the feedline passes through.
- Watch condensation — sealed boxes with a warm board and cold monsoon air will
  sweat. A small vent membrane (breathes air, blocks water) helps.
- UV: cabling and enclosures degrade in sun over time; use UV-resistant parts.

## Unattended reliability

Once a node is on a ridge, you don't want to climb back up for a soft fault:

- Prefer configs that recover on their own (the mesh is self-healing; make the
  node self-healing too — watchdog / auto-restart on the firmware where
  available).
- Label nodes clearly (site name matching the Meshtastic node name, e.g.
  `WG-01`).
- Keep a per-site record: coordinates, antenna, panel/battery sizing, install
  date. A tiny inventory now saves a lot of guesswork at maintenance time.

## Bring-up checklist

- [ ] Node flashed, region set to `IN`, on the shared channel.
- [ ] Enclosure sealed; cable glands tight; antenna external and sealed.
- [ ] Solar + battery sized for worst-case overcast.
- [ ] Mounted at height with line-of-sight surveyed to neighbour(s).
- [ ] Appears in `meshtastic --nodes` from a neighbouring node.
- [ ] Test message delivered end-to-end.
- [ ] Site recorded in the inventory (coords, hardware, date).
