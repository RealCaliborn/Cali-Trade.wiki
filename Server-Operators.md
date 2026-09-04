[Home](Home)

# Server Operators

This page is for the people running the server, not the players building or using a station. It covers multiplayer behavior, what the mod persists and where, and how a station behaves when a grid moves between servers, is stored in a hangar, or is reserialized.

## Requirements and footprint

- **Dependency:** Rich HUD Master ([1965654081](https://steamcommunity.com/sharedfiles/filedetails/?id=1965654081)) is set as a mod dependency and installs automatically. It renders the client point-and-click overlay; the always-on LCD boards use native text surfaces.
- **No server configuration:** the mod needs no plugin, no config file, and no admin setup. Everything a station does is authored on the station's own Custom Data by that station's owner.
- **No DLC.**
- **Per-station cost:** each station does its work on a roughly 1.7 second cadence and scans only its own grid's tagged containers. There is no per-frame cost and no global scan.

## Server-authoritative design

The server is the sole authority for access, price, stock, capacity, and every inventory movement. Clients request quotes and confirmations but never move items or approve their own terms. Ownership is checked on both sides at quote and at confirmation.

**Alpha status:** core trading and normal save/reload are verified in single-player. Remote replication, concurrency, dedicated-server lifecycle, and forced-crash recovery remain unverified. The portability behavior described below follows from how the mod stores its data and is verified in the code, but it has not been tested on live Nexus or Quantum Hangar installations. Keep backups and use a test world first.

## What the mod persists, and where

There are two distinct classes of state, kept deliberately separate:

| Class | Contents | Where it lives | Travels with the grid? |
|---|---|---|---|
| **Settings** | Offers, rates, board style/colors, display name, access lists, caps and dynamic-pricing parameters | Inside the station block (its mod storage, plus the editable Custom Data draft) | **Yes** |
| **Transactional state** | In-flight settlement, refund claims, cap/cooldown windows, dynamic-price demand, trade statistics, customer audit | Per-sector server storage (world mod-storage side files), never inside the grid | **No** |

This split is intentional. Settings are small and belong to the station, so they ride inside the grid. Transactional records are potentially large and value-bearing, so they stay on the server and never inflate a transferred grid. The statistics and audit are written to disk on the world-save cadence (not on every trade), the audit is bounded per station, and records for stations that have left the sector are cleaned up after load.

## Portability: sector transfers, Quantum Hangar, and !fixship

All three of these operations reserialize the grid (serialize its object builder and rebuild it), which assigns the grid a **new EntityId**. The mod is built for that:

- **Settings survive.** A station keeps its offers, rates, board colors/layout, display name, access lists, and cap settings across a Nexus sector transfer, a Quantum Hangar store/restore, and an `!fixship` copy-paste. They are stored inside the block and re-read on load, independent of EntityId.
- **Transactional state does not travel.** Because the ledger, stats, and audit live in per-sector server storage keyed to the station's session identity, a station that moves to a new sector starts that sector's ledger fresh.

In practice, after a move/hangar/fixship:

- **Kept with the station:** offers, rates, board style, display name, access, caps and dynamic settings.
- **Sector-local (does not follow the station):** trade statistics and the customer audit, cap/cooldown windows, and dynamic-price demand. A station that changes sectors effectively begins new statistics there.
- **Refund claims** are sector-local. A pending refund owed to a customer does not follow the station across a transfer; the goods that backed it remain the station owner's stock.

## Duplication and exploit safety

Free grid movement, hangaring, and reserialization do not open a duplication surface:

- Physical stock and any escrow goods are container inventories, so they travel with the grid. But **no redeemable ledger record travels alongside them**, so a hangar or transfer cannot double-grant items.
- Settlement **secures the customer's payment into station escrow before any goods are delivered.** A player cannot hangar or transfer their ship mid-trade to keep unpaid goods. The worst case at a mid-trade interruption is the customer losing that in-progress trade, never item creation.
- Because a reserialized grid returns with settings intact but no transactional baggage, it comes back as a clean station with its stock and configuration, and nothing to redeem twice.

## Save size and backups

- A transferred grid carries only small settings, so transfers stay light; transactional data never bloats it.
- The per-sector side files (ledger, statistics, audit) are separate from the main save and grow with trading activity. Include the world's mod-storage folder in your backups.
- Completed, returned, and refunded trades are journaled to server storage for review.

## Performance and scale

The design was reviewed for a busy instance (on the order of 100 active stations):

- **World corruption: not a concern.** The authoritative state uses a checksummed A/B write-ahead scheme (write the inactive slot, read it back and verify, then flip), so a torn write leaves the previous good copy intact. All other data lives in side files that fail closed on a bad read and are separate from the main save, and in-grid settings are size-capped. No system manipulates the save in a way that can corrupt it. (Forced-crash recovery at settlement boundaries is still Alpha-unverified, but the design fails closed rather than corrupts.)
- **Per-station steady cost is small.** Each station works on a ~1.7 second cadence and scans only its own grid. Config parsing is memoized (re-parsed only when an operator changes it), and the board/stats network updates are de-duplicated (sent only on change, with a short keepalive so late-joining clients still resync). Trade statistics and the customer audit are written on the world-save cadence, not on every trade, and the audit is bounded per station.
- **Where cost scales with load:** the authoritative trade state is written once per committed trade for crash safety, so very high simultaneous trade volume across many stations is the main thing to watch; and in multiplayer, the per-station board/stats updates use client bandwidth proportional to the number of stations and clients.
- **Guidance:** keep station grids reasonably sized (each station re-scans its own grid on the cadence), and back up the world's mod-storage folder along with the save.

## Controlling abuse

- **`[Access]`** gates trading by player or faction with allow and deny lists. See [Configuration](Configuration).
- **`[Caps]`** sets a time window with per-identity, per-market, and global throttles.
- Both are authored per station by its owner; there is no server-wide switch.

For the customer and settlement flow, see [How Trades Work](How-Trades-Work). For per-station setup and configuration, see [Operator Setup](Operator-Setup) and [Configuration](Configuration).
