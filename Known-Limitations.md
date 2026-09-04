[Home](Home)

# Known Limitations

Cali Trade Station is an Alpha. The core trade flow and normal persistence are verified offline, but the following areas remain unverified:

| Area | Alpha status |
|---|---|
| Remote multiplayer | Replication and concurrent customer scenarios remain open testing. |
| Dedicated servers | Dedicated-server lifecycle behavior remains open testing. |
| Forced crashes | Recovery at every settlement boundary has not been validated. |
| Multiple refund claims | Multi-claim scenarios remain open testing. |
| Cross-server portability | Settings are stored inside the grid by design so they survive reserialization, but this has not been tested on live Nexus or Quantum Hangar installations. |
| Translated UI rendering | Non-English resources are included, but in-game visual rendering is unverified. |

## Claim recovery

If a customer's ship cannot receive a payment refund, the payment remains backed in escrow as a claim. Claim recovery is minimal in this build. Do not treat claims as a fully tested recovery workflow during Alpha.

Use a test world or keep backups, especially for multiplayer and interruption testing. The safeguards and normal settlement flow are described in [How Trades Work](How-Trades-Work).

