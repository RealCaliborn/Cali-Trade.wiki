[Home](Home)

# Operator Setup

Cali Trade Station works on a static grid or a ship grid.

## Build the station

1. Place one **Cali Trade Station** block. It uses a base-game LCD model and requires no DLC.
2. Set the station block and every tagged station block to the same single owner.
3. Build the required cargo containers and connector on the same grid as the station block.
4. Conveyor-connect every role to `[TS:OUT]`.
5. Keep `[TS:OUT]` and `[TS:PAY]` empty during normal operation.
6. Fill `[TS:RESERVE]` with stock, then [configure the station](Configuration).

The Cali Trade Station block is the owner-only Seller console. Aim at it and press **B** to open seller setup. Use only one Cali Trade Station block per grid.

## Block tags

Tags are case-insensitive and may appear with other text in a block name. Each cargo container must carry only one station role tag.

| Tag | Block type | Required | Purpose |
|---|---|---:|---|
| `[TS:RESERVE]` | Cargo container | Yes, one or more | Holds sale stock. All eligible reserve stock is summed. |
| `[TS:OUT]` | Cargo container | Yes, use one | Holds output escrow. Its free volume limits one trade's delivery. |
| `[TS:PAY]` | Cargo container | Yes, use one | Holds payment escrow. Its free volume limits one trade's payment. |
| `[TS:INTAKE]` | Cargo container | No, one or more | Stores customer payments away from resale. Without it, payments return to reserve. |
| `[TS:DOCK]` | Ship connector | Yes, exactly one | The customer docking point. It must connect by conveyor to `[TS:OUT]`. |

Only cargo containers qualify for the four container roles. Tagged containers on rotor, piston, hinge, or other subgrids do not qualify. Containers owned by a faction mate or another player are ignored.

## Add customer displays

Build ordinary LCDs on the station grid and select these content modes:

- **Cali-Trade Customer:** the live storefront and the surface customers aim at before pressing **B**.
- **Cali-Trade Information:** trade totals, currency profit, and bought and sold graphs.

The station block itself remains the Seller console. See [Displays and Boards](Displays-and-Boards) for display details and [Troubleshooting](Troubleshooting) if the station stays offline.

