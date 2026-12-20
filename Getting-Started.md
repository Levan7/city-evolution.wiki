# Getting started and controls

[Wiki home](Home) · [Version notes](Versions-and-Sources)

## On this page

- [1. Quick start for a new player](#1-quick-start-for-a-new-player)
- [1.1 What to learn first](#11-what-to-learn-first)
- [2. The screen](#2-the-screen)
- [23. Starting a new world, settings and files](#23-starting-a-new-world-settings-and-files)
- [23.1 Create World](#231-create-world)
- [23.2 Options](#232-options)
- [23.3 Saves and files](#233-saves-and-files)
- [29. Index of keys and places](#29-index-of-keys-and-places)

---

## 1. Quick start for a new player

**Your first objective is a sustainable village, not a big city.** Let the game run after each construction step and inspect supplies before expanding. A starter village gives you an existing settlement to learn from; start without one only when comfortable with the economy.

1. Open **New world**, choose a landscape and size, leave **Start with a village** enabled, then choose **Create World**.
2. Pause and use the Query tool (Esc). Inspect a home, a farm and a market. Check the residents, stocks and shortages; do not assume that a building with an attractive model is working.
3. Establish food and water: a **Farm** with suitable underground water, a **Waterwell** (shown as Water Tower) and a **Market**. Give producers, distributors and homes a connected route. Use cheap **Tracks** at low technology; paved **Road** unlocks at 5%. [34.3]
4. Add housing near supplies and jobs; avoid large vacant developments. When technology reaches 3%, a local windmill becomes available; connect it or another unlocked power source via transport or power lines. Use existing starter power where available.
5. Run the city, then inspect **City Hall (F6) > Overview > All advice (what to fix)**. Address food, water and isolation before adding prestige projects.
6. Open **Budget / public services (F7)** and distinguish current cash from recurring revenue and costs. Keep a cash buffer. Add services and industries only when they can obtain inputs.
7. Save (F12 quicksave or **Menu / Save city**). Pause before major construction and review the finances again after a month of operation.

<img src="https://raw.githubusercontent.com/Levan7/city-evolution/v0.34.3-preview/tests/ui-baselines/1920x1080/new-world.png" alt="Create World — map, landscape and challenge selection" width="560">

*Create World — map, landscape and challenge selection (repository UI regression reference; layout may differ slightly in the current build).*

### 1.1 What to learn first

| If you want to… | First inspect | Then read |
|---|---|---|
| Keep residents alive | Food, water, housing, route access | section [3](Economy-and-Budget#3-the-core-economy) |
| Stop losing money | Last operating balance, taxable activity, service costs | section [4](Economy-and-Budget#4-taxes-and-the-budget-window) |
| Let the city build itself | Mayor mode, work area, pace, reserve | section [9](Mayor-and-Autonomy#9-the-mayor) |
| Fix a factory | Inputs, buyer, freight and skills | sections [7](Economy-and-Budget#7-skills-workers-and-factories) and [8](Transport-and-Freight#8-transport) |
| Connect a neighborhood | Power, transit reporting, route continuity | sections [8](Transport-and-Freight#8-transport) and [18](Power-and-Utilities#18-power-climate-and-the-clean-grid) |
| Grow into a modern city | Technology, skills, land value | sections [15](Technology-and-Development#15-time-technology-and-costs) and [16](Technology-and-Development#16-neighborhoods-land-value-and-development) |

For practical development strategies and examples, see section [30](Strategy-Guide#30-practical-city-development-guides).


## 2. The screen

- **Left column: building categories.** Click a category (Homes, Food, Services, Streets, Buses, Rail, Metro, Elevated, Freight, Power, Mining, Industry, Land, Civic and others) to open its drawer of buildings. Click a building, then click the map to place it. **Esc** cancels the tool.
- **Greyed-out buildings** are not available yet. Hover over them: the tooltip says what is missing, usually a technology level or a cost. [code]
- **Top right:** **Mayor** (the mayor's controls, see section [9](Mayor-and-Autonomy#9-the-mayor)) and **Transport report** (how well transport is working, section [8](Transport-and-Freight#8-transport)).
- **Bottom left: game speed.** Pause, normal, fast, fastest. The Budget and City Hall windows **pause the city** while open, and their title says "CITY PAUSED". [code]
- **Bottom right: the minimap.** Tabs: **Map** (the whole city), **Stats**, **$** (money) and **Eco** (economy). Scroll the mouse wheel over the minimap to zoom. [notes]
- **Status bar** (bottom): the date, the current tool and its cost, and the last message.
- **H** hides or shows building models. [notes]
- **Esc** releases the current tool.

---


## 23. Starting a new world, settings and files

### 23.1 Create World

- **Land size**: use the arrows to pick a map size. New installations start at **Medium-small, 100 × 100**.
- **Landscape**: River delta, Semi-desert, Temperate, Swamp, Barren flatland, Wide estuary or Random landscape. The **Seed** button shows the world seed. **Shuffle** picks a new one. Generated landscapes use the seed.
- **Start with a village** (on by default) begins with the original starter village. **Remove trees** clears the forest.
- **Ready-made cities** (Good Times, Bad Times, Extreme Arid, Extreme Wetland, Beach, Rocket 98) have their own map size.
- The **challenge button** picks a goal (section [22](Nature-and-Weather#22-challenges-and-achievements)).

### 23.2 Options

**Options** has Background Music (volume and track), Sound Effects (volume), Resolution, Map Size and Fullscreen.

### 23.3 Saves and files

- **Autosave** runs every 30 minutes of active play. A separate **month-end** autosave and **quicksave** also exist. **F12** quick-saves and **F9** quick-loads. [34.2]
- Autosave slots carry the city's state in their name, for example `1_Y00011_Tech000_Cash_099K_P00396.gz` means year 11, technology 0%, cash about $99K, population 396. [34.2]
- The current game is kept as `9_currentGameNG.scn.gz`.
- On Linux, saves live in `~/.local/share/lincity-ng/` and settings in `~/.config/lincity-ng.conf`. In the Windows portable package, look in `PortableData\`, where `launch.log` records startup and any crash. [34.2]
- A **crash.log** can record fatal errors next to your saves; stderr shows startup timing lines. Hotfix 3 creates missing configuration/save directories recursively and reports configuration-write failures as warnings instead of aborting. Back up saves before migrating to a new platform or preview. [34.3]

---


## 29. Index of keys and places

**Game keys** [34.2]

| Key | What it does |
|---|---|
| **Esc** | Release the current tool and return to the Query tool. |
| **B** | Toggle the bulldozer. |
| **F1** | Help. |
| **F6** | City Hall. |
| **F7** | Budget / public services. |
| **F9** | Quick load. |
| **F12** | Quick save. |
| **W A S D**, **arrow keys**, **numeric keypad** | Scroll the map. |
| **Numeric keypad + and −** | Zoom in and out. |
| **Enter** | Reset the zoom. |
| **H** | Hide or show tall buildings. |
| **G** | Switch the info panel between inventory and ground. |
| **` (backquote)** | Normal minimap view. |
| **1** to **9**, **0** | Minimap views: starvation, unemployment, power, fire, sports, health, traffic, pollution, coal, commodities (section [17.1](Technology-and-Development#171-minimap-views)). |
| **Mouse wheel** | Zoom the map. [notes] |

**Places**

- **City Hall** (button left of the map or **F6**): Overview, Districts, Plan, Mayor and City Outlook tabs.
- **Budget / public services** (**F7**): taxes, funding and automation.
- **Menu / Save city:** save or quit.
- **Continue city / Load city / Save city / New world:** main menu.
- **Property and redevelopment:** City Hall, City Outlook tab (section [17](Technology-and-Development#17-map-views-and-the-property-window)).

---
