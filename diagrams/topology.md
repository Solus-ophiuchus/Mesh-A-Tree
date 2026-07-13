# Network Topology

Rendered with Mermaid (GitHub displays this natively).

## Two-layer mesh

```mermaid
graph TB
    subgraph L1["Layer 1 — LoRa / Meshtastic (865–867 MHz, always on)"]
        A1[WG-01<br/>T-Beam + GPS]
        A2[WG-02<br/>T-Beam + GPS]
        A3[WG-03<br/>T-Beam + GPS]
        A1 <-->|LoRa mesh| A2
        A2 <-->|LoRa mesh| A3
        A1 <-.->|LoRa mesh| A3
    end

    subgraph L2["Layer 2 — AREDN IP mesh (line-of-sight only)"]
        B1[AREDN node]
        B3[AREDN node]
        B1 <==>|IP link| B3
    end

    A1 -.co-located.- B1
    A3 -.co-located.- B3

    classDef lora fill:#e8f4ea,stroke:#2e7d32,color:#1b3a1e;
    classDef aredn fill:#eaf1f7,stroke:#1f4e79,color:#12314d;
    class A1,A2,A3 lora;
    class B1,B3 aredn;
```

**Reading it:**

- **Layer 1 (green)** connects every site and is always on — the messaging
  backbone. It's a full self-healing mesh, so any node can relay for any other.
- **Layer 2 (blue)** exists only between sites with line-of-sight (here WG-01 ↔
  WG-03), carrying higher-bandwidth IP traffic. WG-02 has no IP-layer peer in
  view, so it participates in messaging only.
- **Co-location:** where an AREDN node exists, it sits at the same site as a
  LoRa node.

## Graceful degradation

```mermaid
graph LR
    S[Node needs to<br/>send data] --> Q{IP layer<br/>available?}
    Q -->|Yes| IP[Rich data over AREDN<br/>web / files / voice]
    Q -->|No| LORA[Text + telemetry<br/>over LoRa]
    IP -.falls back to.-> LORA

    classDef ok fill:#e8f4ea,stroke:#2e7d32,color:#1b3a1e;
    classDef fb fill:#fdf3e3,stroke:#b8860b,color:#5a4409;
    class LORA ok;
    class IP fb;
```

The messaging path is the floor: even with the entire IP layer down, text and
telemetry still get through.
