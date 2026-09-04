# Cali Trade Station

Cali Trade Station is a player-placeable barter station for Space Engineers. Customers exchange items for items at rates set by the station operator. No credits are used.

Stations work on static grids and ship grids. Trades use server-authoritative escrow, exact inventory-delta checks, and durable settlement state.

## Alpha status

**Cali Trade Station is in Alpha.** Core trading and normal save and reload persistence are verified in single-player. Multiplayer, dedicated-server behavior, forced-crash recovery, multi-claim handling, and translated UI rendering remain unverified. Use a test world or keep backups.

## Requirements

| Item | Workshop link | Required |
|---|---|---|
| Cali Trade Station | [3792507701](https://steamcommunity.com/sharedfiles/filedetails/?id=3792507701) | Yes |
| Rich HUD Master | [1965654081](https://steamcommunity.com/sharedfiles/filedetails/?id=1965654081) | Yes, installed automatically as a dependency |
| DLC | None | No DLC required |

Rich HUD Master renders the point-and-click customer storefront and seller panel. The always-on LCD boards use native text surfaces.

## Wiki index

This wiki is organized by role. Start with the section that matches you.

**Customers** (trading at a station)

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Dock, quote, confirm, and receive a trade |
| [How Trades Work](How-Trades-Work) | Escrow, quote binding, inventory checks, and settlement |

**Station Operators / Sellers** (building and running a station)

| Page | What it covers |
|---|---|
| [Operator Setup](Operator-Setup) | Build, tag, and stock a station; add and edit offers |
| [Configuration](Configuration) | Access, caps, pricing, offers, currency, and board style |
| [Displays and Boards](Displays-and-Boards) | Customer, seller, and information displays; fit modes, colors, and the owner audit |

**Server Operators** (running the server)

| Page | What it covers |
|---|---|
| [Server Operators](Server-Operators) | Persistence, portability across sector transfers and hangars, and duplication safety |

**Reference and help**

| Page | What it covers |
|---|---|
| [Localization](Localization) | Supported UI languages and invariant names |
| [FAQ](FAQ) | Answers for players, sellers, and server operators |
| [Troubleshooting](Troubleshooting) | Diagnose setup and docking problems |
| [Known Limitations](Known-Limitations) | Current Alpha caveats |

