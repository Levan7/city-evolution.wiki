# Industry, mines, ports and tourism

[Wiki home](Home) · [Version notes](Versions-and-Sources)

## On this page

- [12. Industry, mining and power](#12-industry-mining-and-power)
- [19. Ports, trade and exports](#19-ports-trade-and-exports)
- [19.1 Choosing what to trade](#191-choosing-what-to-trade)
- [19.2 Prices](#192-prices)
- [19.3 Tips](#193-tips)
- [20. Tourism, airports and visitors](#20-tourism-airports-and-visitors)
- [20.1 Attractions and visitor demand](#201-attractions-and-visitor-demand)
- [20.2 Airport and circuit](#202-airport-and-circuit)
- [20.3 The Tourist destination achievement](#203-the-tourist-destination-achievement)

---

## 12. Industry, mining and power

> Exact costs, sizes, unlock levels and inputs for every building are in the catalog in section [14](Building-Catalogue#14-building-catalog). [34.2]

- **Mines** (Mining category): ore and coal mines. They need roads and workers.
- **Industry:** light industry (goods) and heavy industry (steel). Factories need skilled staff to reach full speed (section [7](Economy-and-Budget#7-skills-workers-and-factories)).
- **Power:** coal power, wind power and windmills, solar, and substations. Power is distributed through a connected grid of suitable transport and power lines, with voltage conversion and losses (section [18](Power-and-Utilities#18-power-climate-and-the-clean-grid)). A building with no power gets a lightning warning.
- **Ports** (Trade) export goods and import needed materials. Warehouses feed ports. [notes]

**Lightning warnings** appear over buildings that need electricity, including factories and substations. Roads and unpowered bus stops do not get warnings. [notes]

---


## 19. Ports, trade and exports

A **Port** (Freight drawer, 4×4, $100,000, 3.5% technology) trades with the outside world. Double-click it to open **Foreign Trade**. [34.2]

<img src="https://raw.githubusercontent.com/Levan7/city-evolution/v0.34.3-preview/tests/ui-baselines/1920x1080/port-trade.png" alt="Foreign Trade — product import/export controls" width="560">

*Foreign Trade — product import/export controls (repository UI regression reference; layout may differ slightly in the current build).*

### 19.1 Choosing what to trade

- The window lists every product with an **Import** box and an **Export** box. **Select one direction per product.**
- Products: food, coal, ore, goods, steel, grid power, timber, grapes, wine, sparkling wine, spirits, computers, gold and crude oil.
- A product shown **red** has foreign trade **closed until next year**. [34.2]
- The **History** button opens the **trade history** for the port, with cargo broken down by product.
- Each port holds up to 400 units of each newer product, and trades grid power up to a high capacity.

### 19.2 Prices

Each product has a **base price weight**. The weights below are the game's own constants. Higher means more valuable. [34.2]

| Product | Weight | Product | Weight |
|---|---|---|---|
| Food | 1 | Wine | 12 |
| Ore | 1 | Spirits | 18 |
| Goods | 3 | Crude oil | 24 |
| Timber | 4 | Computers | 25 |
| Grapes | 4 | Sparkling wine | 30 |
| Coal | 50 | Gold | 80 |
| Grid power | 2 | Steel | 100 |

- Prices **move every month**. The month's quote is **80% to 120%** of the base price, chosen from the month and the world's seed, so different worlds see different prices.
- **Exports**: a port ships **half of what it holds** of an exportable product once its stock reaches about 1/15 of its capacity, and earns the quote for each unit.
- **Imports** cost the quote plus a **10% markup**, scaled by the import cost setting. A port **skips an import the city cannot afford**. It never forces the treasury past its credit limit. [34.2]
- Export earnings count toward the *Export port economy* goal (section [22](Nature-and-Weather#22-challenges-and-achievements)).

### 19.3 Tips

- **Ship finished goods, not raw ore.** Steel, computers, spirits and gold pay far more per unit than food or ore.
- Connect the port to a **warehouse** (section [8.5](Transport-and-Freight#85-freight-and-warehouses)) so freight reaches it without clogging the streets.
- Watch the red products: a closed product cannot change direction until next year.


## 20. Tourism, airports and visitors

### 20.1 Attractions and visitor demand

The game counts **attractions**. These count only while they are **working**: Grand Prix circuits, amusement parks, cinemas, museums, convention centers and the Football Stadium. A **City Park** also counts when its tile land value is at least 60 and a road is within 12 tiles. **Airports** and **hotels** are counted separately. [34.2]

> **Visitor demand** = 0 if there are no attractions. Otherwise it is the smaller of **40** and: **2 × attractions + 5 × airports + the number of working food halls (never more than the attraction count)**. [34.2]

- A **Hotel** (Civic drawer, 15% technology) earns when visitors arrive.
- **Food halls** are the hospitality that adds to visitor demand. The Property window can also propose converting an idle factory into a hotel (section [16.5](Technology-and-Development#165-redeveloping-idle-factories)).

### 20.2 Airport and circuit

| | Regional airport | Grand Prix circuit |
|---|---|---|
| Size | 6×6 | 6×6 |
| Cost | $180,000 | $140,000 |
| Unlocks at | 50% | 40% |
| Needs each operating day | 60 labor, 30 water, 200 low-voltage power, 20 goods | 35 labor, 20 water, 100 low-voltage power, 12 goods |
| Makes | 4 waste | 3 waste |

They need road or rail access. Planes arrive from off the map, and circuit cars race around the track. Their receipts appear on separate lines in the finance panel. [34.2]

### 20.3 The Tourist destination achievement

You unlock **Tourist destination** when the city has a hotel, an airport and at least two attractions. [34.2]
