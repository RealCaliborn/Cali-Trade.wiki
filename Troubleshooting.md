[Home](Home)

# Troubleshooting

## My station will not trade

Open the Cali Trade Station block terminal and read the **Setup** line. Check these causes:

| Cause | Fix |
|---|---|
| A required container is missing | Add `[TS:RESERVE]`, `[TS:OUT]`, and `[TS:PAY]` cargo containers. |
| A required role is not connected | Conveyor-connect `[TS:RESERVE]`, `[TS:PAY]`, optional `[TS:INTAKE]`, and `[TS:DOCK]` to `[TS:OUT]`. |
| No `[TS:DOCK]` exists | Tag one station-owned ship connector on the station grid. |
| More than one `[TS:DOCK]` exists | Remove the tag from every extra connector. Exactly one must remain. |
| A tagged block has the wrong owner | Give the station block and all tagged station blocks the same exact owner. |
| A cargo container has two role tags | Leave only one of `[TS:RESERVE]`, `[TS:OUT]`, `[TS:PAY]`, or `[TS:INTAKE]` in its name. |
| A second Cali Trade Station block is on the grid | Remove the extra station block or place it on a separate grid. |
| A tagged container is on a subgrid | Move it to the same grid as the station block. |
| The active configuration is invalid or trading is disabled | Correct the Custom Data draft, set `TradingEnabled=true`, then select **Apply Custom Data**. |

Only cargo containers qualify. Reactors, refineries, assemblers, and gas generators cannot replace a tagged cargo container.

## No docked ship cargo detected

The customer ship must lock its connector directly to the station's `[TS:DOCK]` connector. A landing gear or magnetic lock can attach a ship physically, but it does not establish the required customer docking authority and conveyor route.

Also check that:

- the ship connector shows connected;
- the customer's cargo containers belong to the player requesting the trade;
- the cargo is on the directly docked ship or its mechanical subgrids; and
- a working conveyor route reaches the station.

Grids attached through an additional connector do not count. See [Getting Started](Getting-Started) for the customer flow.

