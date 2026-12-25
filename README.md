# IROH: Gossip-Based Peer-to-Peer Sensor Network

A Rust-based, decentralized sensor-network mini project built with **Iroh**, **iroh-gossip**, and **QUIC**. Simulated sensor nodes publish temperature, vibration, and sound readings to a peer-to-peer gossip mesh. Subscribers can select topics, while a browser dashboard displays incoming readings in real time.

## Highlights

- Peer-to-peer publish/subscribe communication without a dedicated central message broker.
- QUIC transport through Iroh.
- Gossip-based message dissemination using `iroh-gossip`.
- Deterministic topic identifiers generated with BLAKE3.
- Simulated temperature, vibration, and sound sensors.
- Subscriber mode with topic filtering.
- Axum-based monitoring dashboard using Server-Sent Events (SSE).
- Local peer discovery with mDNS and ticket-based peer connection as a fallback.
- Node identity and known-peer persistence for restart/recovery demonstrations.

## Technology

- Rust (2024 edition)
- Iroh and iroh-gossip
- Tokio asynchronous runtime
- QUIC
- Axum and Server-Sent Events
- BLAKE3
- Serde / JSON

## Repository contents

Suggested repository structure:

```text
IROH-P2P-Sensor-Network/
├── botnet/                 # Extract the contents of Botnet-main.zip here
│   ├── Cargo.toml
│   ├── Cargo.lock
│   ├── src/
│   ├── scripts/
│   ├── docs/
│   └── results/
├── docs/
│   ├── Computer-Networks-Report.pdf
│   └── Computer-Networks-Presentation.pptx
└── README.md
```

Keep the demo video outside the Git repository if it makes the repository difficult to clone. Add a link to the video here, or use Git LFS if you need to version it.

## Requirements

- Rust toolchain with Cargo installed.
- A terminal (PowerShell, Command Prompt, or a Unix-like shell).
- For multi-node local-network discovery, allow local network/mDNS traffic where your network permits it.

Install Rust from [rustup.rs](https://rustup.rs/).

## Build

Open a terminal in the `botnet/` directory:

```bash
cargo build
```

## Run a local sensor-network demonstration

Start a publisher node:

```bash
cargo run -- node --name esp32-sim-1 --sensors temperature,vibration,sound
```

In another terminal, start a subscriber:

```bash
cargo run -- subscribe --name viewer --topics temperature,vibration,sound
```

The project also includes a demo script under `botnet/scripts/` for launching multiple simulated nodes. On Linux/macOS, inspect and run `scripts/run_demo.sh`; on Windows, use the corresponding PowerShell script if included.

To view the browser dashboard, check the command-line help and project report for the dashboard mode and its configured local URL:

```bash
cargo run -- --help
```

## How it works

1. Each node creates an Iroh endpoint and starts the gossip protocol.
2. Sensor readings are packaged as structured messages and serialized as JSON.
3. A BLAKE3-derived topic ID maps each topic name to a consistent gossip topic.
4. Publisher nodes broadcast readings to the mesh.
5. Subscribers join only the topics they request.
6. Dashboard mode receives readings and streams updates to browser clients using SSE.

## Documentation and demonstration

- **Project report:** `docs/Computer-Networks-Report.pdf`
- **Presentation:** `docs/Computer-Networks-Presentation.pptx`
