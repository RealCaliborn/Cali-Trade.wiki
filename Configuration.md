[Home](Home)

# Configuration

Only the exact owner of the Cali Trade Station block can activate configuration changes.

## Draft, then apply

Custom Data is an editable draft. Changing it does not change the active station configuration until you select **Apply Custom Data**.

For a complete starter configuration:

1. Open the station block terminal.
2. Select **Copy Config Template**.
3. Edit the Custom Data draft.
4. Select **Apply Custom Data**.

The starter template includes market-seeded ore and ingot offers. Operators may replace its items, rates, caps, and offers. Invalid configuration fails closed and does not enable trading.

All four base sections are required: `[Station]`, `[Access]`, `[Caps]`, and `[Dynamic]`. Add one `[Pair:<PairId>]` section for each market pair. An optional `[Board]` section styles the customer display. Section and key names are case-insensitive, but keeping the shown spelling makes configs easier to read. Unknown, duplicate, or malformed fields invalidate the configuration. A pair with a blank rate or an item definition that is not loaded is disabled without disabling other valid pairs.

## `[Station]`

| Key | Starter value | Purpose |
|---|---|---|
| `DisplayName` | `Cali Trade Post` | Name shown on customer displays. Required and nonblank. |
| `TradingEnabled` | `true` | Master trading switch. Required Boolean. |
| `OperatorBypass` | `true` | Lets the station operator bypass access restrictions. Required Boolean. |
| `Currency` | `MyObjectBuilder_Component/Tech8x` | Item used only to calculate net profit on the Information LCD. Empty disables the net stat. |

The starter currency is Exotic Tech, shown as Tech8x. Trading itself is item-for-item and does not require this currency.

## `[Access]`

Each list is comma-separated. All four starter values are blank.

| Key | Starter value | Purpose |
|---|---|---|
| `AllowPlayers` | blank | Allowed player identifiers. |
| `DenyPlayers` | blank | Denied player identifiers. |
| `AllowFactionIds` | blank | Allowed faction identifiers. |
| `DenyFactionIds` | blank | Denied faction identifiers. |

Access checks apply in this order: operator bypass, player deny, faction deny, allow lists, then default allow. If either allow list contains an entry, a customer must match an allowed player or faction unless operator bypass applies. Deny entries take priority over allow entries.

## `[Caps]`

Caps share a fixed time window. The starter limits are intentionally very high.

| Key | Starter value | Purpose |
|---|---:|---|
| `WindowSeconds` | `3600` | Length of each cap window in seconds. Minimum `1`. |
| `PerIdentity` | `1000000000000000` | Limit for one customer identity per station. |
| `PerMarket` | `1000000000000000` | Limit for one offer and direction. |
| `Global` | `1000000000000000` | Limit across the station. |
| `Measure` | `Output` | Quantity counted by the three limits. Exact values are `Output` or `Payment`. |

`PerIdentity`, `PerMarket`, and `Global` must be positive integers. Amounts are raw micro-units, where `1000000` equals one whole item.

Each pair also has `OutputCap` and `PaymentCap`. These apply per offer and direction within the same `WindowSeconds` window, regardless of the global `Measure` choice.

## `[Dynamic]`

Dynamic pricing raises the payment with recent demand and decays that demand when trading is quiet. It is off in the starter template.

| Key | Starter value | Purpose |
|---|---:|---|
| `Enabled` | `false` | Enables global dynamic pricing. |
| `DecayPpm` | `0` | Fraction of accumulated demand that decays per hour, in parts per million. Range `0` to `1000000`. |
| `SpreadPpm` | `0` | Maximum payment surcharge, in parts per million. Range `0` to `1000000`. |
| `VolumeRef` | `100` | Whole output units needed to reach the full spread. Must be at least `1`. |

If `VolumeRef` is absent or cannot be parsed, the parser uses `1000`. The starter template explicitly sets it to `100`. A `SpreadPpm` of `500000` permits up to a 50 percent surcharge at full demand. A `DecayPpm` of `500000` removes 50 percent of accumulated demand per hour.

## `[Pair:<PairId>]`

`<PairId>` is a unique, nonblank offer identifier. `GiveDef` is what the customer pays and `GetDef` is what the customer receives in the forward direction.

| Key | Starter value for seeded pairs | Purpose |
|---|---|---|
| `GiveDef` | Offer-specific | Full item definition for customer payment. Required. |
| `GetDef` | Offer-specific | Full item definition for customer output. Required and different from `GiveDef`. |
| `RateNumerator` | Offer-specific | Get-per-give rate numerator. Required positive integer. |
| `RateDenominator` | Offer-specific | Get-per-give rate denominator. Required positive integer. |
| `ForwardEnabled` | `true` | Enables `GiveDef` to `GetDef`. |
| `ReverseEnabled` | `false` | Enables `GetDef` to `GiveDef`. |
| `GiveQuantum` | `1000000` | Legal increment of `GiveDef`, in raw micro-units. |
| `GetQuantum` | `1000000` | Legal increment of `GetDef`, in raw micro-units. |
| `ReserveFloor` | `0` | Stock protected from sale, in raw micro-units. |
| `OutputCap` | `1000000000000000` | Per-window output limit for this pair and direction. |
| `PaymentCap` | `1000000000000000` | Per-window payment limit for this pair and direction. |

The parser also accepts these optional pair keys:

| Key | When used |
|---|---|
| `MassAssertion` | Optional positive numeric value stored with the pair. Not included in the starter template. |
| `VolumeAssertion` | Optional positive numeric value stored with the pair. Not included in the starter template. |
| `DynamicOverride` | Optional Boolean that overrides global dynamic pricing for this pair. |
| `DynamicDecayPpm` | Required with `DynamicOverride`; range `0` to `1000000`. |
| `DynamicSpreadPpm` | Required with `DynamicOverride`; range `0` to `1000000`. |
| `DynamicVolumeRef` | Optional with `DynamicOverride`; defaults to the global `VolumeRef`, minimum `1`. |

If `DynamicOverride` is absent, the pair uses the `[Dynamic]` settings. Dynamic pair values without `DynamicOverride` invalidate the configuration.

For physical capacity limits that apply in addition to configured caps, see [How Trades Work](How-Trades-Work).

## `[Board]`

Optional and purely cosmetic. It styles the Cali-Trade Customer display; it is never a trade term. Most operators set it from the Seller console's **Board Style** panel rather than by hand (see [Displays and Boards](Displays-and-Boards)), but every key can be edited directly. The whole section is optional, and any missing or malformed key falls back to its default without disabling trading.

| Key | Default | Purpose |
|---|---|---|
| `Layout` | `detailed` | Named column layout: `compact`, `detailed`, `stock`, or `rates`. |
| `Fit` | `shrink` | How a long offer list fits: `shrink`, `columns`, `paginate`, or `spread`. |
| `Columns` | `1` | Column count for the `columns` fit. `1` to `3`. |
| `PageSeconds` | `6` | Seconds per page for the `paginate` fit. `2` to `60`. |
| `PageRows` | `0` | Rows per page for the `paginate` fit. `0` auto-sizes to the board. |
| `TextScale` | `1.0` | Master font-scale multiplier. `0.5` to `1.5`. |
| `ColorBackground` | theme | Board background color. |
| `ColorAccent` | theme | Title and rule color. |
| `ColorText` | theme | Primary text color. |
| `ColorPositive` | theme | Color for an available offer row. |
| `ColorNegative` | theme | Color for a disabled offer row. |
| `ColorWarn` | theme | Warning and status color. |

Colors accept either six-digit hex (`RRGGBB`, for example `FF8800`) or three comma-separated 0-255 values (`255,136,0`). The `spread` fit splits the offer list across every Cali-Trade Customer LCD on the grid; see [Displays and Boards](Displays-and-Boards).
