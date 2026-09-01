[Home](Home)

# FAQ

## Players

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

Settlement is journaled and measured by exact inventory delta. Normal save and reload behavior is verified offline. Forced interruption at every settlement boundary is not yet validated.

### What persists across restarts?

Normal persistence includes the owner-authenticated active configuration, editable Custom Data draft, trade statistics, caps, claims, and in-flight settlement state.

### What is the performance cost?

Each station works on a roughly 1.7-second cadence and scans only tagged containers on its own grid. It does not perform trade work every frame.

### Can I cap trade volume or abuse?

Yes. `[Caps]` defines a time window with per-customer, per-market, and station-wide limits. Each pair also has output and payment caps. See [Configuration](Configuration).

### What Alpha risks remain?

Multiplayer, dedicated-server behavior, forced-crash recovery, multi-claim scenarios, and translated UI rendering remain unverified. See [Known Limitations](Known-Limitations).

