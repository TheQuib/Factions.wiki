# Game Mechanics

This page covers the core systems that drive Factions: how battles work, how territory is tracked, how units grow, and what random events can occur.

---

## Battles

Factions fight each other automatically on battle maps. There is no player input during a fight — units act according to their programmed behaviors. Each faction's units spawn, move, and attack based on their individual stats and abilities.

### Map Layers (PLANNED FOR FUTURE

The future plan is to have battles feed up through a hierarchy of maps. See [Issue #7](https://github.com/TheQuib/Factions/issues/7)

| Layer | Description |
|-------|-------------|
| **Battle Map** | A single fight between factions. The winner becomes the region champion. |
| **World Map** | A collection of regions. The faction holding the majority of regions controls the world. |
| **Solar System Map** | A collection of worlds. The faction controlling the majority of worlds controls the system. |
| **Galactic Map** | The top-level view. The faction controlling the most solar systems at the end of the day wins that day. |

### Timed Events

- **10 minutes** — Towers fall
- **20 minutes** — Titans spawn
- **Every 5 minutes** - [Weather Event](#weather-events)

---

## Hero Units

Units gain experience based on the HP of enemies they kill. When a unit accumulates more XP than its own max HP, it levels up.

- Each level grants a **+5% buff to all stats**
- At **level 5**, the unit receives a unique name and a hero ability

---

## Weather Events

Weather occurs every 5 minutes and affects all units on the current battle map. Events are random.

| Event | Effect |
|-------|--------|
| **Frog Rain** | Hostile frogs fall across the map |
| **Blood Rain** | Heals all units |
| **Wildfire** | Sets units on fire (damage over time) |
| **Smog** | Deals slow damage to units inside the cloud |
| **Pestilence** | Gives 10 random units a spreading DOT |
| **Blizzard** | Slows all units |
| **Earthquake** | Damages all non-castle buildings |
| **Madness** | Random units attack friend and foe alike |
| **Mania** | All units stop fighting until the event ends |
| **Midas Rain** | All factions gain gold |
| **Warp Storm** | Units randomly swap positions |
| **Meteor Storm** | 5 random locations are struck by high-damage meteors |
| **Blessings** | 10 random units receive powerful buffs |
| **Divine Wrath** | The two units with the highest HP are killed |

---

## Economy

Each faction generates income through their buildings. Buildings typically provide a gold bonus, and some also provide passive stat buffs to nearby units. Factions use gold to spawn new units.

---

## Buildings

Every faction has access to at least one income building and one or more defensive or utility structures. See the [Factions](Factions) page for each faction's specific buildings and what they do.
