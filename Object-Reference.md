# Object Reference

> **Historical reference — Preview 29.** For current Preview 34 Hotfix 3, see the [illustrated building encyclopedia](Illustrated-Building-Index), [building catalogue](Building-Catalogue) and [current player wiki](Home). The detailed object IDs, operating recipes and storage values below are retained from the earlier version. Verify any numbers against your installed version.

[Home](Home) · [Troubleshooting](Troubleshooting)

Covers **all 93 registered construction types** in the City Evolution Preview 29 update with permanent gold and oil deposits. Reference commit [`c94e075`](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/CHANGELOG.md). Object IDs are stable lookup keys for the data and simulation.

**Tech** is the minimum city technology shown as a percentage. Placement, cash and prerequisite checks may also apply. **Base cost** is before technology scaling. When a cost multiplier is listed, the game calculates the displayed charge as base cost × (1 + multiplier × technology fraction), rounded down. **Footprint** is in map tiles. Bridge and layer costs are per tile. City Park charges per tile of its drawn area.

**Stock tables** come from the registered construction groups. Capacity is a storage limit in game units. Accepts and supplies describe registered exchange directions. Settings at individual markets and ports, local routes and operating policies can change effective movement. Some buildings store or convert power through separate grid logic. **Read the operating notes and recipe first.** Several objects accept optional inputs or just forward existing stock. Recipes are per successful batch or operating day as stated. Output can vary with weather, local conditions, staffing or demand.

**Homes** · [Residence 1](#object-4) · [Residence 2](#object-36) · [Residence 3](#object-37) · [Residence 4](#object-38) · [Residence 5](#object-39) · [Residence 6](#object-40) · [Ivory / blue apartments](#object-64) · [Red brick apartments](#object-65) · [Sand / green apartments](#object-66)

**Food** · [Farm](#object-5) · [Market](#object-6) · [Water Tower](#object-41) · [Neighborhood cafe](#object-53) · [Food hall and bar](#object-54) · [Fishing station](#object-79) · [Vineyard](#object-93) · [Winery](#object-94) · [Sparkling wine cellar](#object-95) · [Distillery](#object-96)

**Services** · [University](#object-13) · [Hospital (Health centre)](#object-22) · [Elementary School](#object-26) · [Fire Station](#object-30) · [Basketball Court](#object-31) · [Police station](#object-63) · [Football Stadium](#object-70) · [Regional hospital](#object-88) · [University campus](#object-89)

**Streets** · [Dirt track](#object-7) · [Paved road](#object-11) · [Track (Bridge)](#object-46) · [Road (Bridge)](#object-47) · [EV charging station](#object-85)

**Buses** · [Bus stop](#object-55) · [Bus terminal](#object-56)

**Rail** · [Railway](#object-9) · [Rail (Bridge)](#object-48) · [Passenger railway station](#object-57)

**Metro** · [Underground metro station](#object-58) · [Underground metro track](#object-60)

**Elevated** · [Elevated metro station](#object-59) · [Elevated metro track](#object-61)

**Freight** · [Port](#object-17) · [Freight warehouse](#object-51) · [Freight distribution center](#object-71) · [Local delivery hub](#object-87)

**Power** · [Power Line](#object-1) · [Solar Power Plant](#object-2) · [Power Substation](#object-3) · [Coal Power Station](#object-10) · [Local windmill](#object-24) · [Grid wind turbine](#object-49) · [Nuclear power station](#object-74) · [Solar farm](#object-82) · [Grid battery](#object-83)

**Mining** · [Coal Mine](#object-8) · [Ore Mine](#object-15) · [Gold mine](#object-97) · [Oil well](#object-98)

**Industry** · [Light Industry](#object-12) · [Steel Works](#object-18) · [Blacksmith](#object-27) · [Textile Mill](#object-28) · [Pottery](#object-29) · [Technology campus](#object-52) · [Cyan glass offices](#object-67) · [Charcoal / bronze offices](#object-68) · [Art Deco offices](#object-69) · [Computer factory](#object-72) · [Car factory](#object-73) · [Data center](#object-86) · [Oil refinery](#object-99) · [Jewelry shop](#object-100)

**Land** · [Forest (Commune)](#object-14) · [Landfill](#object-16) · [Park](#object-19) · [Recycling Center](#object-20) · [Park (Pond)](#object-50) · [City Park](#object-75) · [Wood farm](#object-80) · [Sawmill](#object-81) · [Waste-to-energy plant](#object-84)

**Civic** · [Rocket Pad](#object-23) · [Monument](#object-25) · [Church](#object-62) · [Regional airport](#object-76) · [Grand Prix circuit](#object-77) · [Amusement park](#object-78) · [Hotel](#object-90) · [Convention center](#object-91) · [City museum](#object-92)

**Simulation** · [Shanty Town](#object-33) · [Fire incident](#object-34)

## Homes

<a name="object-4"></a>

### Residence 1 · ID 4

**Tech** 0% · **Base cost** $1,000 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 3 × 3

Turns an occupied home into a source of Labor. Food and Water support residents, Goods and low voltage support living conditions, and Waste needs an outlet. Check the local market, household stock, occupancy and commuting routes. Citywide stock alone cannot feed an isolated home.

Base residential population limit **50**. Actual occupancy depends on the city and the building's conditions.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 1,000 | Yes | — |
| Labor | 1,000 | — | Yes |
| Goods | 500 | Yes | — |
| Waste | 300 | — | Yes |
| Low voltage | 3,600 | Yes | — |
| Water | 1,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/residence.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/residential.xml)

<a name="object-36"></a>

### Residence 2 · ID 36

**Tech** 0% · **Base cost** $2,000 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 3 × 3

Turns an occupied home into a source of Labor. Food and Water support residents, Goods and low voltage support living conditions, and Waste needs an outlet. Check the local market, household stock, occupancy and commuting routes. Citywide stock alone cannot feed an isolated home.

Base residential population limit **100**. Actual occupancy depends on the city and the building's conditions.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 2,000 | Yes | — |
| Labor | 2,000 | — | Yes |
| Goods | 1,000 | Yes | — |
| Waste | 600 | — | Yes |
| Low voltage | 6,600 | Yes | — |
| Water | 2,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/residence.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/residential.xml)

<a name="object-37"></a>

### Residence 3 · ID 37

**Tech** 0% · **Base cost** $4,000 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 3 × 3

Turns an occupied home into a source of Labor. Food and Water support residents, Goods and low voltage support living conditions, and Waste needs an outlet. Check the local market, household stock, occupancy and commuting routes. Citywide stock alone cannot feed an isolated home.

Base residential population limit **200**. Actual occupancy depends on the city and the building's conditions.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 4,000 | Yes | — |
| Labor | 4,000 | — | Yes |
| Goods | 2,000 | Yes | — |
| Waste | 1,200 | — | Yes |
| Low voltage | 12,600 | Yes | — |
| Water | 4,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/residence.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/residential.xml)

<a name="object-38"></a>

### Residence 4 · ID 38

**Tech** 30% · **Base cost** $800 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 3 × 3

Turns an occupied home into a source of Labor. Food and Water support residents, Goods and low voltage support living conditions, and Waste needs an outlet. Check the local market, household stock, occupancy and commuting routes. Citywide stock alone cannot feed an isolated home.

Base residential population limit **100**. Actual occupancy depends on the city and the building's conditions.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 2,000 | Yes | — |
| Labor | 2,000 | — | Yes |
| Goods | 1,000 | Yes | — |
| Waste | 600 | — | Yes |
| Low voltage | 6,600 | Yes | — |
| Water | 2,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/residence.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/residential.xml)

<a name="object-39"></a>

### Residence 5 · ID 39

**Tech** 30% · **Base cost** $1,600 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 3 × 3

Turns an occupied home into a source of Labor. Food and Water support residents, Goods and low voltage support living conditions, and Waste needs an outlet. Check the local market, household stock, occupancy and commuting routes. Citywide stock alone cannot feed an isolated home.

Base residential population limit **200**. Actual occupancy depends on the city and the building's conditions.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 4,000 | Yes | — |
| Labor | 4,000 | — | Yes |
| Goods | 2,000 | Yes | — |
| Waste | 1,200 | — | Yes |
| Low voltage | 12,600 | Yes | — |
| Water | 4,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/residence.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/residential.xml)

<a name="object-40"></a>

### Residence 6 · ID 40

**Tech** 30% · **Base cost** $3,200 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 3 × 3

Turns an occupied home into a source of Labor. Food and Water support residents, Goods and low voltage support living conditions, and Waste needs an outlet. Check the local market, household stock, occupancy and commuting routes. Citywide stock alone cannot feed an isolated home.

Base residential population limit **400**. Actual occupancy depends on the city and the building's conditions.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 8,000 | Yes | — |
| Labor | 8,000 | — | Yes |
| Goods | 4,000 | Yes | — |
| Waste | 2,400 | — | Yes |
| Low voltage | 24,600 | Yes | — |
| Water | 8,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/residence.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/residential.xml)

<a name="object-64"></a>

### Ivory / blue apartments · ID 64

**Tech** 60% · **Base cost** $60,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 3 × 3

Turns an occupied home into a source of Labor. Food and Water support residents, Goods and low voltage support living conditions, and Waste needs an outlet. Check the local market, household stock, occupancy and commuting routes. Citywide stock alone cannot feed an isolated home.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 8,000 | Yes | — |
| Labor | 8,000 | — | Yes |
| Goods | 4,000 | Yes | — |
| Waste | 2,400 | — | Yes |
| Low voltage | 24,600 | Yes | — |
| Water | 8,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/residence.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/ivory-homes.xml)

<a name="object-65"></a>

### Red brick apartments · ID 65

**Tech** 60% · **Base cost** $60,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 3 × 3

Turns an occupied home into a source of Labor. Food and Water support residents, Goods and low voltage support living conditions, and Waste needs an outlet. Check the local market, household stock, occupancy and commuting routes. Citywide stock alone cannot feed an isolated home.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 8,000 | Yes | — |
| Labor | 8,000 | — | Yes |
| Goods | 4,000 | Yes | — |
| Waste | 2,400 | — | Yes |
| Low voltage | 24,600 | Yes | — |
| Water | 8,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/residence.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/brick-homes.xml)

<a name="object-66"></a>

### Sand / green apartments · ID 66

**Tech** 60% · **Base cost** $60,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 3 × 3

Turns an occupied home into a source of Labor. Food and Water support residents, Goods and low voltage support living conditions, and Waste needs an outlet. Check the local market, household stock, occupancy and commuting routes. Citywide stock alone cannot feed an isolated home.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 8,000 | Yes | — |
| Labor | 8,000 | — | Yes |
| Goods | 4,000 | Yes | — |
| Waste | 2,400 | — | Yes |
| Low voltage | 24,600 | Yes | — |
| Water | 8,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/residence.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/sand-homes.xml)

## Food

<a name="object-5"></a>

### Farm · ID 5

**Tech** 0% · **Base cost** $1,000 · **Cost multiplier** 20 · **Cash required** no · **Footprint** 4 × 4

Produces Food with Labor. Irrigation and electricity affect output, and the farm can use Waste. If Food inventory is full, connect a staffed market, warehouse or other receiving endpoint before adding farms.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 11,000 | — | Yes |
| Labor | 260 | Yes | — |
| Waste | 120 | Yes | — |
| Low voltage | 1,000 | Yes | — |
| Water | 16,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/organic_farm.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/farm.xml)

<a name="object-6"></a>

### Market · ID 6

**Tech** 0% · **Base cost** $100 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 2 × 2

Distributes existing stock and Labor to local partners. Staff it and verify receive and supply settings for each item. Radius is 14 tiles, subject to actual partners and routing. Warehouses can replenish the market. A market can be short of Food while the city has a full farm elsewhere.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 262,144 | Yes | Yes |
| Labor | 76,800 | Yes | Yes |
| Coal | 8,192 | Yes | Yes |
| Goods | 204,800 | Yes | Yes |
| Ore | 131,072 | Yes | Yes |
| Steel | 4,096 | Yes | Yes |
| Waste | 76,800 | Yes | Yes |
| Water | 524,288 | Yes | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/market.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/market.xml)

<a name="object-41"></a>

### Water Tower · ID 41

**Tech** 0% · **Base cost** $1 · **Cost multiplier** 2 · **Cash required** no · **Footprint** 2 × 2

The Water Tower is the water-well tool. Choose buildable tiles with underground water and connect consumers. Groundwater at the source and Water as routed stock are separate concepts.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Water | 32,000 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/waterwell.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/waterwell.xml)

<a name="object-53"></a>

### Neighborhood cafe · ID 53

**Tech** 2% · **Base cost** $3,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 1 × 1

Creates local amenity and service revenue from Food, Goods, Water, Labor and low voltage. Demand requires four housing buildings per cafe or eight per food hall. Keep Waste moving.

**Operating recipe** — 4 Labor + 3 Water + 1 low-voltage power + 10 Food + 2 Goods → 1 Waste and $12 gross service revenue.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 4,000 | Yes | — |
| Labor | 2,000 | Yes | — |
| Goods | 2,000 | Yes | — |
| Waste | 2,000 | — | Yes |
| Low voltage | 4,000 | Yes | — |
| Water | 2,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/city_business.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/cafe.xml)

<a name="object-54"></a>

### Food hall and bar · ID 54

**Tech** 15% · **Base cost** $8,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 2 × 2

Creates local amenity and service revenue from Food, Goods, Water, Labor and low voltage. Demand requires four housing buildings per cafe or eight per food hall. Keep Waste moving.

**Operating recipe** — 8 Labor + 6 Water + 5 low-voltage power + 20 Food + 8 Goods → 3 Waste and $22 gross service revenue.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 4,000 | Yes | — |
| Labor | 2,000 | Yes | — |
| Goods | 2,000 | Yes | — |
| Waste | 2,000 | — | Yes |
| Low voltage | 4,000 | Yes | — |
| Water | 2,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/city_business.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/foodhall.xml)

<a name="object-79"></a>

### Fishing station · ID 79

**Tech** 1% · **Base cost** $3,400 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 2 × 2

Needs a navigable shoreline and transport access. Uses 22 Labor to land up to 144 Food every four days. Check pollution, flood exposure, staffing and a buyer such as a market.

**Operating recipe** — 22 Labor → 144 Food per batch every 4 days.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 1,728 | — | Yes |
| Labor | 660 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/fishing-station.xml)

<a name="object-93"></a>

### Vineyard · ID 93

**Tech** 2% · **Base cost** $5,600 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 3 × 3

Uses 20 Labor and 16 Water to harvest 112 Grapes every seven days. Connect a Winery, Distillery or export port. Inland vineyards avoid the regional flood output penalty.

**Operating recipe** — 20 Labor + 16 Water → 112 Grapes per batch every 7 days.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 600 | Yes | — |
| Water | 480 | Yes | — |
| Grapes | 1,344 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/city-vineyard.xml)

<a name="object-94"></a>

### Winery · ID 94

**Tech** 5% · **Base cost** $9,500 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 2 × 2

Uses 15 Labor, 14 Grapes and 6 Water to make 10 Wine and 1 Waste. Connect a vineyard and a wine buyer, sparkling cellar or port.

**Operating recipe** — 15 Labor + 14 Grapes + 6 Water → 10 Wine + 1 Waste per batch.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 450 | Yes | — |
| Waste | 12 | — | Yes |
| Water | 180 | Yes | — |
| Grapes | 420 | Yes | — |
| Wine | 120 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/city-winery.xml)

<a name="object-95"></a>

### Sparkling wine cellar · ID 95

**Tech** 15% · **Base cost** $18,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 2 × 2

Every three days uses 22 Labor, 20 Wine, 4 Goods and 22 low-voltage power to make 16 Sparkling and 2 Waste. Stock a whole batch and connect export or storage.

**Operating recipe** — 22 Labor + 20 Wine + 4 Goods + 22 low-voltage power → 16 Sparkling + 2 Waste per batch every 3 days.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 660 | Yes | — |
| Goods | 120 | Yes | — |
| Waste | 24 | — | Yes |
| Low voltage | 660 | Yes | — |
| Wine | 600 | Yes | — |
| Sparkling | 192 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/sparkling-cellar.xml)

<a name="object-96"></a>

### Distillery · ID 96

**Tech** 8% · **Base cost** $12,600 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 2 × 2

Uses 18 Labor, 12 Grapes, 10 Water and 24 low-voltage power to produce 8 Spirits and 2 Waste. Check grapes and power separately.

**Operating recipe** — 18 Labor + 12 Grapes + 10 Water + 24 low-voltage power → 8 Spirits + 2 Waste per batch.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 540 | Yes | — |
| Waste | 24 | — | Yes |
| Low voltage | 720 | Yes | — |
| Water | 300 | Yes | — |
| Grapes | 360 | Yes | — |
| Spirits | 96 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/city-distillery.xml)

## Services

<a name="object-13"></a>

### University · ID 13

**Tech** 15% · **Base cost** $20,000 · **Cost multiplier** 25 · **Cash required** yes · **Footprint** 3 × 3

Each university requires four elementary schools citywide, including previously built universities in the ratio. Working universities use Labor and Goods, produce Waste, train engineers and advance research. Inspect staffing and education funding when progress stalls.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 5,000 | Yes | — |
| Goods | 15,000 | Yes | — |
| Waste | 5,000 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/university.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/university.xml)

<a name="object-22"></a>

### Hospital (Health centre) · ID 22

**Tech** 11% · **Base cost** $100,000 · **Cost multiplier** 2 · **Cash required** no · **Footprint** 2 × 2

The 2×2 Hospital is the legacy health centre. Labor and Goods support service, and the health budget must fund it. Plan a route to occupied housing and calls. It qualifies as the prerequisite for a Regional hospital.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 120 | Yes | — |
| Goods | 800 | Yes | — |
| Waste | 266 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/health_centre.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/health.xml)

<a name="object-26"></a>

### Elementary School · ID 26

**Tech** 0.1% · **Base cost** $10,000 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 2 × 2

Consumes Labor and Goods, produces Waste and provides education. Staff and fund it to train technicians. Four schools per university satisfy the university construction rule.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 4,000 | Yes | — |
| Goods | 1,500 | Yes | — |
| Waste | 500 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/school.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/school.xml)

<a name="object-30"></a>

### Fire Station · ID 30

**Tech** 2.2% · **Base cost** $20,000 · **Cost multiplier** 10 · **Cash required** no · **Footprint** 2 × 2

Uses Labor and Goods for fire protection. A funded station can dispatch crews. Roads speed up response, and water crossings need a traversable route.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 120 | Yes | — |
| Goods | 60 | Yes | — |
| Waste | 20 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/firestation.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/firestation.xml)

<a name="object-31"></a>

### Basketball Court · ID 31

**Tech** 1.2% · **Base cost** $2,000 · **Cost multiplier** 3 · **Cash required** no · **Footprint** 2 × 2

Provides neighborhood recreation when staffed and supplied with Goods. Put the venue near occupied housing and check its supply and coverage. Stadium and court use distinct footprints, costs and unlocks.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 160 | Yes | — |
| Goods | 60 | Yes | — |
| Waste | 20 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/cricket.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/cricket.xml)

<a name="object-63"></a>

### Police station · ID 63

**Tech** 0% · **Base cost** $8,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 2 × 2

Provides funded police service using Labor and Goods and generating Waste. Connect occupied areas and keep a passable route to incidents.

**Operating recipe** — 4 Labor + 1 Goods → 1 Waste and police service on funded operating days.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 2,000 | Yes | — |
| Goods | 4,000 | Yes | — |
| Waste | 1,000 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/civic_buildings.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/police.xml)

<a name="object-70"></a>

### Football Stadium · ID 70

**Tech** 20% · **Base cost** $18,000 · **Cost multiplier** 3 · **Cash required** no · **Footprint** 3 × 3

Provides neighborhood recreation when staffed and supplied with Goods. Put the venue near occupied housing and check its supply and coverage. Stadium and court use distinct footprints, costs and unlocks.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 160 | Yes | — |
| Goods | 60 | Yes | — |
| Waste | 20 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/cricket.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/football-stadium.xml)

<a name="object-88"></a>

### Regional hospital · ID 88

**Tech** 32% · **Base cost** $40,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 3 × 3

Requires an existing health centre and funded healthcare. Staff it and supply Goods, Water and low voltage. It provides health coverage when operating and needs capacity for Waste.

**Operating recipe** — 48 Labor + 20 Goods + 30 Water + 110 low-voltage power → 5 Waste per batch.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 1,440 | Yes | — |
| Goods | 600 | Yes | — |
| Waste | 60 | — | Yes |
| Low voltage | 3,300 | Yes | — |
| Water | 900 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/regional-hospital.xml)

<a name="object-89"></a>

### University campus · ID 89

**Tech** 38% · **Base cost** $55,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 4 × 4

Requires an existing university and funded education. Uses Labor, Goods, Water and low voltage, generates Waste, advances research and adds skilled-training capacity. Distinct from the industrial Technology campus.

**Operating recipe** — 48 Labor + 18 Goods + 20 Water + 100 low-voltage power → 3 Waste per batch.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 1,440 | Yes | — |
| Goods | 540 | Yes | — |
| Waste | 36 | — | Yes |
| Low voltage | 3,000 | Yes | — |
| Water | 600 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/university-campus.xml)

## Streets

<a name="object-7"></a>

### Dirt track · ID 7

**Tech** 0% · **Base cost** $1 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 1 × 1

Moves local commodities and supports buses. Keep both endpoints on the same connected route. Paved roads carry more and let crews move faster. A railway intersection or nearby rail line does not automatically create a freight transfer.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 2,048 | Yes | Yes |
| Labor | 1,024 | Yes | Yes |
| Coal | 64 | Yes | Yes |
| Goods | 2,048 | Yes | Yes |
| Ore | 4,096 | Yes | Yes |
| Steel | 128 | Yes | Yes |
| Waste | 1,024 | Yes | Yes |
| Low voltage | 2,048 | Yes | Yes |
| Water | 4,096 | Yes | Yes |
| Timber | 2,048 | Yes | Yes |
| Grapes | 2,048 | Yes | Yes |
| Wine | 2,048 | Yes | Yes |
| Sparkling | 2,048 | Yes | Yes |
| Spirits | 2,048 | Yes | Yes |
| Computers | 2,048 | Yes | Yes |
| Gold | 2,048 | Yes | Yes |
| Crude oil | 2,048 | Yes | Yes |
| Fuel gas | 2,048 | Yes | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/track_road_rail.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/track.xml)

<a name="object-11"></a>

### Paved road · ID 11

**Tech** 5% · **Base cost** $100 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 1 × 1

Moves local commodities and supports buses. Keep both endpoints on the same connected route. Paved roads carry more and let crews move faster. A railway intersection or nearby rail line does not automatically create a freight transfer.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 8,192 | Yes | Yes |
| Labor | 5,120 | Yes | Yes |
| Coal | 512 | Yes | Yes |
| Goods | 10,240 | Yes | Yes |
| Ore | 16,384 | Yes | Yes |
| Steel | 512 | Yes | Yes |
| Waste | 5,120 | Yes | Yes |
| Low voltage | 8,192 | Yes | Yes |
| Water | 16,384 | Yes | Yes |
| Timber | 10,240 | Yes | Yes |
| Grapes | 10,240 | Yes | Yes |
| Wine | 10,240 | Yes | Yes |
| Sparkling | 10,240 | Yes | Yes |
| Spirits | 10,240 | Yes | Yes |
| Computers | 10,240 | Yes | Yes |
| Gold | 10,240 | Yes | Yes |
| Crude oil | 10,240 | Yes | Yes |
| Fuel gas | 10,240 | Yes | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/track_road_rail.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/road.xml)

<a name="object-46"></a>

### Track (Bridge) · ID 46

**Tech** 0% · **Base cost** $500 · **Cost multiplier** 2 · **Cash required** no · **Footprint** 1 × 1

Bridge variant placed with the matching surface transport tool across water. Join it to the matching network on both banks. Check the higher per-tile bridge cost before laying a long crossing.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 2,048 | Yes | Yes |
| Labor | 1,024 | Yes | Yes |
| Coal | 64 | Yes | Yes |
| Goods | 2,048 | Yes | Yes |
| Ore | 4,096 | Yes | Yes |
| Steel | 128 | Yes | Yes |
| Waste | 1,024 | Yes | Yes |
| Low voltage | 2,048 | Yes | Yes |
| Water | 4,096 | Yes | Yes |
| Timber | 2,048 | Yes | Yes |
| Grapes | 2,048 | Yes | Yes |
| Wine | 2,048 | Yes | Yes |
| Sparkling | 2,048 | Yes | Yes |
| Spirits | 2,048 | Yes | Yes |
| Computers | 2,048 | Yes | Yes |
| Gold | 2,048 | Yes | Yes |
| Crude oil | 2,048 | Yes | Yes |
| Fuel gas | 2,048 | Yes | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/track_road_rail.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/track.xml)

<a name="object-47"></a>

### Road (Bridge) · ID 47

**Tech** 5% · **Base cost** $50,000 · **Cost multiplier** 2 · **Cash required** no · **Footprint** 1 × 1

Bridge variant placed with the matching surface transport tool across water. Join it to the matching network on both banks. Check the higher per-tile bridge cost before laying a long crossing.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 8,192 | Yes | Yes |
| Labor | 5,120 | Yes | Yes |
| Coal | 512 | Yes | Yes |
| Goods | 10,240 | Yes | Yes |
| Ore | 16,384 | Yes | Yes |
| Steel | 512 | Yes | Yes |
| Waste | 5,120 | Yes | Yes |
| Low voltage | 8,192 | Yes | Yes |
| Water | 16,384 | Yes | Yes |
| Timber | 10,240 | Yes | Yes |
| Grapes | 10,240 | Yes | Yes |
| Wine | 10,240 | Yes | Yes |
| Sparkling | 10,240 | Yes | Yes |
| Spirits | 10,240 | Yes | Yes |
| Computers | 10,240 | Yes | Yes |
| Gold | 10,240 | Yes | Yes |
| Crude oil | 10,240 | Yes | Yes |
| Fuel gas | 10,240 | Yes | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/track_road_rail.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/road.xml)

<a name="object-85"></a>

### EV charging station · ID 85

**Tech** 52% · **Base cost** $7,800 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 1 × 1

Consumes 4 Labor and 90 low-voltage units per operating day and earns service revenue. Needs a paved-road connection to occupied homes nearby. A busy industrial corridor alone provides no residential demand.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 120 | Yes | — |
| Low voltage | 2,700 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/ev-charging.xml)

## Buses

<a name="object-55"></a>

### Bus stop · ID 55

**Tech** 0% · **Base cost** $800 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 1 × 1

Staffed bus service uses a continuous road or dirt-track corridor with a usable second stop. Walking reach is up to 8 tiles for stops and 14 for terminals. Stops handle 200 trips per month, terminals 1,000. Bus operations use 2 Labor per day with zero power requirement. Check endpoint demand, route, staffing and capacity separately.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 2,000 | Yes | — |
| Low voltage | 4,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/public_transport.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/bus-stop.xml)

<a name="object-56"></a>

### Bus terminal · ID 56

**Tech** 0% · **Base cost** $7,500 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 2 × 2

Staffed bus service uses a continuous road or dirt-track corridor with a usable second stop. Walking reach is up to 8 tiles for stops and 14 for terminals. Stops handle 200 trips per month, terminals 1,000. Bus operations use 2 Labor per day with zero power requirement. Check endpoint demand, route, staffing and capacity separately.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 2,000 | Yes | — |
| Low voltage | 4,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/public_transport.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/bus-terminal.xml)

## Rail

<a name="object-9"></a>

### Railway · ID 9

**Tech** 4% · **Base cost** $500 · **Cost multiplier** 10 · **Cash required** no · **Footprint** 1 × 1

Supports passenger railway stations and rail cargo. Lay a continuous rail route. Use a warehouse with access to both modes for modeled road–rail freight transfer.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 32,768 | Yes | Yes |
| Labor | 25,600 | Yes | Yes |
| Coal | 4,096 | Yes | Yes |
| Goods | 51,200 | Yes | Yes |
| Ore | 65,536 | Yes | Yes |
| Steel | 2,048 | Yes | Yes |
| Waste | 25,600 | Yes | Yes |
| Low voltage | 32,768 | Yes | Yes |
| Water | 65,536 | Yes | Yes |
| Timber | 51,200 | Yes | Yes |
| Grapes | 51,200 | Yes | Yes |
| Wine | 51,200 | Yes | Yes |
| Sparkling | 51,200 | Yes | Yes |
| Spirits | 51,200 | Yes | Yes |
| Computers | 51,200 | Yes | Yes |
| Gold | 51,200 | Yes | Yes |
| Crude oil | 51,200 | Yes | Yes |
| Fuel gas | 51,200 | Yes | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/track_road_rail.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/rail.xml)

<a name="object-48"></a>

### Rail (Bridge) · ID 48

**Tech** 4% · **Base cost** $250,000 · **Cost multiplier** 2 · **Cash required** no · **Footprint** 1 × 1

Bridge variant placed with the matching surface transport tool across water. Join it to the matching network on both banks. Check the higher per-tile bridge cost before laying a long crossing.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 32,768 | Yes | Yes |
| Labor | 25,600 | Yes | Yes |
| Coal | 4,096 | Yes | Yes |
| Goods | 51,200 | Yes | Yes |
| Ore | 65,536 | Yes | Yes |
| Steel | 2,048 | Yes | Yes |
| Waste | 25,600 | Yes | Yes |
| Low voltage | 32,768 | Yes | Yes |
| Water | 65,536 | Yes | Yes |
| Timber | 51,200 | Yes | Yes |
| Grapes | 51,200 | Yes | Yes |
| Wine | 51,200 | Yes | Yes |
| Sparkling | 51,200 | Yes | Yes |
| Spirits | 51,200 | Yes | Yes |
| Computers | 51,200 | Yes | Yes |
| Gold | 51,200 | Yes | Yes |
| Crude oil | 51,200 | Yes | Yes |
| Fuel gas | 51,200 | Yes | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/track_road_rail.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/rail.xml)

<a name="object-57"></a>

### Passenger railway station · ID 57

**Tech** 4% · **Base cost** $15,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 3 × 3

Staffed station for its named route layer. Uses 8 Labor and 15 low-voltage units per operating day and handles 800 trips per month. Rail walking reach is up to 30 tiles and metro up to 20. Pair it with an active station on the same connected layer. Walking barriers can reduce coverage.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 2,000 | Yes | — |
| Low voltage | 4,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/public_transport.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/rail-station.xml)

## Metro

<a name="object-58"></a>

### Underground metro station · ID 58

**Tech** 10% · **Base cost** $18,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 1 × 1

Staffed station for its named route layer. Uses 8 Labor and 15 low-voltage units per operating day and handles 800 trips per month. Rail walking reach is up to 30 tiles and metro up to 20. Pair it with an active station on the same connected layer. Walking barriers can reduce coverage.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 2,000 | Yes | — |
| Low voltage | 4,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/public_transport.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/metro-station.xml)

<a name="object-60"></a>

### Underground metro track · ID 60

**Tech** 10% · **Base cost** $1,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 1 × 1

Track layer, one tile at a time. Connect compatible stations and verify continuity. The same layer cannot be placed twice on one tile. Select its overlay before removing track so surface buildings are preserved.

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/public_transport.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/metro-track.xml)

## Elevated

<a name="object-59"></a>

### Elevated metro station · ID 59

**Tech** 10% · **Base cost** $22,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 2 × 2

Staffed station for its named route layer. Uses 8 Labor and 15 low-voltage units per operating day and handles 800 trips per month. Rail walking reach is up to 30 tiles and metro up to 20. Pair it with an active station on the same connected layer. Walking barriers can reduce coverage.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 2,000 | Yes | — |
| Low voltage | 4,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/public_transport.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/elevated-station.xml)

<a name="object-61"></a>

### Elevated metro track · ID 61

**Tech** 10% · **Base cost** $1,800 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 1 × 1

Track layer, one tile at a time. Connect compatible stations and verify continuity. The same layer cannot be placed twice on one tile. Select its overlay before removing track so surface buildings are preserved.

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/public_transport.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/elevated-track.xml)

## Freight

<a name="object-17"></a>

### Port · ID 17

**Tech** 3.5% · **Base cost** $100,000 · **Cost multiplier** 2 · **Cash required** no · **Footprint** 4 × 4

Place one entire edge beside navigable river water. Connect the land side to freight and Labor. Select one trade direction per product and confirm it. Trading requires at least 100 Labor, global permission, a large enough shipment and cash for imports. Electricity uses the grid. Export revenue and shipment units appear under History.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 10,000 | Yes | Yes |
| Labor | 2,000 | Yes | — |
| Coal | 2,000 | Yes | Yes |
| Goods | 2,000 | Yes | Yes |
| Ore | 6,000 | Yes | Yes |
| Steel | 1,000 | Yes | Yes |
| High voltage | 20,000 | — | — |
| Timber | 400 | Yes | Yes |
| Grapes | 400 | Yes | Yes |
| Wine | 400 | Yes | Yes |
| Sparkling | 400 | Yes | Yes |
| Spirits | 400 | Yes | Yes |
| Computers | 400 | Yes | Yes |
| Gold | 400 | Yes | Yes |
| Crude oil | 400 | Yes | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/port.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/port.xml)

<a name="object-51"></a>

### Freight warehouse · ID 51

**Tech** 0% · **Base cost** $6,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 2 × 2

Buffers and forwards existing cargo. Put at least one edge on a working freight route. Distribution center has greater stock capacity and reach. Check available stock, a same-mode route to the buyer and a handoff at road–rail changes. Facilities have upkeep.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 20,000 | Yes | Yes |
| Coal | 20,000 | Yes | Yes |
| Goods | 20,000 | Yes | Yes |
| Ore | 20,000 | Yes | Yes |
| Steel | 20,000 | Yes | Yes |
| Timber | 20,000 | Yes | Yes |
| Grapes | 20,000 | Yes | Yes |
| Wine | 20,000 | Yes | Yes |
| Sparkling | 20,000 | Yes | Yes |
| Spirits | 20,000 | Yes | Yes |
| Computers | 20,000 | Yes | Yes |
| Gold | 20,000 | Yes | Yes |
| Crude oil | 20,000 | Yes | Yes |
| Fuel gas | 20,000 | Yes | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/city_business.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/warehouse.xml)

<a name="object-71"></a>

### Freight distribution center · ID 71

**Tech** 10% · **Base cost** $22,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 3 × 3

Buffers and forwards existing cargo. Put at least one edge on a working freight route. Distribution center has greater stock capacity and reach. Check available stock, a same-mode route to the buyer and a handoff at road–rail changes. Facilities have upkeep.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 80,000 | Yes | Yes |
| Coal | 80,000 | Yes | Yes |
| Goods | 80,000 | Yes | Yes |
| Ore | 80,000 | Yes | Yes |
| Steel | 80,000 | Yes | Yes |
| Timber | 80,000 | Yes | Yes |
| Grapes | 80,000 | Yes | Yes |
| Wine | 80,000 | Yes | Yes |
| Sparkling | 80,000 | Yes | Yes |
| Spirits | 80,000 | Yes | Yes |
| Computers | 80,000 | Yes | Yes |
| Gold | 80,000 | Yes | Yes |
| Crude oil | 80,000 | Yes | Yes |
| Fuel gas | 80,000 | Yes | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/city_business.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/distribution-center.xml)

<a name="object-87"></a>

### Local delivery hub · ID 87

**Tech** 5% · **Base cost** $4,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 1 × 1

Local hub routes Food and Goods only. Use a full warehouse or distribution center for specialty cargo. Check connected road access and distance before placing another local hub.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 4,000 | Yes | Yes |
| Goods | 4,000 | Yes | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/freight.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/delivery-hub.xml)

## Power

<a name="object-1"></a>

### Power Line · ID 1

**Tech** 5% · **Base cost** $100 · **Cost multiplier** 2 · **Cash required** no · **Footprint** 1 × 1

Carries grid power along a continuous route. The tool also places overhead wires across water, roads and rails. Use it to join a live generator to substations and industrial loads.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| High voltage | 262,144 | Yes | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/power_line.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/powerline.xml)

<a name="object-2"></a>

### Solar Power Plant · ID 2

**Tech** 50% · **Base cost** $500,000 · **Cost multiplier** 5 · **Cash required** no · **Footprint** 4 × 4

Produces high voltage when staffed and lit. Weather and darkness reduce output. Check the actual generation and the downstream grid connection before adding another plant.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 1,000 | Yes | — |
| High voltage | 18,000 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/solar_power.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/powerssolar.xml)

<a name="object-3"></a>

### Power Substation · ID 3

**Tech** 5% · **Base cost** $500 · **Cost multiplier** 2 · **Cash required** no · **Footprint** 2 × 2

Converts high voltage to low voltage. Actual coverage grows with available incoming power. Inspect the live footprint and connect the upstream generator before treating the maximum placement preview as powered.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Low voltage | 60,000 | — | Yes |
| High voltage | 30,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/road_power.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/substation.xml)

<a name="object-10"></a>

### Coal Power Station · ID 10

**Tech** 5% · **Base cost** $100,000 · **Cost multiplier** 5 · **Cash required** no · **Footprint** 4 × 4

Uses Labor and Coal to produce high voltage and pollution. Delivered Fuel gas can replace some Coal, capped at half of the active Coal recipe and at most 24 gas per batch. Check staffing, fuel and the grid outlet separately.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 2,000 | Yes | — |
| Coal | 880 | Yes | — |
| High voltage | 220,000 | — | Yes |
| Fuel gas | 480 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/coal_power.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/powerscoal.xml)

<a name="object-24"></a>

### Local windmill · ID 24

**Tech** 3% · **Base cost** $20,000 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 2 × 2

Generates local low voltage. Short, connected routes help nearby consumers. Use grid wind or grid generation plus substations for distribution to wider districts.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 200 | Yes | — |
| Low voltage | 9,000 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/windmill.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/windmill.xml)

<a name="object-49"></a>

### Grid wind turbine · ID 49

**Tech** 45% · **Base cost** $20,000 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 2 × 2

Generates high voltage. Link it to the grid and use substations or connected industrial consumers to take the output. Local windmills supply a different voltage.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 300 | Yes | — |
| High voltage | 9,000 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/windpower.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/windmill.xml)

<a name="object-74"></a>

### Nuclear power station · ID 74

**Tech** 75% · **Base cost** $120,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 4 × 4

Uses Labor and Water to produce high voltage and Waste. Ensure grid demand or storage and leave space for Waste. A full output buffer shuts down production.

**Operating recipe** — 65 Labor + 180 Water → 18,000 high-voltage power + 8 Waste.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 1,300 | Yes | — |
| Waste | 160 | — | Yes |
| High voltage | 216,000 | — | Yes |
| Water | 3,600 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/city_business.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/nuclear-power.xml)

<a name="object-82"></a>

### Solar farm · ID 82

**Tech** 42% · **Base cost** $76,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 5 × 5

Staffed grid generator rated at 7,200 high-voltage units per operating day, scaled by sunlight. Connect access and the grid. Check the weather and output storage.

**Operating recipe** — 34 Labor → 7200 high-voltage power per batch. Output scales with sunlight.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 1,020 | Yes | — |
| High voltage | 86,400 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/utility-solar-farm.xml)

<a name="object-83"></a>

### Grid battery · ID 83

**Tech** 40% · **Base cost** $21,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 2 × 2

Stores up to 36,000 high-voltage units and transfers up to 2,400 per day. Charges after local demand with 95% efficiency and backs connected shortages. Cheap port imports can charge it, and sufficiently stocked batteries can supply peak-price grid exports. A dead-end grid produces no useful delivery.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| High voltage | 2,400 | — | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/road_power.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/grid-battery.xml)

## Mining

<a name="object-8"></a>

### Coal Mine · ID 8

**Tech** 8.5% · **Base cost** $10,000 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 4 × 4

Extracts Coal with Labor. Use the Coal map survey to reveal seams. Extraction can reach seven tiles beyond the footprint. The mine can also store surplus Coal underground. Check seams, staff and an outlet.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 18,360 | Yes | — |
| Coal | 20,000 | Yes | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/coalmine.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/coalmine.xml)

<a name="object-15"></a>

### Ore Mine · ID 15

**Tech** 0% · **Base cost** $500 · **Cost multiplier** 10 · **Cash required** no · **Footprint** 4 × 4

Extracts Ore from the ground with Labor. Ore reserves are finite. Check the site and provide a buyer such as pottery, a steel works or a warehouse.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 4,180 | Yes | — |
| Ore | 100,000 | Yes | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/oremine.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/oremine.xml)

<a name="object-97"></a>

### Gold mine · ID 97

**Tech** 2% · **Base cost** $11,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 2 × 2

Select the mine and click a buildable site to order the $3,500 cash survey. Place its top corner on a highlighted deposit. Permanently available Gold yields up to 8 per day with Labor, Water and room for Gold and Waste. Connect jewelry shops or exporters.

**Operating recipe** — 26 Labor + 8 Water → 8 Gold + 2 Waste per batch.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 780 | Yes | — |
| Waste | 24 | — | Yes |
| Water | 240 | Yes | — |
| Gold | 96 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/gold-mine.xml)

<a name="object-98"></a>

### Oil well · ID 98

**Tech** 8% · **Base cost** $19,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 2 × 2

Select the oil well and click a buildable site to order the $9,500 cash survey. Place its top corner on a highlighted deposit. It produces up to 36 Crude oil per day with Labor, low-voltage electricity and storage space. The deposit never runs out.

**Operating recipe** — 25 Labor + 85 low-voltage power → 36 Crude oil per batch.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 750 | Yes | — |
| Low voltage | 2,550 | Yes | — |
| Crude oil | 432 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/oil-well.xml)

## Industry

<a name="object-12"></a>

### Light Industry · ID 12

**Tech** 16% · **Base cost** $20,000 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 3 × 3

Makes Goods and Waste. Labor is essential. Ore, Steel and available electricity affect the production path and throughput. Tech and skilled staffing matter. Check all stock rows and the Goods/Waste outlets.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 700 | Yes | — |
| Goods | 36,000 | — | Yes |
| Ore | 2,500 | Yes | — |
| Steel | 240 | Yes | — |
| Waste | 1,800 | — | Yes |
| Low voltage | 360,000 | Yes | — |
| High voltage | 180,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/light_industry.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/industryl.xml)

<a name="object-18"></a>

### Steel Works · ID 18

**Tech** 17% · **Base cost** $50,000 · **Cost multiplier** 20 · **Cash required** no · **Footprint** 4 × 4

Makes Steel and Waste from Ore, Coal and Labor, with electricity affecting operation. Give Steel a buyer before expanding output. Stock in the city totals can belong to an inaccessible steel works.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 927 | Yes | — |
| Coal | 1,440 | Yes | — |
| Ore | 12,240 | Yes | — |
| Steel | 720 | — | Yes |
| Waste | 180 | — | Yes |
| Low voltage | 144,000 | Yes | — |
| High voltage | 144,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/heavy_industry.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/industryh.xml)

<a name="object-27"></a>

### Blacksmith · ID 27

**Tech** 0.3% · **Base cost** $5,000 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 2 × 2

Turns Labor, Steel and Coal into Goods. Secure reliable Steel before adding capacity and connect a Goods buyer.

**Operating recipe** — 35 Labor + 1 Steel + 1 Coal → 50 Goods.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 700 | Yes | — |
| Coal | 20 | Yes | — |
| Goods | 1,000 | — | Yes |
| Steel | 20 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/blacksmith.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/blacksmith.xml)

<a name="object-28"></a>

### Textile Mill · ID 28

**Tech** 2.5% · **Base cost** $10,000 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 2 × 2

Makes Goods from Food and Labor with Coal or low-voltage electricity. Protect Food deliveries for homes before feeding several mills.

**Operating recipe** — 35 Labor + 37 Food + either 1 Coal or 60 low-voltage power → 75 Goods.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 740 | Yes | — |
| Labor | 700 | Yes | — |
| Coal | 20 | Yes | — |
| Goods | 1,500 | — | Yes |
| Low voltage | 1,200 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/mill.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/mill.xml)

<a name="object-29"></a>

### Pottery · ID 29

**Tech** 0% · **Base cost** $1,000 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 2 × 2

Early source of Goods. Uses Labor, Ore and Coal. Inspect the three stocks independently and connect the finished Goods to a market.

**Operating recipe** — 35 Labor + 11 Ore + 2 Coal → 35 Goods.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 700 | Yes | — |
| Coal | 40 | Yes | — |
| Goods | 700 | — | Yes |
| Ore | 220 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/pottery.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/pottery.xml)

<a name="object-52"></a>

### Technology campus · ID 52

**Tech** 25% · **Base cost** $35,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 3 × 3

Requires a university. Turns Labor, Steel, Water and low voltage into Goods, Waste and research. Engineer and technician coverage limits the operating rate even if commodity stock is adequate.

**Operating recipe** — 8 Labor + 2 Water + 20 low-voltage power + 4 Steel → 60 Goods + 2 Waste and research on a successful operating day.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 2,000 | Yes | — |
| Goods | 12,000 | — | Yes |
| Steel | 2,000 | Yes | — |
| Waste | 2,000 | — | Yes |
| Low voltage | 4,000 | Yes | — |
| Water | 2,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/city_business.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/technology-campus.xml)

<a name="object-67"></a>

### Cyan glass offices · ID 67

**Tech** 60% · **Base cost** $85,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 3 × 3

Office variants employ Labor and make Goods and Waste with Water and low voltage. An education bonus can increase Goods output. Arrange local workers, utility deliveries and an outlet for Goods before adding office density.

**Operating recipe** — 20 Labor + 4 Water + 20 low-voltage power → 20 Goods before education bonus + 1 Waste.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 2,000 | Yes | — |
| Goods | 4,000 | — | Yes |
| Waste | 1,000 | — | Yes |
| Low voltage | 2,000 | Yes | — |
| Water | 2,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/city_business.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/glass-offices.xml)

<a name="object-68"></a>

### Charcoal / bronze offices · ID 68

**Tech** 60% · **Base cost** $85,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 3 × 3

Office variants employ Labor and make Goods and Waste with Water and low voltage. An education bonus can increase Goods output. Arrange local workers, utility deliveries and an outlet for Goods before adding office density.

**Operating recipe** — 20 Labor + 4 Water + 20 low-voltage power → 20 Goods before education bonus + 1 Waste.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 2,000 | Yes | — |
| Goods | 4,000 | — | Yes |
| Waste | 1,000 | — | Yes |
| Low voltage | 2,000 | Yes | — |
| Water | 2,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/city_business.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/bronze-offices.xml)

<a name="object-69"></a>

### Art Deco offices · ID 69

**Tech** 60% · **Base cost** $85,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 3 × 3

Office variants employ Labor and make Goods and Waste with Water and low voltage. An education bonus can increase Goods output. Arrange local workers, utility deliveries and an outlet for Goods before adding office density.

**Operating recipe** — 20 Labor + 4 Water + 20 low-voltage power → 20 Goods before education bonus + 1 Waste.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 2,000 | Yes | — |
| Goods | 4,000 | — | Yes |
| Waste | 1,000 | — | Yes |
| Low voltage | 2,000 | Yes | — |
| Water | 2,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/city_business.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/deco-offices.xml)

<a name="object-72"></a>

### Computer factory · ID 72

**Tech** 50% · **Base cost** $60,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 3 × 3

Makes ordinary Goods plus up to 16 Computers per operating day while specialty storage has room. Requires Labor, Water, Steel and low voltage. A Data center needs Computers as a separate commodity.

**Operating recipe** — 30 Labor + 12 Water + 120 low-voltage power + 12 Steel → 240 Goods + 3 Waste and up to 16 Computers.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 600 | Yes | — |
| Goods | 2,880 | — | Yes |
| Steel | 240 | Yes | — |
| Waste | 60 | — | Yes |
| Low voltage | 2,400 | Yes | — |
| Water | 240 | Yes | — |
| Computers | 240 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/city_business.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/computer-factory.xml)

<a name="object-73"></a>

### Car factory · ID 73

**Tech** 60% · **Base cost** $85,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 4 × 4

Turns Labor, Water, Steel and low voltage into Goods and Waste. Cars are represented by Goods in this production chain. Check Steel and Goods throughput on the corridor.

**Operating recipe** — 45 Labor + 24 Water + 180 low-voltage power + 45 Steel → 420 Goods + 6 Waste.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 900 | Yes | — |
| Goods | 5,040 | — | Yes |
| Steel | 900 | Yes | — |
| Waste | 120 | — | Yes |
| Low voltage | 3,600 | Yes | — |
| Water | 480 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/city_business.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/car-factory.xml)

<a name="object-86"></a>

### Data center · ID 86

**Tech** 64% · **Base cost** $98,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 3 × 3

Consumes Computers, Labor, Water and low voltage, then produces Waste, research and operating revenue. If Goods is abundant but the Data center is idle, check Computers specifically.

**Operating recipe** — 38 Labor + 90 Water + 850 low-voltage power + 8 Computers → 3 Waste per batch.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 1,140 | Yes | — |
| Waste | 36 | — | Yes |
| Low voltage | 25,500 | Yes | — |
| Water | 2,700 | Yes | — |
| Computers | 240 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/data-center.xml)

<a name="object-99"></a>

### Oil refinery · ID 99

**Tech** 12% · **Base cost** $54,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 3 × 3

Uses 64 Labor, 32 Crude oil, 28 Water and 160 low-voltage power. Produces 100 Goods and up to 24 Fuel gas per batch. Connect a Goods buyer and a coal plant if you want to recover gas. Excess gas is vented when its buffer is full.

**Operating recipe** — 64 Labor + 32 Crude oil + 28 Water + 160 low-voltage power → 100 Goods + 24 Fuel gas per batch. Fuel gas output is limited by free storage.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 1,920 | Yes | — |
| Goods | 1,200 | — | Yes |
| Low voltage | 4,800 | Yes | — |
| Water | 840 | Yes | — |
| Crude oil | 960 | Yes | — |
| Fuel gas | 288 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/oil-refinery.xml)

<a name="object-100"></a>

### Jewelry shop · ID 100

**Tech** 3% · **Base cost** $8,500 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 2 × 2

Uses 18 Labor and 6 Gold to make 40 Goods per batch. Connect a permanent gold mine or port import and a market or freight hub. Gold is separate from Ore and Steel.

**Operating recipe** — 18 Labor + 6 Gold → 40 Goods per batch.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 540 | Yes | — |
| Goods | 480 | — | Yes |
| Gold | 180 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/jewelry-shop.xml)

## Land

<a name="object-14"></a>

### Forest (Commune) · ID 14

**Tech** 0% · **Base cost** $1 · **Cost multiplier** 2 · **Cash required** no · **Footprint** 4 × 4

The buildable Forest in the registry is the Commune tool. It can provide Coal, Ore and Steel. Local groundwater and delivered Water matter, and it can take Waste. A map tree does not provide the same commodity flows.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Coal | 60 | — | Yes |
| Ore | 140 | — | Yes |
| Steel | 40 | — | Yes |
| Waste | 400 | Yes | — |
| Water | 1,600 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/commune.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/commune.xml)

<a name="object-16"></a>

### Landfill · ID 16

**Tech** 0% · **Base cost** $10,000 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 4 × 4

Stores Waste. Connect collectors and check remaining landfill capacity. This buffers or disposes of Waste without providing useful Goods.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Waste | 4,000 | Yes | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/tip.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/tip.xml)

<a name="object-19"></a>

### Park · ID 19

**Tech** 0.2% · **Base cost** $1,000 · **Cost multiplier** 25 · **Cash required** yes · **Footprint** 1 × 1

Small park or pond variant. A regular park gradually reduces its own tile's pollution. The pond variant can be selected by holding K with the park tool. Check placement restrictions on arid tiles.

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/parkland.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/park.xml)

<a name="object-20"></a>

### Recycling Center · ID 20

**Tech** 23.2% · **Base cost** $100,000 · **Cost multiplier** 5 · **Cash required** no · **Footprint** 2 × 2

Recovers Ore and Steel from Waste using Labor and low-voltage power. Connect both a waste supplier and buyers for recovered material. Electricity generation is a separate Waste-to-energy service.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 680 | Yes | — |
| Ore | 8,000 | — | Yes |
| Steel | 160 | — | Yes |
| Waste | 10,000 | Yes | — |
| Low voltage | 5,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/recycle.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/recycle.xml)

<a name="object-50"></a>

### Park (Pond) · ID 50

**Tech** 0.2% · **Base cost** $1,000 · **Cost multiplier** 25 · **Cash required** yes · **Footprint** 1 × 1

Small park or pond variant. A regular park gradually reduces its own tile's pollution. The pond variant can be selected by holding K with the park tool. Check placement restrictions on arid tiles.

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/parkland.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/park.xml)

<a name="object-75"></a>

### City Park · ID 75

**Tech** 0% · **Base cost** $125 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** Draw 3 × 3 to 20 × 20

Use the Land drawer to draw a 3×3 to 20×20 City Park. Cost is per tile. Each park tile periodically reduces air pollution within two Manhattan tiles, down to the simulation floor.

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/parkland.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/city-park.xml)

<a name="object-80"></a>

### Wood farm · ID 80

**Tech** 1% · **Base cost** $4,800 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 3 × 3

Uses 18 Labor and 12 Water to harvest 200 Timber every ten days. A sawmill turns Timber into Goods. A port can trade Timber. Check the complete batch input and leave room for the full harvest.

**Operating recipe** — 18 Labor + 12 Water → 200 Timber per batch every 10 days.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 540 | Yes | — |
| Water | 360 | Yes | — |
| Timber | 2,400 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/wood-farm.xml)

<a name="object-81"></a>

### Sawmill · ID 81

**Tech** 3% · **Base cost** $6,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 2 × 2

Uses 12 Labor and 16 Timber to produce 44 Goods and 1 Waste per batch. Deliver Timber from a Wood farm or import it. Keep an outlet for both Goods and Waste.

**Operating recipe** — 12 Labor + 16 Timber → 44 Goods + 1 Waste per batch.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 360 | Yes | — |
| Goods | 528 | — | Yes |
| Waste | 12 | — | Yes |
| Timber | 480 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/lumber-sawmill.xml)

<a name="object-84"></a>

### Waste-to-energy plant · ID 84

**Tech** 33% · **Base cost** $46,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 3 × 3

Turns 90 Waste and 28 Labor into 1,300 high-voltage units per batch and adds some local pollution. Keep waste flowing in and connect a grid outlet.

**Operating recipe** — 28 Labor + 90 Waste → 1300 high-voltage power per batch.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 840 | Yes | — |
| Waste | 2,700 | Yes | — |
| High voltage | 15,600 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/waste-energy.xml)

## Civic

<a name="object-23"></a>

### Rocket Pad · ID 23

**Tech** 75% · **Base cost** $700,000 · **Cost multiplier** 2 · **Cash required** yes · **Footprint** 4 × 4

A late-game project. Supply construction Labor, Goods and Steel, and leave room to handle Waste. Wait for launch readiness before trying to launch through the query interaction.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 4,000 | Yes | — |
| Goods | 200,000 | Yes | — |
| Steel | 4,800 | Yes | — |
| Waste | 66,660 | — | Yes |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/rocket_pad.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/rocket.xml)

<a name="object-25"></a>

### Monument · ID 25

**Tech** 0% · **Base cost** $10,000 · **Cost multiplier** 25 · **Cash required** no · **Footprint** 2 × 2

Uses Labor during construction. A completed monument contributes to tech progress. Check completion and workers rather than looking for commodity output.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 2,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/monument.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/monument.xml)

<a name="object-62"></a>

### Church · ID 62

**Tech** 0% · **Base cost** $6,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 3 × 3

Uses Labor and Goods to provide a local amenity. Place within reach of residents. Check regular operating supplies before expecting an effect.

**Operating recipe** — 2 Labor + 1 Goods per operating day.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 200 | Yes | — |
| Goods | 100 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/church.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/church.xml)

<a name="object-76"></a>

### Regional airport · ID 76

**Tech** 50% · **Base cost** $180,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 6 × 6

A staffed, supplied airport with adjacent road, track or rail can run flights. It generates fare-dependent service revenue and can increase visitor demand alongside attractions. Daily upkeep is $30. Check access, all operating inputs, Waste and the fare setting.

**Operating recipe** — 60 Labor + 30 Water + 200 low-voltage power + 20 Goods → 4 Waste and fare-dependent revenue.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 1,200 | Yes | — |
| Goods | 6,000 | Yes | — |
| Waste | 2,000 | — | Yes |
| Low voltage | 4,000 | Yes | — |
| Water | 600 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/city_business.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/airport.xml)

<a name="object-77"></a>

### Grand Prix circuit · ID 77

**Tech** 40% · **Base cost** $140,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 6 × 6

The racing venue needs road/track/rail access and deliveries. While operating it earns service revenue and counts toward visitor demand. Daily upkeep is $20. Clear Waste when it stops despite adequate inputs.

**Operating recipe** — 35 Labor + 20 Water + 100 low-voltage power + 12 Goods → 3 Waste and event revenue.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 700 | Yes | — |
| Goods | 6,000 | Yes | — |
| Waste | 2,000 | — | Yes |
| Low voltage | 2,000 | Yes | — |
| Water | 400 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/city_business.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/racing-circuit.xml)

<a name="object-78"></a>

### Amusement park · ID 78

**Tech** 20% · **Base cost** $25,000 · **Cost multiplier** 0 · **Cash required** yes · **Footprint** 3 × 3

An operating amusement park creates service revenue and counts as an attraction. Needs adjacent road/track/rail, operating inputs and Waste capacity. Daily upkeep is $8.

**Operating recipe** — 18 Labor + 8 Water + 40 low-voltage power + 6 Goods → 2 Waste and $20 gross revenue.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 360 | Yes | — |
| Goods | 6,000 | Yes | — |
| Waste | 2,000 | — | Yes |
| Low voltage | 800 | Yes | — |
| Water | 160 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/city_business.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/amusement-park.xml)

<a name="object-90"></a>

### Hotel · ID 90

**Tech** 15% · **Base cost** $14,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 2 × 2

Needs visitor demand before it will operate, in addition to Food, Labor, Water and power. Check active attractions and airport service. Remove Waste and inspect visitor demand before adding another hotel.

**Operating recipe** — 18 Labor + 14 Food + 18 Water + 55 low-voltage power → 3 Waste per batch.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 420 | Yes | — |
| Labor | 540 | Yes | — |
| Waste | 36 | — | Yes |
| Low voltage | 1,650 | Yes | — |
| Water | 540 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/city-hotel.xml)

<a name="object-91"></a>

### Convention center · ID 91

**Tech** 30% · **Base cost** $54,000 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 4 × 4

Visitors and service revenue come from an operating attraction. Connect road or rail and supply workers, Goods and low voltage. Convention center also uses Water. Leave a Waste outlet.

**Operating recipe** — 32 Labor + 14 Goods + 15 Water + 110 low-voltage power → 3 Waste per batch.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 960 | Yes | — |
| Goods | 420 | Yes | — |
| Waste | 36 | — | Yes |
| Low voltage | 3,300 | Yes | — |
| Water | 450 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/convention-center.xml)

<a name="object-92"></a>

### City museum · ID 92

**Tech** 16% · **Base cost** $21,500 · **Cost multiplier** 0 · **Cash required** no · **Footprint** 3 × 3

Visitors and service revenue come from an operating attraction. Connect road or rail and supply workers, Goods and low voltage. Convention center also uses Water. Leave a Waste outlet.

**Operating recipe** — 16 Labor + 5 Goods + 35 low-voltage power → 1 Waste per batch.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Labor | 480 | Yes | — |
| Goods | 150 | Yes | — |
| Waste | 12 | — | Yes |
| Low voltage | 1,050 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/river_industries.cpp) · [In-game Help source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/help/en/city-museum.xml)

## Simulation

<a name="object-33"></a>

### Shanty Town · ID 33

Automatically created · **Footprint** 2 × 2

Simulation-created settlement associated with housing pressure. It interacts with supplies and produces Waste. Check housing availability and the condition of existing homes.

| Commodity | Storage limit | Accepts | Supplies |
| --- | ---: | :---: | :---: |
| Food | 1,000 | Yes | — |
| Labor | 100 | Yes | — |
| Coal | 20 | Yes | — |
| Goods | 1,000 | Yes | — |
| Ore | 200 | Yes | — |
| Steel | 20 | Yes | — |
| Waste | 353 | — | Yes |
| Low voltage | 1,000 | Yes | — |

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/shanty.cpp)

<a name="object-34"></a>

### Fire incident · ID 34

Automatically created · **Footprint** 1 × 1

Simulation-created incident. Use the alert link to locate it and check funded fire coverage, supplies and route access. An extinguished fire can leave burnt terrain.

[Simulation source](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/modules/fire.cpp)

## Terrain and tools

Terrain and tools have no operating recipe or technology unlock as standalone objects. Their effects follow the placement and simulation rules of the relevant construction.

| Map object or action | What it does and what to check |
| --- | --- |
| Bare land and grass | Ordinary building ground. Check groundwater and resource overlays before placing extractors. |
| Desert | Terrain tile with poor water conditions. Inspect groundwater where placing a well or park. |
| Tree, Tree2, Tree3 | Map vegetation variants. Buildable Forest (Commune) is the separate object that supplies materials. |
| Water, coast and river | Water blocks ordinary buildings and foot travel. Check navigability for a fishing station and full river frontage for a port. |
| Burnt ground | Surface state left after fires. Inspect obstruction and rebuild a usable route to the site. |
| Used / occupied tile | Part of a multi-tile object. Query the tile to inspect the parent object and its full footprint. |
| Query | Opens object status and shows inventory or production. A second query on a market or port can open its settings. |
| Bulldoze | Removes objects or infrastructure on the active layer. Select the correct overlay. Overhead wires can be removed from crossings. |
| Flood | Converts eligible terrain to water. Check whether this cuts existing routes or a building's usable land access. |
| Evacuate | Requests evacuation for eligible buildings. Keep an outlet connected to clear stored commodities. |
| Survey / locate minerals | Coal survey is available from the Coal minimap. The Gold Mine and Oil Well tools offer separate surveys when you click a buildable site. Select the surveyed tool to see deposits. |

[Group definitions](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/groups.hpp) · [Build tools](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/data/gui/buttonpanel.xml) · [Placement rules](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/lintypes.cpp)
