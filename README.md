# Economy — Dynamic Market Simulation for a Pokémon-style RPG

A fully modular, production-grade Python 3.11+ economy simulation with emergent pricing,
adaptive NPC traders, regional markets, and an event-driven economy engine.

---

## Quick Start

```bash
# No external dependencies required — pure Python stdlib
python economy/main.py
```

---

## Project Structure

```
economy/
├── core/           Configuration constants and shared enums
├── market/         RegionalMarket, MarketState, pricing engine
├── agents/         NPCTrader AI agent
├── items/          Item data model
├── regions/        Region wrapper around RegionalMarket
├── events/         EconomicEvent + EventLibrary
├── trading/        TradingEngine, Transaction records
├── simulation/     EconomyEngine — central coordinator
├── utils/          Colour terminal logger
├── data/           Seed data (items, regions, traders)
├── persistence/    JSON save / load
└── main.py         Demo entry point
```

---

## System Overview

### Dynamic Pricing Engine (`market/pricing.py`)

Prices are never static. Each tick they are recalculated from:

```
price = base_price
      × rarity_multiplier
      × demand_pressure        (log-compressed ratio of demand/supply)
      × supply_factor          (log-compressed abundance discount)
      × event_modifier         (combined active event multiplier)
      × region_modifier        (region-type category bias)
```

Prices are clamped to `[base × 0.10, base × 10.0]` to prevent runaway extremes.

Every tick, supply naturally restocks toward baseline and demand decays — creating
a self-correcting equilibrium that NPC trades and events constantly perturb.

---

### Regional Markets (`regions/`, `market/`)

Five regions each with distinct economic characters:

| Region         | Type       | Bias                                    |
|----------------|------------|-----------------------------------------|
| Vermilion City | Coastal    | Rare items abundant, capture gear cheap |
| Celadon City   | Urban      | Healing items plentiful, battle gear    |
| Pewter City    | Mountain   | Evolution stones, crafting materials    |
| Pallet Town    | Rural      | Berries cheap, healing moderate         |
| Saffron City   | Industrial | Crafting & battle items, Silph supply   |

Region biases affect both initial supply/demand and the ongoing `region_modifier`
applied in every price calculation. The same Potion can cost 30% more in Pewter
than in Celadon on the same tick.

---

### Economic Events (`events/event.py`)

Events are time-limited shocks with configurable scope:

- `RESOURCE_SHORTAGE` — supply slashed, demand up, prices spike
- `MARKET_BOOM` — economy-wide demand surge, moderate price rise
- `SUPPLY_DISRUPTION` — targeted region supply crunch
- `RARE_SURGE` — rare items flood the market, prices dip
- `FESTIVAL` — localised demand explosion for healing items
- `DROUGHT` — berry supply collapses
- `TRADE_EMBARGO` — isolated region, supply and demand both fall

Events are probabilistically generated each tick (default 8% chance), capped at
4 concurrent events. Story triggers can inject events manually via
`engine.inject_event(event)`.

---

### NPC Trader AI (`agents/npc_trader.py`)

Each NPC trader is an autonomous agent with:

**Memory** — a rolling window of observed prices per (region, item) pair.
Their personal "fair value" anchor is the average of recalled prices blended
with the theoretical rarity-adjusted fair value.

**Decision logic:**
- **BUY** when `current_price ≤ anchor × buy_threshold`
- **SELL** when `current_price ≥ anchor × sell_threshold`

**Strategies:**

| Strategy     | Buy Threshold | Sell Threshold | Batch Multiplier |
|--------------|---------------|----------------|------------------|
| Aggressive   | 0.95          | 1.10           | ×2               |
| Balanced     | 0.85          | 1.20           | ×1               |
| Conservative | 0.70          | 1.40           | ×0.5             |

**Arbitrage** — every tick each trader scans all regions for the same item
and detects cross-region price spreads above 15%. If found they buy in the
cheapest region and sell in the most expensive one in the same tick.

**Strategy adaptation** — traders monitor their 30-tick rolling profit.
Consistent losses shift them toward conservative; consistent gains shift them
toward aggressive. This creates emergent market stabilisation.

---

### Simulation Loop (`simulation/engine.py`)

Each tick (`engine.step()`):

1. All region markets advance one tick (supply/demand drift + noise)
2. Active event effects re-apply their per-tick deltas
3. Expired events are removed and their modifiers reset
4. Each event decrements its remaining duration
5. Random event generation check
6. Every NPC trader acts (observe prices → arbitrage check → buy/sell)
7. Price snapshot captured and returned

---

### Player Trading Interface

```python
ok, spent, msg = engine.player_buy("player_ash", "celadon", "hyper_potion", 5, player_gold)
ok, earned, msg = engine.player_sell("player_ash", "vermilion", "rare_candy", 2)
```

All transactions — NPC and player alike — update supply/demand and flow through
the same `TradingEngine`, so player actions visibly move the market.

---

### Persistence (`persistence/save_load.py`)

```python
from economy.persistence import save_economy, load_economy

save_economy(engine)              # → economy_save.json
load_economy(engine, "my_save.json")
```

Full state serialised: tick counter, all market states (supply/demand/modifiers),
NPC inventories, gold, strategy, trade counts, and active events.

---

## Integration Guide

```python
from economy.simulation.engine import EconomyEngine
from economy.data import get_item_registry, build_regions, build_traders

engine = EconomyEngine()
for item in get_item_registry().values():
    engine.register_item(item)
for region in build_regions():
    engine.register_region(region)
for trader in build_traders():
    engine.register_trader(trader)

# Game loop
while game_running:
    snapshot = engine.step()
    # snapshot["price_snapshot"][region_id][item_id]["price"]
    # snapshot["new_events"] — newly triggered event names
    # snapshot["transactions"] — all NPC trades this tick
```

You can also add custom items, regions, and traders at runtime — the system
is fully open for extension without modifying core modules.
