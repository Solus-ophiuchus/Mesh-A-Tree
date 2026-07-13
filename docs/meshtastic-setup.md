# Meshtastic Node Setup (Layer 1)

Bringing up a LILYGO TTGO T-Beam as a node on the LoRa messaging layer.

> **Regulatory note:** Use the **`IN`** region so the radio operates in the
> 865–867 MHz India ISM allocation. Running the wrong region preset can put you
> on frequencies you're not permitted to use — set this correctly before
> transmitting.

## 1. Flash Meshtastic firmware

1. Connect the T-Beam over USB.
2. Flash the current Meshtastic firmware for the T-Beam (the
   [web flasher](https://flasher.meshtastic.org/) is the simplest path; the CLI
   works too).
3. After flashing, the device exposes configuration over USB serial, BLE, and
   its own Wi-Fi AP.

## 2. Configure the node

You can configure via the Meshtastic phone app, the web client, or the CLI. Key
settings for this project:

| Setting | Value | Why |
| --- | --- | --- |
| Region | `IN` | 865–867 MHz India ISM band |
| Modem preset | `LongFast` (start here) | Good range/throughput balance; go longer-range if hops are far apart |
| Channel | Shared name + key across all nodes | Nodes only mesh on a common channel |
| Node name | Unique per site (e.g. `WG-01`) | Identify nodes in the mesh |
| GPS | Enabled | Position reporting across the corridor |

An example configuration is provided in
[`../config/meshtastic-node.yaml`](../config/meshtastic-node.yaml). Apply it with
the Meshtastic CLI:

```bash
# Install the CLI
pip install --upgrade meshtastic

# Apply the shared config to a connected node
meshtastic --configure ../config/meshtastic-node.yaml

# Give each node its own name
meshtastic --set-owner "WG-01"

# Sanity checks
meshtastic --info          # region, channel, node info
meshtastic --nodes         # who else is on the mesh
```

## 3. Verify the mesh forms

With two or more nodes powered and on the same channel:

- `meshtastic --nodes` should list the other node(s).
- Send a test text from the app/CLI and confirm it arrives.
- Walk one node away and watch signal / hop behaviour — this is how you learn
  real-world range for your terrain.

## 4. Channel security

The channel key is effectively the network's shared secret — nodes need the same
channel (name + PSK) to talk. Keep the real key out of git; the example config
uses a placeholder. Rotate it if it's ever exposed.

## Range expectations

Published LoRa ranges assume clear line-of-sight and are optimistic in hilly,
forested terrain. **Measure in the field** — the Ghats' ridges and canopy will
reduce range, which is exactly why node siting (height, line-of-sight) and a
decent antenna matter more than anything on the bench. See
[`deployment.md`](deployment.md).
