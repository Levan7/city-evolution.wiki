[Player Wiki](https://github.com/Levan7/city-evolution/wiki/Player-Guide) · [Changelog](https://github.com/Levan7/city-evolution/blob/main/CHANGELOG.md)

Build requirements and operating reference for Preview 26. Each registered construction has an entry, including the six standard residences, all three apartment and office styles, transport layers, bridges and legacy groups. The final section covers terrain and map tools.

**Unlock** is the minimum city technology level. Some buildings also require schools, a university, housing demand, river frontage or groundwater. **Base cost** comes from the building definition. The price shown when placing a building can be higher because the game applies a technology-dependent cost multiplier. Sizes are square footprints in tiles.

**Accepts** and **Supplies** describe commodity flow. Some inputs are optional or interchangeable and some buildings move existing stock. Read the operating notes and recipes before sizing a supply chain. **Low voltage** is local power and **high voltage** is grid power.


## Contents

- [Housing](#housing)
- [Food, water and local commerce](#food-water-and-local-commerce)
- [Streets, rail and passenger transit](#streets-rail-and-passenger-transit)
- [Freight and trade](#freight-and-trade)
- [Mining and industry](#mining-and-industry)
- [Electricity](#electricity)
- [Public services and education](#public-services-and-education)
- [Land, waste and civic buildings](#land-waste-and-civic-buildings)
- [Simulation-created objects](#simulation-created-objects)
- [Fixed operating recipes](#fixed-operating-recipes)
- [Terrain and map tools](#terrain-and-map-tools)

## Housing

The six standard residences are numbered in construction-menu order. Food and water supply, access to jobs and local conditions affect occupancy and labor output. The listed capacity is the population limit.


| Object | Unlock | Base cost | Size | Accepts | Supplies | How it works and where to build |
| --- | ---: | ---: | ---: | --- | --- | --- |
| Residence 1 | 0% | $1,000 | 3 × 3 | Food, Goods, Low voltage, Water | Labor, Waste | Starter housing for up to 50 residents. Keep it near food and water before adding workplaces. |
| Residence 2 | 0% | $2,000 | 3 × 3 | Food, Goods, Low voltage, Water | Labor, Waste | Up to 100 residents at zero technology. Expand water and market supply with the population. |
| Residence 3 | 0% | $4,000 | 3 × 3 | Food, Goods, Low voltage, Water | Labor, Waste | Up to 200 residents at zero technology. Confirm the neighborhood has jobs and enough food before filling it. |
| Residence 4 | 30% | $800 | 3 × 3 | Food, Goods, Low voltage, Water | Labor, Waste | Up to 100 residents. Plan it around the same supply and job network as earlier housing. |
| Residence 5 | 30% | $1,600 | 3 × 3 | Food, Goods, Low voltage, Water | Labor, Waste | Up to 200 residents. Use well-served blocks with electricity and room to move waste. |
| Residence 6 | 30% | $3,200 | 3 × 3 | Food, Goods, Low voltage, Water | Labor, Waste | Up to 400 residents. Check district supply and transport capacity before concentrating this many residents. |
| Ivory / blue apartments | 60% | $60,000 | 3 × 3 | Food, Goods, Low voltage, Water | Labor, Waste | Ivory and blue tower. Support it with local supplies, power and reachable jobs. |
| Red brick apartments | 60% | $60,000 | 3 × 3 | Food, Goods, Low voltage, Water | Labor, Waste | Red brick tower. Check the local market and transit catchments before placing it. |
| Sand / green apartments | 60% | $60,000 | 3 × 3 | Food, Goods, Low voltage, Water | Labor, Waste | Sand and green tower. Check that water and electricity reach the footprint and that waste can leave. |

## Food, water and local commerce

| Object | Unlock | Base cost | Size | Accepts | Supplies | How it works and where to build |
| --- | ---: | ---: | ---: | --- | --- | --- |
| Farm | 0% | $1,000 | 4 × 4 | Labor, Waste, Low voltage, Water | Food | Produces food using labor. Water, power and waste can support production. Connect a buyer before adding more farms. |
| Water Tower | 0% | $1 | 2 × 2 | — | Water | Produces water according to groundwater under its footprint. Pick a groundwater-rich site and connect it to users. |
| Market | 0% | $100 | 2 × 2 | Food, Labor, Coal, Goods, Ore, Steel, Waste, Water | Forwards accepted stock | Exchanges stock with homes and businesses within 14 tiles. Staff it and check the receive and supply settings for each commodity. |
| Neighborhood cafe | 2% | $3,000 | 1 × 1 | Food, Labor, Goods, Low voltage, Water | Waste | Needs four housing buildings per cafe and room for waste. See the operating recipes below. |
| Food hall and bar | 15% | $8,000 | 2 × 2 | Food, Labor, Goods, Low voltage, Water | Waste | Needs eight housing buildings per food hall and room for waste. See the operating recipes below. |

## Streets, rail and passenger transit

| Object | Unlock | Base cost | Size | Accepts | Supplies | How it works and where to build |
| --- | ---: | ---: | ---: | --- | --- | --- |
| Dirt track | 0% | $1 | 1 × 1 | Food, Labor, Coal, Goods, Ore, Steel, Waste, Low voltage, Water | Forwards accepted stock | Low-cost starter connection for local freight and buses. Upgrade when the corridor becomes a bottleneck. |
| Paved road | 5% | $100 | 1 × 1 | Food, Labor, Coal, Goods, Ore, Steel, Waste, Low voltage, Water | Forwards accepted stock | Carries local commodities and buses. Use it for busy corridors and faster emergency response. |
| Railway | 4% | $500 | 1 × 1 | Food, Labor, Coal, Goods, Ore, Steel, Waste, Low voltage, Water | Forwards accepted stock | Carries freight and supports passenger rail. A freight warehouse can transfer stock between rail and road. |
| Track bridge | 0% | $500 | 1 × 1 | Food, Labor, Coal, Goods, Ore, Steel, Waste, Low voltage, Water | Forwards accepted stock | Water crossing placed with the track tool. Connect both banks to the track corridor. |
| Road bridge | 5% | $50,000 | 1 × 1 | Food, Labor, Coal, Goods, Ore, Steel, Waste, Low voltage, Water | Forwards accepted stock | Water crossing placed with the road tool. Budget for the higher per-tile base price. |
| Rail bridge | 4% | $250,000 | 1 × 1 | Food, Labor, Coal, Goods, Ore, Steel, Waste, Low voltage, Water | Forwards accepted stock | Water crossing placed with the rail tool. Use it where both banks have a connected rail route. |
| Bus stop | 0% | $800 | 1 × 1 | Labor, Low voltage | — | Staffed bus stop with up to 8 tiles of walking reach. Pair it with another stop on the connected road or track network. |
| Bus terminal | 0% | $7,500 | 2 × 2 | Labor, Low voltage | — | Higher-capacity bus facility with up to 14 tiles of walking reach. Use it where several neighborhoods feed one corridor. |
| Passenger railway station | 4% | $15,000 | 3 × 3 | Labor, Low voltage | — | Staff it and supply low-voltage power. Connect rail alongside the footprint. Walking reach is up to 30 tiles. |
| Underground metro station | 10% | $18,000 | 1 × 1 | Labor, Low voltage | — | Supply labor and low-voltage power. Connect underground tracks to a second active station. Walking reach is up to 20 tiles. |
| Elevated metro station | 10% | $22,000 | 2 × 2 | Labor, Low voltage | — | Supply labor and low-voltage power. Connect elevated tracks to a second active station. Walking reach is up to 20 tiles. |
| Underground metro track | 10% | $1,000 | 1 × 1 | — | — | Underground infrastructure. Paint a continuous line between stations on the underground layer. |
| Elevated metro track | 10% | $1,800 | 1 × 1 | — | — | Elevated infrastructure. Use the elevated layer to place or remove this route. |

## Freight and trade

| Object | Unlock | Base cost | Size | Accepts | Supplies | How it works and where to build |
| --- | ---: | ---: | ---: | --- | --- | --- |
| Port | 3.5% | $100,000 | 4 × 4 | Food, Labor, Coal, Goods, Ore, Steel | Food, Coal, Goods, Ore, Steel | Place a full edge along a river and connect freight access. Trade requires at least 100 labor, a selected direction and sufficient shipment size. Imports also need cash. |
| Freight warehouse | 0% | $6,000 | 2 × 2 | Food, Coal, Goods, Ore, Steel | Forwards accepted stock | Buffers 20,000 units per supported commodity. Connect it to producers and buyers. Running cost is $6 per day. |
| Freight distribution center | 10% | $22,000 | 3 × 3 | Food, Coal, Goods, Ore, Steel | Forwards accepted stock | Buffers 80,000 units per supported commodity. Use it where a standard warehouse is constrained by space and the route has spare freight capacity. |

## Mining and industry

| Object | Unlock | Base cost | Size | Accepts | Supplies | How it works and where to build |
| --- | ---: | ---: | ---: | --- | --- | --- |
| Coal Mine | 8.5% | $10,000 | 4 × 4 | Labor, Coal | Coal | Extracts coal from deposits. Supply labor, use the coal overlay to choose a site and connect a buyer such as a coal plant. |
| Ore Mine | 0% | $500 | 4 × 4 | Labor, Ore | Ore | Extracts ore from finite deposits. Connect labor and an outlet such as a pottery, steel works or warehouse. |
| Pottery | 0% | $1,000 | 2 × 2 | Labor, Coal, Ore | Goods | Turns ore, coal and labor into goods. Keep all three inputs stocked and connect a market for the output. |
| Blacksmith | 0.3% | $5,000 | 2 × 2 | Labor, Coal, Steel | Goods | Turns coal, steel and labor into goods. Build it where steel is already available. |
| Textile Mill | 2.5% | $10,000 | 2 × 2 | Food, Labor, Coal, Low voltage | Goods | Turns food and labor into goods with coal or low-voltage power. Keep enough food for households as well as the mill. |
| Light Industry | 16% | $20,000 | 3 × 3 | Labor, Ore, Steel, Low voltage, High voltage | Goods, Waste | Produces goods and waste. Uses labor and can use ore, steel and either voltage of power. Inspect actual throughput before expanding the supply chain. |
| Steel Works | 17% | $50,000 | 4 × 4 | Labor, Coal, Ore, Low voltage, High voltage | Steel, Waste | Makes steel from ore, coal and labor, with power also accepted. Allow freight capacity for bulk inputs and an outlet for steel and waste. |
| Technology campus | 25% | $35,000 | 3 × 3 | Labor, Steel, Low voltage, Water | Goods, Waste | Needs a university before placement. Engineers and technicians determine how often it can operate. Supply steel, labor, water and low-voltage power. |
| Cyan glass offices | 60% | $85,000 | 3 × 3 | Labor, Low voltage, Water | Goods, Waste | Employs labor and produces goods and waste. Supply water and low-voltage power and site it where commuters can reach it. |
| Charcoal / bronze offices | 60% | $85,000 | 3 × 3 | Labor, Low voltage, Water | Goods, Waste | Employs labor and produces goods and waste. Use a supplied business district with a goods outlet and waste collection. |
| Art Deco offices | 60% | $85,000 | 3 × 3 | Labor, Low voltage, Water | Goods, Waste | Employs labor and produces goods and waste. Check worker access and utilities before adding several offices. |
| Computer factory | 50% | $60,000 | 3 × 3 | Labor, Steel, Low voltage, Water | Goods, Waste | Turns steel into goods with labor, water and low-voltage power. Keep space for goods and waste. |
| Car factory | 60% | $85,000 | 4 × 4 | Labor, Steel, Low voltage, Water | Goods, Waste | Consumes more steel than the computer factory and produces more goods per operating day. Use a high-capacity freight route. |

## Electricity

| Object | Unlock | Base cost | Size | Accepts | Supplies | How it works and where to build |
| --- | ---: | ---: | ---: | --- | --- | --- |
| Power Line | 5% | $100 | 1 × 1 | High voltage | High voltage | Carries high-voltage electricity. Link generation and substations. Wires can cross roads, rails and water. |
| Power Substation | 5% | $500 | 2 × 2 | High voltage | Low voltage | Converts high voltage to low voltage. Inspect coverage after connecting it, since available supply determines the actual reach. |
| Coal Power Station | 5% | $100,000 | 4 × 4 | Labor, Coal | High voltage | Consumes coal and labor to generate high voltage. Build with a reliable coal route and account for pollution. |
| Solar Power Plant | 50% | $500,000 | 4 × 4 | Labor | High voltage | Staff it and connect its high-voltage output. Rated output is reduced by daylight and weather conditions. |
| Windmill (legacy) | 3% | $20,000 | 2 × 2 | Labor | Low voltage | Produces low voltage with labor. This separate legacy group can appear in existing cities. The current wind build button places Wind Power. |
| Wind Power | 45% | $20,000 | 2 × 2 | Labor | High voltage | Produces high voltage with labor. Pair it with a substation for local low-voltage consumers. |
| Nuclear power station | 75% | $120,000 | 4 × 4 | Labor, Water | Waste, High voltage | Uses labor and water to generate high voltage and waste. Provide a waste outlet and distribute the electricity through substations. |

## Public services and education

| Object | Unlock | Base cost | Size | Accepts | Supplies | How it works and where to build |
| --- | ---: | ---: | ---: | --- | --- | --- |
| Elementary School | 0.1% | $10,000 | 2 × 2 | Labor, Goods | Waste | Uses labor and goods to provide education and advance technology. Four schools support one university. |
| University | 15% | $20,000 | 3 × 3 | Labor, Goods | Waste | Uses labor and goods to train higher-skilled workers and advance technology. Placement needs four schools per university. |
| Fire Station | 2.2% | $20,000 | 2 × 2 | Labor, Goods | Waste | Staff and supply the station and fund fire service. Emergency crews need a usable route from the station to the incident. |
| Hospital | 11% | $100,000 | 2 × 2 | Labor, Goods | Waste | Staff and supply the hospital and fund healthcare. Place it where ambulances can reach occupied neighborhoods. |
| Police station | 0% | $8,000 | 2 × 2 | Labor, Goods | Waste | Supply labor and goods and fund policing. Streets and bridges help crews reach incidents. |
| Basketball Court | 1.2% | $2,000 | 2 × 2 | Labor, Goods | Waste | Provides local sports access while staffed and supplied. Place it near homes that can benefit from its coverage. |
| Football Stadium | 20% | $18,000 | 3 × 3 | Labor, Goods | Waste | A larger sports facility using labor and goods. Keep it supplied and serve nearby residential areas. |

## Land, waste and civic buildings

| Object | Unlock | Base cost | Size | Accepts | Supplies | How it works and where to build |
| --- | ---: | ---: | ---: | --- | --- | --- |
| Forest (commune) | 0% | $1 | 4 × 4 | Waste, Water | Coal, Ore, Steel | Uses available groundwater or supplied water. Can consume waste and yield coal, ore and steel. Check groundwater and leave an outlet for the materials. |
| Landfill | 0% | $10,000 | 4 × 4 | Waste | Waste | Stores waste. Connect a collection route and monitor remaining capacity before making it the only waste destination. |
| Recycling Center | 23.2% | $100,000 | 2 × 2 | Labor, Waste, Low voltage | Ore, Steel | Turns waste into ore and steel using labor and low-voltage power. Connect buyers so recovered materials can leave. |
| Park | 0.2% | $1,000 | 1 × 1 | — | — | Local greenery tile without commodity operations. Use it for small spaces. |
| Park (Pond) | 0.2% | $1,000 | 1 × 1 | — | — | Pond variant of parkland, with no commodity operations. This group can appear in existing cities. |
| City Park | 0% | $125 | 3 × 3 to 20 × 20 | — | — | Drag a 3 × 3 to 20 × 20 area under Land. Park tiles gradually reduce nearby air pollution. Base cost is shown per tile. |
| Monument | 0% | $10,000 | 2 × 2 | Labor | — | Labor advances construction. Plan for a supply of workers while it is being built. Completion contributes to technology development. |
| Rocket Pad | 75% | $700,000 | 4 × 4 | Labor, Goods, Steel | Waste | Consumes labor, goods and steel during construction and produces waste. Plan a reliable supply chain before starting this late-game project. |
| Church | 0% | $6,000 | 3 × 3 | Labor, Goods | — | Uses 2 labor and 1 goods per operating day. Local amenity with a bell sound. Place it where it can stay supplied. |
| Regional airport | 50% | $180,000 | 6 × 6 | Labor, Goods, Low voltage, Water | Waste | Connect any side to track, road or rail. Operating flights animate arrivals and departures and generate service revenue. Upkeep is $30 per day. |
| Grand Prix circuit | 40% | $140,000 | 6 × 6 | Labor, Goods, Low voltage, Water | Waste | Connect any side to track, road or rail. Operating events generate service revenue. Upkeep is $20 per day. |

## Simulation-created objects

| Object | Unlock | Base cost | Size | Accepts | Supplies | How it works and where to build |
| --- | ---: | ---: | ---: | --- | --- | --- |
| Shanty Town | Automatic | — | 2 × 2 | Food, Labor, Coal, Goods, Ore, Steel, Low voltage | Waste | Appears in response to housing pressure. Consumes available supplies and generates waste. Address the housing and supply shortage. |
| Fire | Automatic | — | 1 × 1 | — | — | An incident created by the simulation. Fund fire service and keep access routes open for crews. |

## Fixed operating recipes

These figures are per successful operating day. A building can idle when an input is missing or it lacks room for output. Staffing, demand and other conditions in the object table still apply.

| Object | Inputs | Outputs |
| --- | --- | --- |
| Pottery | 35 labor, 11 ore, 2 coal | 35 goods |
| Blacksmith | 35 labor, 1 steel, 1 coal | 50 goods |
| Textile mill | 35 labor, 37 food, and either 1 coal or 60 low-voltage power | 75 goods |
| All three office styles | 20 labor, 4 water, 20 low-voltage power | 20 base goods plus an education bonus, and 1 waste |
| Police station | 4 labor, 1 goods, and active police funding | Police service and 1 waste |
| Church | 2 labor, 1 goods | Local amenity service |
| Neighborhood cafe | 4 labor, 3 water, 1 low-voltage power, 10 food, 2 goods | 1 waste and $12 in operating receipts |
| Food hall and bar | 8 labor, 6 water, 5 low-voltage power, 20 food, 8 goods | 3 waste and $22 in operating receipts |
| Technology campus | 8 labor, 2 water, 20 low-voltage power, 4 steel | 60 goods, 2 waste and technology progress |
| Computer factory | 30 labor, 12 water, 120 low-voltage power, 12 steel | 240 goods and 3 waste |
| Car factory | 45 labor, 24 water, 180 low-voltage power, 45 steel | 420 goods and 6 waste |
| Nuclear power station | 65 labor, 180 water | 18,000 high-voltage power and 8 waste |
| Regional airport | 60 labor, 30 water, 200 low-voltage power, 20 goods | 4 waste and $60 service revenue |
| Grand Prix circuit | 35 labor, 20 water, 100 low-voltage power, 12 goods | 3 waste and $45 service revenue |

The airport and circuit figures are gross receipts. Deduct daily upkeep when estimating their effect on the treasury. The regular goods commodity represents products from light industry, offices and factories, including computers and cars.

## Terrain and map tools

| Object or tool | How it works | Best practice |
| --- | --- | --- |
| Grass and bare ground | Buildable terrain with no commodity flow. Groundwater, ore and coal are map properties. | Inspect resource overlays before placing a well or mine. |
| Desert | Map terrain with no commodity flow. | Check water access before starting a district. |
| Tree, Tree2 and Tree3 | Three map vegetation variants. They are separate from the buildable Forest that supplies commodities. | Leave vegetation in open areas where it fits the layout. |
| Water and river | Water terrain blocks ordinary construction and walking. Ports need river frontage. | Plan bridges where streets or rail lines must cross. |
| Flood | Places water terrain where the tool permits it. | Check land and route access before changing the terrain. |
| Query | Opens the object inspector for stock, production and operating status. | Compare current stock with what the building needs for a working day. |
| Bulldoze | Clears a building, tile or selected infrastructure layer. | Select the underground or elevated layer first when removing that track. |
| Evacuate | Toggles evacuation for a building so stock can be cleared. | Keep an outlet connected while emptying the building. |
| Burnt ground | Terrain state left after fire. | Restore access and clear the affected site before rebuilding. |
| Occupied footprint tile | Part of an existing multi-tile building. Query reports on the parent building. | Inspect or remove the building as a whole. |

For connected routes, station catchments, port troubleshooting and crash reports, see the [Player Wiki](https://github.com/Levan7/city-evolution/wiki/Player-Guide). The reference uses the [registered construction list](https://github.com/Levan7/city-evolution/blob/main/src/lincity/modules/all_modules.cpp), [build rules](https://github.com/Levan7/city-evolution/blob/main/src/lincity/lintypes.cpp), [construction menu](https://github.com/Levan7/city-evolution/blob/main/data/gui/buttonpanel.xml) and [English in-game Help](https://github.com/Levan7/city-evolution/blob/main/data/help/en/index.xml).
