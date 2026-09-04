[Home](Home)

# FAQ

## Customers

### What counts as my docked ship?

The ship directly locked to `[TS:DOCK]`, including its rotor, piston, and hinge subgrids. Only your conveyor-connected cargo containers count. Character inventory, production and power blocks, other players' containers, and grids joined through another connector do not count.

### Why does it say no docked ship cargo?

Lock your ship's connector directly to `[TS:DOCK]`. Landing gear and magnetic attachment do not provide the required connector and conveyor link. See [Troubleshooting](Troubleshooting).

### Can I be overcharged or scammed?

The station moves nothing until you Confirm. You pay the exact confirmed quote or nothing. If the station cannot fill the requested amount, it reduces the quote before confirmation. If no goods can be delivered after payment is held, the payment is returned or kept as an escrow-backed claim if the ship cannot receive it.

## Sellers

### Do multiple stock containers combine?

Yes. Every eligible `[TS:RESERVE]` container is summed. A sorter-fed, one-container-per-resource layout works, and the customer board shows combined stock.

### Do tags care about case or extra text?

No. Tags are case-insensitive, and extra text is allowed. For example, `[TS:RESERVE] Ore Bin` works. A cargo container with more than one station role tag is ignored.

### What if I have two `[TS:OUT]` or `[TS:PAY]` containers?

The first eligible tagged container is used. Extras are not combined. Use one of each.

### What owner must the blocks have?

The station, `[TS:DOCK]`, and every tagged station cargo container must share one exact owner. Faction ownership or a faction mate's personal ownership does not qualify.

### My station will not trade. What should I check?

Open the station terminal and read the Setup line. It reports missing or disconnected roles, an invalid dock count, ownership conflicts, double-tagged containers, or a second station block. See [Troubleshooting](Troubleshooting).

### How big should `[TS:OUT]` and `[TS:PAY]` be?

Size them for the largest single trade you want to allow. Their free volume caps one delivery and one payment. Larger requests are reduced to fit.

### How do I add an offer?

From the Seller console (press **B** on the station block). **New Offer (pick items)** walks you through picking the pay item then the receive item and creates a disabled offer with both filled. **Add by ID** makes a blank stub, and **Browse** replaces the pay or receive item of the selected offer. Set the rate and enable a direction, then **Apply Changes**. See [Operator Setup](Operator-Setup).

### Can I change the customer board's colors or layout?

Yes. On the Seller console press **Board Style** for a live color picker and layout controls, including how a long offer list fits: auto-shrink, multi-column, auto-cycling pages, or spread across several LCDs. See [Displays and Boards](Displays-and-Boards).

### Can I see who traded with me?

Yes. As the owner, aim at a Cali-Trade Information LCD and press **B** for a detailed audit: totals, net, top customers, and a recent-trade log with times and names. It is owner-only.

### Can I restrict who trades, and is there a trade log?

Yes. `[Access]` allows or denies players and factions. Completed, returned, and refunded trades are logged. See [Configuration](Configuration).

### Can tagged containers sit on rotor, piston, or hinge subgrids?

No. Tagged station containers must stay on the same grid as the Cali Trade Station block.

### Can the station trade without Exotic Tech?

Yes. Offers are item-agnostic. The starter template uses Exotic Tech, shown as Tech8x, and the `Currency` key selects the item used for the net-profit display. You may configure other valid item definitions.

## Server operators

### Is it multiplayer and dedicated-server safe?

It is designed to be server-authoritative, so clients cannot move items or authorize trades. Remote replication, concurrency, and dedicated-server lifecycle testing remain open Alpha work.

### Can trades be duplicated or interrupted?

Settlement secures the customer's payment into escrow before any goods are delivered, so a player cannot hangar or transfer mid-trade to keep unpaid goods; the worst case is losing that one in-progress trade. No redeemable record travels with a moved grid, so moving or hangaring a station cannot duplicate items. Movement is measured by exact inventory delta. Normal save and reload behavior is verified offline; forced interruption at every settlement boundary is not yet validated.

### What persists, and what travels with a grid?

Station settings (offers, rates, board style, name, access, and caps) live inside the grid and travel with it through sector transfers, Quantum Hangar, and `!fixship` reserialization. Transactional state (in-flight settlement, refund claims, cap windows, trade statistics, and the audit) lives in per-sector server storage and does not travel; a station that changes sectors begins fresh statistics there. See [Server Operators](Server-Operators).

### What is the performance cost?

Each station works on a roughly 1.7-second cadence and scans only tagged containers on its own grid. It does not perform trade work every frame.

### Can I cap trade volume or abuse?

Yes. `[Caps]` defines a time window with per-customer, per-market, and station-wide limits. Each pair also has output and payment caps. See [Configuration](Configuration).

### What Alpha risks remain?

Multiplayer, dedicated-server behavior, forced-crash recovery, multi-claim scenarios, and translated UI rendering remain unverified. See [Known Limitations](Known-Limitations).

