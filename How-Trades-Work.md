[Home](Home)

# How Trades Work

Cali Trade Station treats the server as the authority for access, price, stock, capacity, and inventory movement. A client requests a trade, but does not move items or approve its own terms.

## Quote and confirmation

When a customer requests a quote, the station checks:

- customer and faction access;
- current offer direction and rate;
- payment held across eligible docked-ship cargo containers;
- reserve stock above `ReserveFloor`;
- space in `[TS:OUT]`, `[TS:PAY]`, customer cargo, and the payment destination; and
- pair, customer, market, and station caps.

The station returns the largest legal amount that can complete. A quote binds the offer, direction, output, payment, configuration version, customer target, and settlement sequence. It is one-use and expires after 120 seconds.

On Confirm, the server solves the trade again. If the exact terms no longer hold, settlement does not start and the customer must request a new quote.

## Whole-ship inventory measurement

Payment and delivery use all eligible cargo containers on the ship directly locked to `[TS:DOCK]`, including cargo on its rotor, piston, and hinge subgrids. The station measures the total change across that whole set, so the customer does not choose one container.

Only cargo containers owned by the customer and conveyor-connected to the station qualify. Other connector chains and other players' containers do not qualify.

## Escrow and settlement

Settlement proceeds in protected stages:

1. The station holds the quoted goods in `[TS:OUT]`.
2. It holds the exact customer payment in `[TS:PAY]`.
3. It delivers the goods to eligible customer cargo.
4. It commits the payment to `[TS:INTAKE]`, or to `[TS:RESERVE]` when no intake container exists.

Each inventory move is journaled before it occurs and verified by the exact source and destination inventory delta afterward. Existing item stacks are transferred. The station does not create settlement items.

If payment cannot be secured exactly, held goods return to reserve. If no goods can be delivered after payment is held, the payment returns to the customer or remains backed by escrow as a claim.

## Trade-size limits

The free volume of `[TS:OUT]` limits the goods delivered in one trade. The free volume of `[TS:PAY]` limits the payment held in one trade. Larger requests are reduced to fit, and the customer can trade again.

Configured caps and available space on the customer and station sides can reduce the quote further. See [Configuration](Configuration) for cap keys.

## Why this resists theft and duplication

- The server rechecks ownership, access, price, stock, and capacity at quote and confirmation.
- Station containers must share one owner and stay on the station grid.
- Customer cargo must belong to the requesting player and be directly docked through `[TS:DOCK]`.
- Sale stock is not exposed in customer-reachable escrow before settlement.
- A confirmation cannot change the bound quote terms or reuse the quote.
- Exact inventory-delta checks stop ambiguous or partial movement from being treated as a successful full trade.
- Settlement commits or compensates as a unit. Ambiguous cases fail closed for reconciliation instead of creating replacement items.

These safeguards describe the implemented design. Forced-crash and multiplayer edge cases remain Alpha-unverified. See [Known Limitations](Known-Limitations).

