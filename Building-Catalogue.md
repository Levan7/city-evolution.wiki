# Building catalogue

[Wiki home](Home) · [Version notes](Versions-and-Sources)

## On this page

- [14. Building catalog](#14-building-catalog)
- [14.1 Homes](#141-homes)
- [14.2 Food](#142-food)
- [14.3 Services](#143-services)
- [14.4 Streets](#144-streets)
- [14.5 Buses](#145-buses)
- [14.6 Rail](#146-rail)
- [14.7 Metro](#147-metro)
- [14.8 Elevated](#148-elevated)
- [14.9 Freight](#149-freight)
- [14.10 Power](#1410-power)
- [14.11 Mining](#1411-mining)
- [14.12 Industry](#1412-industry)
- [14.13 Land](#1413-land)
- [14.14 Civic](#1414-civic)

---

## 14. Building catalog

Every building in the build menus, grouped by drawer. The original cost, size and unlock tables are carried forward from Preview 34 Hotfix 2. [34.2] Updated details are marked [34.3]. For illustrations of the 101 current build-menu tools, see section [32](Illustrated-Building-Index#32-illustrated-building-and-tool-encyclopedia).

How to read the tables:

- **Base cost** is the price at 0% technology. Classic buildings get **more expensive as technology rises** (section [15.3](Technology-and-Development#153-costs-rise-with-technology)), so the second figure is the price at 100% technology. One figure means the price never changes.
- **Unlocks at** is the technology percentage the building needs (section [15.4](Technology-and-Development#154-what-unlocks-when)).
- **Takes in** and **Puts out / handles** come from the building's inventory rules. Power, water and labor are listed where the building really holds them.
- The Notes column gives the main rule of thumb. Exact daily quantities are in the help page for each building (F1 or the help button).

### 14.1 Homes

Build from the **Homes** drawer. Capacity is people per building before neighborhood development (section [16](Technology-and-Development#16-neighborhoods-land-value-and-development)).

| Building | Size | Base cost → at 100% tech | Unlocks at | Takes in | Puts out / handles | Notes |
|---|---|---|---|---|---|---|
| Home, small | 3×3 | $1,000 → $26,000 | 0% | food, goods, low-voltage power, water | labor, waste | 50 people. The original home. |
| Home, medium | 3×3 | $2,000 → $52,000 | 0% | food, goods, low-voltage power, water | labor, waste | 100 people. |
| Home, large | 3×3 | $4,000 → $104,000 | 0% | food, goods, low-voltage power, water | labor, waste | 200 people. |
| Home, small (dense) | 3×3 | $800 → $20,800 | 30% | food, goods, low-voltage power, water | labor, waste | 100 people. A cheaper, denser design that unlocks at 30% technology. |
| Home, medium (dense) | 3×3 | $1,600 → $41,600 | 30% | food, goods, low-voltage power, water | labor, waste | 200 people. |
| Home, large (dense) | 3×3 | $3,200 → $83,200 | 30% | food, goods, low-voltage power, water | labor, waste | 400 people. |
| Ivory homes (Ivory / blue apartments) | 3×3 | $60,000 | 60% | food, goods, low-voltage power, water | labor, waste | 600 people. Apartment block. |
| Brick homes (Red brick apartments) | 3×3 | $60,000 | 60% | food, goods, low-voltage power, water | labor, waste | 600 people. Apartment block (brick look). |
| Sand homes (Sand / green apartments) | 3×3 | $60,000 | 60% | food, goods, low-voltage power, water | labor, waste | 600 people. Apartment block (sand and green look). |
| Dacha | 3×3 | $4,000 | 4% | food, goods, low-voltage power, water | labor, waste | Starts with room for 70 people. A low-rise home that neighborhoods can grow into. |
| Gothic home | 3×3 | $3,200 | 0–under 25% | food, goods, low-voltage power, water | labor, waste | An early-era home with steep roofs, pointed Gothic windows and space for 80 residents. Place it near roads, markets and water so its residents can reliably obtain supplies and contribute labor. New construction is available before 25% technology; existing historic homes remain in the city after the unlock closes. A Residential district improves desirability when food and water are available and pollution is low. |
| Villa | 3×3 | $16,500 | 14% | food, goods, low-voltage power, water | labor, waste | Starts with room for 90 people. |
| Luxury apts. (Luxury apartments) | 3×3 | $38,000 | 35% | food, goods, low-voltage power, water | labor, waste | Starts with room for 355 people. Appears where transit serves the district. |
| Residential tower (Residential skyscraper) | 3×3 | $79,000 | 62% | food, goods, low-voltage power, water | labor, waste | Starts with room for 680 people. |

### 14.2 Food

Build from the **Food** drawer.

| Building | Size | Base cost → at 100% tech | Unlocks at | Takes in | Puts out / handles | Notes |
|---|---|---|---|---|---|---|
| Market | 2×2 | $100 → $2,600 | 0% | — | local food, goods and raw materials | Spreads food and goods to homes and routes labor and raw materials to local businesses. Its catchment reaches 14 tiles from its edge. [notes] |
| Farm | 4×4 | $1,000 → $21,000 | 0% | labor, waste, low-voltage power, water | food | Food depends on underground water (green tiles). Output changes with the season (section [21](Nature-and-Weather#21-seasons-weather-and-regional-events)). |
| Water Tower (Waterwell) | 2×2 | $1 → $3 | 0% | — | water | Button label: Waterwell. Supplies water along transport. |
| Neighborhood cafe | 1×1 | $3,000 | 2% | food, labor, goods, low-voltage power, water | waste | Needs about four homes per café. Adds happiness and land value nearby. |
| Food hall and bar | 2×2 | $8,000 | 15% | food, labor, goods, low-voltage power, water | waste | Needs about eight homes per hall and more technology than a café. |
| Fishing dock (Fishing station) | 2×2 | $3,400 | 1% | labor | food | Build on a navigable shore. Fish join the food network. Shore pollution hurts the catch. |
| Vineyard | 3×3 | $5,600 | 2% | labor, water | grapes | Grows grapes from labor and water. |
| Winery | 2×2 | $9,500 | 5% | labor, water, grapes | waste, wine | Grapes, water and labor make wine. |
| Sparkling wine (Sparkling wine cellar) | 2×2 | $18,000 | 15% | labor, goods, low-voltage power, wine | waste, sparkling | Wine, goods, labor and power make sparkling wine. Export through a port. |
| Distillery | 2×2 | $12,600 | 8% | labor, low-voltage power, water, grapes | waste, spirits | Grapes, water, labor and power make spirits. Export through a port. |

### 14.3 Services

Build from the **Services** drawer.

| Building | Size | Base cost → at 100% tech | Unlocks at | Takes in | Puts out / handles | Notes |
|---|---|---|---|---|---|---|
| Elementary School | 2×2 | $10,000 → $260,000 | 0.1% | labor, goods | waste | Trains technicians. Adds 2 technology per teaching day; consumes 30 goods and produces 10 waste. |
| University | 3×3 | $20,000 → $520,000 | 15% | labor, goods | waste | Trains engineers. Adds 4 technology per working day; consumes 150 goods and produces 50 waste. |
| Fire Station | 2×2 | $20,000 → $220,000 | 1% | labor, goods | waste | Available once technology reaches 1%. Fires burn out naturally before then. A funded station sends crews anywhere it can reach. Roads speed the response. |
| Hospital (Health Centre) | 2×2 | $100,000 → $300,000 | 11% | labor, goods | waste | Shown as Health Centre. Health cover makes homes more desirable and cuts pollution deaths. |
| Sports Palace | 2×2 | $2,000 → $8,000 | 1.2% | labor, goods | waste | Sport and entertainment for homes. Needs a market in range if it has no road. |
| Police (Police station) | 2×2 | $8,000 | 0% | labor, goods | waste | Staffed stations reduce incident risk. |
| Football stadium (Football Stadium) | 3×3 | $18,000 → $72,000 | 20% | labor, goods | waste | Upkeep $8 a day. Counts as a tourist attraction while it works. Needs waste removed. |
| Hospital (Regional hospital) | 3×3 | $40,000 | 32% | labor, goods, low-voltage power, water | waste | Wider coverage. Build a Health Centre first. |
| Adv. campus (University campus) | 4×4 | $55,000 | 38% | labor, goods, low-voltage power, water | waste | Advanced tier. Needs an existing university and funded education. |

### 14.4 Streets

Build from the **Streets** drawer.

| Building | Size | Base cost → at 100% tech | Unlocks at | Takes in | Puts out / handles | Notes |
|---|---|---|---|---|---|---|
| Track | 1×1 | $1 → $26 | 0% | carries everything | carries everything | Cheapest transport. Lowest capacity. No pollution. |
| Road | 1×1 | $100 → $2,600 | 5% | carries everything | carries everything | Carries more than tracks and pollutes more than rail. |
| EV charging (EV charging station) | 1×1 | $7,800 | 52% | labor, low-voltage power | — | Needs occupied homes on the same paved street network. Earns service revenue from the residents who can reach it. |

### 14.5 Buses

Build from the **Buses** drawer.

| Building | Size | Base cost → at 100% tech | Unlocks at | Takes in | Puts out / handles | Notes |
|---|---|---|---|---|---|---|
| Bus stop | 1×1 | $800 | 0% | labor, low-voltage power | — | Reachable square catchment up to 8 tiles from the edge (section [8.2](Transport-and-Freight#82-buses)). |
| Bus terminal | 2×2 | $7,500 | 0% | labor, low-voltage power | — | Reachable catchment up to 14 tiles from the edge (section [8.2](Transport-and-Freight#82-buses)). |

### 14.6 Rail

Build from the **Rail** drawer.

| Building | Size | Base cost → at 100% tech | Unlocks at | Takes in | Puts out / handles | Notes |
|---|---|---|---|---|---|---|
| Rail | 1×1 | $500 → $5,500 | 4% | carries everything | carries everything | Carries more than roads. Slightly less pollution. Expensive. |
| Passenger railway station | 3×3 | $15,000 | 4% | labor, low-voltage power | — | Rails, bridges and stations unlock together. Walking catchment: 30 tiles from each edge. |

### 14.7 Metro

Build from the **Metro** drawer.

| Building | Size | Base cost → at 100% tech | Unlocks at | Takes in | Puts out / handles | Notes |
|---|---|---|---|---|---|---|
| Underground metro track | 1×1 | $1,000 | 10% | — | — | Underground line. |
| Underground metro station | 1×1 | $18,000 | 10% | labor, low-voltage power | — | Walking catchment: 20 tiles from each edge. |

### 14.8 Elevated

Build from the **Elevated** drawer.

| Building | Size | Base cost → at 100% tech | Unlocks at | Takes in | Puts out / handles | Notes |
|---|---|---|---|---|---|---|
| Elevated metro track | 1×1 | $1,800 | 10% | — | — | Elevated line. |
| Elevated metro station | 2×2 | $22,000 | 10% | labor, low-voltage power | — | Walking catchment: 20 tiles from each edge. |

### 14.9 Freight

Build from the **Freight** drawer.

| Building | Size | Base cost → at 100% tech | Unlocks at | Takes in | Puts out / handles | Notes |
|---|---|---|---|---|---|---|
| Port | 4×4 | $100,000 → $300,000 | 3.5% | labor | all freight goods | Double-click to choose what to import and export (section [19](Industry-and-Trade#19-ports-trade-and-exports)). Can face a river on any side. |
| Freight warehouse | 2×2 | $6,000 | 0% | — | all freight goods | Collects stock and delivers to connected buyers up to 48 transport tiles away. Upkeep $6 a day. |
| Distribution ctr. (Freight distribution center) | 3×3 | $22,000 | 10% | — | all freight goods | Holds 80,000 of each freight good. Local service area reaches 24 tiles beyond its footprint; network search up to 96 transport tiles. [34.3] |
| Delivery hub (Local delivery hub) | 1×1 | $4,000 | 5% | — | food, goods | Small food-and-goods warehouse; network search up to 16 transport tiles. [34.3] |

### 14.10 Power

Build from the **Power** drawer.

| Building | Size | Base cost → at 100% tech | Unlocks at | Takes in | Puts out / handles | Notes |
|---|---|---|---|---|---|---|
| Power Line | 1×1 | $100 → $300 | 5% | carries everything | carries everything | Carries high-voltage power. Crosses under roads, tracks, rail and rivers. |
| Coal Power Station | 4×4 | $100,000 → $600,000 | 5% | labor, coal, fuel gas | high-voltage power | Burns coal. Efficiency rises with technology. Counts as a dirty source for the Clean grid goal (section [22](Nature-and-Weather#22-challenges-and-achievements)). |
| Solar Power Plant | 4×4 | $500,000 → $3,000,000 | 50% | labor | high-voltage power | Output rises with the technology level it was built at. Needs labor. A clean source. |
| Power Substation | 2×2 | $500 → $1,500 | 5% | high-voltage power | low-voltage power | Turns high-voltage power into low-voltage power on adjacent transport. |
| Local windmill | 2×2 | $20,000 → $520,000 | 3% | labor | low-voltage power | Local low-voltage power for homes and farms. |
| Grid turbine (Grid wind turbine) | 2×2 | $20,000 → $520,000 | 45% | labor | high-voltage power | Grid wind turbine. High-voltage output. A clean source. |
| Nuclear power (Nuclear power station) | 4×4 | $120,000 | 75% | labor, water | waste, high-voltage power | A simplified plant with no fuel commodity. Needs labor and water and makes waste. A clean source. |
| Solar farm | 5×5 | $76,000 | 42% | labor | high-voltage power | Utility-scale. Output falls with cloud and darkness. A clean source. |
| Grid battery | 2×2 | $21,000 | 40% | — | — | Stores surplus high-voltage power and releases it into shortages on the same grid (section [18](Power-and-Utilities#18-power-climate-and-the-clean-grid)). |

### 14.11 Mining

Build from the **Mining** drawer.

| Building | Size | Base cost → at 100% tech | Unlocks at | Takes in | Puts out / handles | Notes |
|---|---|---|---|---|---|---|
| Coal Mine | 4×4 | $10,000 → $260,000 | 8.5% | labor | coal | Needs a coal seam. A one-time survey shows the deposits. Digs up to seven tiles beyond its footprint. |
| Ore Mine | 4×4 | $500 → $5,500 | 0% | labor | ore | Supplies potteries and steel works. |
| Gold mine | 2×2 | $11,000 | 2% | labor, water | waste, gold | One-time $3,500 survey. Place the top corner on an orange highlight. |
| Oil well | 2×2 | $19,000 | 8% | labor, low-voltage power | crude oil | One-time $9,500 survey. Place the top corner on a blue highlight. |

### 14.12 Industry

Build from the **Industry** drawer.

| Building | Size | Base cost → at 100% tech | Unlocks at | Takes in | Puts out / handles | Notes |
|---|---|---|---|---|---|---|
| Pottery | 2×2 | $1,000 → $26,000 | 0% | labor, coal, ore | goods | Ore, coal and labor make goods. |
| Blacksmith | 2×2 | $5,000 → $130,000 | 0.3% | labor, coal, steel | goods | Steel and coal make goods. Mostly an early-game building. |
| Textile Mill | 2×2 | $10,000 → $260,000 | 2.5% | food, labor, coal, low-voltage power | goods | Food, coal and labor make goods. Mills eat a lot of food. |
| Light Industry | 3×3 | $20,000 → $520,000 | 16% | labor, ore, steel, low-voltage power, high-voltage power | goods, waste | Ore makes goods. Steel and power raise output. |
| Steel Works | 4×4 | $50,000 → $1,050,000 | 17% | labor, coal, ore, low-voltage power, high-voltage power | steel, waste | Ore, labor and power (or coal) make steel. |
| Technology campus | 3×3 | $35,000 | 25% | labor, steel, low-voltage power, water | goods, waste | Needs a university. Staffing with trained specialists raises its running days. |
| Glass offices (Cyan glass offices) | 3×3 | $85,000 | 60% | labor, low-voltage power, water | goods, waste | Office tower. Its services enter the goods network. |
| Bronze offices (Charcoal / bronze offices) | 3×3 | $85,000 | 60% | labor, low-voltage power, water | goods, waste | Office tower. Its services enter the goods network. |
| Art Deco (Art Deco offices) | 3×3 | $85,000 | 60% | labor, low-voltage power, water | goods, waste | Office tower. Its services enter the goods network. |
| Computer factory | 3×3 | $60,000 | 50% | labor, steel, low-voltage power, water | goods, waste, computers | Steel, labor, water and power make goods and computers. |
| Car factory | 4×4 | $85,000 | 60% | labor, steel, low-voltage power, water | goods, waste | Uses more steel and makes more goods per day than the computer factory. |
| Data center | 3×3 | $98,000 | 64% | labor, low-voltage power, water, computers | waste | Uses computers. Supports research and earns service revenue. |
| Oil refinery | 3×3 | $54,000 | 12% | labor, low-voltage power, water, crude oil | goods, fuel gas | Crude oil makes goods and fuel gas. Send the gas to a connected coal plant to cut its coal needs. |
| Jewelry shop | 2×2 | $8,500 | 3% | labor, gold | goods | Gold and labor make goods. |

### 14.13 Land

Build from the **Land** drawer.

| Building | Size | Base cost → at 100% tech | Unlocks at | Takes in | Puts out / handles | Notes |
|---|---|---|---|---|---|---|
| Park | 1×1 | $1,000 → $26,000 | 0.2% | — | — | Clears pollution nearby. |
| City Park | 1×1 | $125 | 0% | — | — | Drag a rectangle of any size; use the middle mouse button to move the map without leaving the park tool. $125 per tile. Adds trees, paths and a fountain and slowly clears pollution. |
| Land Fill | 4×4 | $10,000 → $260,000 | 0% | — | waste | A rubbish dump (tip). Too much waste at markets is burned and pollutes. |
| Recycling Center | 2×2 | $100,000 → $600,000 | 23.2% | labor, waste, low-voltage power | ore, steel | Turns waste into ore. Can empty filled tips. |
| Forest | 4×4 | $1 → $3 | 0% | waste, water | coal, ore, steel | A forest commune. Coppices wood for charcoal (coal) and a little ore and steel. |
| Wood farm | 3×3 | $4,800 | 1% | labor, water | timber | 18 labor and 12 water per harvest. Makes up to 200 timber every ten days. |
| Sawmill | 2×2 | $6,000 | 3% | labor, timber | goods, waste | Timber and labor make goods. Connect a wood farm. |
| Waste power (Waste-to-energy plant) | 3×3 | $46,000 | 33% | labor, waste | high-voltage power | Waste and labor make high-voltage power. Needs a waste route and a power outlet. |

### 14.14 Civic

Build from the **Civic** drawer.

| Building | Size | Base cost → at 100% tech | Unlocks at | Takes in | Puts out / handles | Notes |
|---|---|---|---|---|---|---|
| Monument | 2×2 | $10,000 → $260,000 | 0% | labor | — | Raises technology growth. Its effect fades to zero as technology nears 40%. |
| City Hall | 4×4 | $15,000 | 0% | — | citizen demands | A ceremonial landmark, limited to one per city. If firefighters cannot respond, the fire still burns out naturally and rebuilding takes 30 game days after the flames end. A Gothic hall built before 25% technology stays historic even after the city advances. Only complete destruction in a public-unrest fire allows it to rebuild in the modern style at 25% technology or higher; an ordinary fire or successful firefighter rescue preserves its architecture. Query it to see approval, police protection, demonstrations and citizen priorities. Poor local police protection can allow even a peaceful demonstration to escalate. The hall produces no goods, income or utilities. |
| Parliament | 4×4 | $65,000 | 60% | — | citizen demands | A modern glass-domed ceremonial landmark, limited to one per city. Query the building to see approval, police protection and citizen priorities. Demonstrations can occur at any approval rating, and weak policing or severe dissatisfaction increases the chance of unrest fires. Fire crews can save it; if ruined, rebuilding takes 30 days after the fire is extinguished. It has no productive or financial bonus. |
| Courthouse | 3×3 | $18,000 | 8% | labor, goods | waste | A staffed judicial institution that improves order and approval, reduces theft risk and helps recover missing municipal funds. Each active court provides capacity for 3,000 residents; the citywide justice coverage is capped at 100%. Per operating day it consumes 4 labor and 1 goods, produces 1 waste and costs $3. Supply it through the local economy and use it alongside funded police; courts do not dispatch patrols. |
| Municipal bank | 3×3 | $30,000 | 20% | labor, goods | waste | A municipal lender which earns interest on a limited simulated loan portfolio and bears default losses. Adjust the annual lending rate (1–25%, initially 5%) in F7 → Law / Bank. High rates above 8%, unemployment and low approval increase default risk; severe stress lowers residential desirability and approval. Net banking receipts or losses enter the treasury. Per operating day the bank consumes 4 labor and 1 goods and produces 1 waste. This is an aggregate model, not individual household loans. |
| Rocket Pad | 4×4 | $700,000 → $2,100,000 | 75% | labor, goods, steel | waste | Five successful unmanned launches are needed before an evacuation. Evacuating ends the game. |
| Church | 3×3 | $6,000 | 0% | labor, goods | — | Takes 2 labor and 1 goods a day. Adds 1 technology a day while open. Raises mood nearby. |
| Airport (Regional airport) | 6×6 | $180,000 | 50% | labor, goods, low-voltage power, water | waste | Each operating day: 60 labor, 30 water, 200 low-voltage power, 20 goods. Makes 4 waste. Planes fly in from off the map. |
| Grand Prix circuit | 6×6 | $140,000 | 40% | labor, goods, low-voltage power, water | waste | Each operating day: 35 labor, 20 water, 100 low-voltage power, 12 goods. Makes 3 waste. Circuit cars race. |
| Amusement park | 3×3 | $25,000 | 20% | labor, goods, low-voltage power, water | waste | Each operating day: 18 labor, 8 water, 40 low-voltage power, 6 goods. |
| Hotel | 2×2 | $14,000 | 15% | food, labor, low-voltage power, water | waste | Earns when visitors arrive (section [20](Industry-and-Trade#20-tourism-airports-and-visitors)). |
| Convention (Convention center) | 4×4 | $54,000 | 30% | labor, goods, low-voltage power, water | waste | Creates visitor demand when staffed and supplied. |
| Museum (City museum) | 3×3 | $21,500 | 16% | labor, goods, low-voltage power | waste | A cultural attraction that brings visitors to hotels. |
| Cinema (Neighborhood cinema) | 2×2 | $11,500 | 10% | labor, goods, low-voltage power, water | waste | Each operating day: 10 labor, 4 water, 22 low-voltage power, 6 goods. |


> Several homes share the in-game name "Residence". They are listed by size and tier above. The second tier ("dense") unlocks at 30% technology, holds twice the people of its same-size starter home, and costs 20% less. [34.2]
