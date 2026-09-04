[Home](Home)

# Displays and Boards

A station uses ordinary LCDs set to one of three content modes, plus the station block itself as the Seller console.

## Customer storefront

Set an ordinary LCD to **Cali-Trade Customer**. The always-on board shows:

- station name and live status;
- available offers and directions;
- payment and output items;
- get-to-give rates; and
- summed live reserve stock.

Ore and ingot names are distinguished on the display. Customers aim at this LCD and press **B** to open the point-and-click storefront. The storefront requires Rich HUD Master. While it is open the game crosshair is hidden so it does not cover controls, and the window can be dragged by its title bar.

### Fitting a crowded offer list

When a station has more offers than fit at a readable size, the operator chooses a **fit mode** for the customer board (in the Board Style panel, below, or the `[Board]` config section):

| Fit mode | What it does |
|---|---|
| **Auto-shrink** | One column that shrinks the row pitch to fit, down to a legibility floor; any remainder is summarized as a `+N more` line rather than becoming an unreadable smear. The default. |
| **Multi-column** | Lays the offers into two or three columns on one board (set the column count), tripling capacity at a readable size. |
| **Auto-cycle pages** | Shows a page of large rows and cycles pages on a timer (set the seconds per page). |
| **Spread across screens** | Splits the whole offer list across every Cali-Trade Customer LCD on the grid, so a wall of two or three boards shows the entire list at full size. |

Spread mode is the multi-display option: place several Cali-Trade Customer LCDs on the station grid and each one shows its own slice.

### Board style and colors

The operator sets the board's colors and layout from the Seller console: press **B** on the station block, then **Board Style**. The panel offers:

- a live RGB picker for each color role (background, accent, text, available offer, disabled offer, warning);
- the fit mode and named layout; and
- column count, seconds per page, and text scale.

Press **Apply Board Style** to save. Changes are owner-only and server-validated, and every customer board on the grid updates within a couple of seconds. Colors and layout are cosmetic and never affect trade terms.

## Seller dashboard

The **Cali Trade Station** block is the owner-only Seller console. Aim at the block and press **B** to open its dashboard. The operator can review setup status, edit station settings and offers, add offers, style the customer board, install the starter configuration, apply the Custom Data draft, and clear trade statistics.

The station block's screen remains assigned to seller setup. Customer access belongs on LCDs using the Cali-Trade Customer content mode.

## Trade Information LCD

Set an ordinary LCD to **Cali-Trade Information**. It shows:

| Statistic | Meaning |
|---|---|
| Trades completed | Number of committed trades |
| Net currency | Currency received minus currency paid out, using the `[Station]` `Currency` item |
| Top bought | Up to three non-currency items received by the station |
| Top sold | Up to three non-currency items delivered by the station |

Statistics persist across normal restarts and display replacement. Replacing an LCD does not reset the station totals. The owner can use **Clear Trade Stats** on the Seller console to reset them without changing the configuration.

### Owner audit (press B)

The station owner can aim at a Cali-Trade Information LCD and press **B** to open a detailed trade audit overlay. It shows aggregate totals and net currency, the top customers (each with their trade count, net currency, and most bought and sold items), and a recent-trade list with date and time, the customer's name, and what they paid and received.

The audit is **owner-only**: customer names are only sent to the station owner, never to other players. The recent-trade list in the overlay is bounded to the most recent trades; the full trade history is journaled to server storage.

For display setup, see [Operator Setup](Operator-Setup). For the `Currency` and `[Board]` keys, see [Configuration](Configuration).
