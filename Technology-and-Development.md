# Technology, land value and map views

[Wiki home](Home) · [Version notes](Versions-and-Sources)

## On this page

- [15. Time, technology and costs](#15-time-technology-and-costs)
- [15.1 Time](#151-time)
- [15.2 The technology level](#152-the-technology-level)
- [15.3 Costs rise with technology](#153-costs-rise-with-technology)
- [15.4 What unlocks when](#154-what-unlocks-when)
- [16. Neighborhoods, land value and development](#16-neighborhoods-land-value-and-development)
- [16.1 Land value](#161-land-value)
- [16.2 Property prices](#162-property-prices)
- [16.3 Development levels](#163-development-levels)
- [16.4 New home forms](#164-new-home-forms)
- [16.5 Redeveloping idle factories](#165-redeveloping-idle-factories)
- [17. Map views and the Property window](#17-map-views-and-the-property-window)
- [17.1 Minimap views](#171-minimap-views)
- [17.2 Map layers](#172-map-layers)
- [17.3 The Property and redevelopment window](#173-the-property-and-redevelopment-window)

---

## 15. Time, technology and costs

### 15.1 Time

- One **day** is one simulation step. One **month** is **100 days**. One **year** is **1,200 days**. A new city starts in January of year 0. [34.2]
- Seasons follow the city calendar: **Winter** is December to February, **Spring** is March to May, **Summer** is June to August, **Autumn** is September to November. Farm harvests follow them (section [21](Nature-and-Weather#21-seasons-weather-and-regional-events)). [34.2]

### 15.2 The technology level

The technology level is shown as a percentage. 100% is 1,000,000 points, so 1% is 10,000 points. [34.2]

- An **Elementary School** adds **2** points on every day it teaches. A **University** adds **4**. Churches and Monuments add more (sections [11](Economy-and-Budget#11-public-services-and-buildings) and [13](Nature-and-Weather#13-land-environment-and-nature)).
- Below **1.1%**, technology also rises by 2 points a month on its own.
- Above 1.1%, technology **decays every month** by about 0.2% of its own value, and faster in large cities. Past 100% it decays faster still. [34.2]
- The practical rule: technology is not permanent. Keep schools and universities funded and running, or it drifts down. Buildings already standing keep working, though some (such as coal power) become less efficient, and you cannot place new buildings that need more technology than you have.

### 15.3 Costs rise with technology

For classic buildings the price grows with the technology level. [34.2]

> price = base cost × (1 + multiplier × technology%), where technology% is a fraction from 0 to 1.

Examples: an Elementary School costs $10,000 at 0% and $260,000 at 100%. A starter home costs $1,000 at 0% and $26,000 at 100%. Power lines cost $100 and $300. Newer buildings (everything added from Preview 22 on, plus the Solar farm, Nuclear station and apartment blocks) have fixed prices.

Build early and cheap where it matters: expensive classic buildings are far cheaper while technology is low.

### 15.4 What unlocks when

| Technology | Unlocks |
|---|---|
| 0% | Homes (small, medium, large), Market, Farm, Water Tower, Police station, Track, Bus stop, Bus terminal, Freight warehouse, Ore Mine, Pottery, City Park, Land Fill, Forest, Monument, Church |
| 0.1% | Elementary School |
| 0.2% | Park |
| 0.3% | Blacksmith |
| 1% | Fishing station, Wood farm |
| 1.2% | Sports Palace |
| 2% | Neighborhood cafe, Vineyard, Gold mine |
| 2.2% | Fire Station |
| 2.5% | Textile Mill |
| 3% | Local windmill, Jewelry shop, Sawmill |
| 3.5% | Port |
| 4% | Dacha, Rail, Passenger railway station |
| 5% | Winery, Road, Local delivery hub, Power Line, Coal Power Station, Power Substation |
| 8% | Distillery, Oil well |
| 8.5% | Coal Mine |
| 10% | Underground metro track, Underground metro station, Elevated metro track, Elevated metro station, Freight distribution center, Neighborhood cinema |
| 11% | Hospital |
| 12% | Oil refinery |
| 14% | Villa |
| 15% | Food hall and bar, Sparkling wine cellar, University, Hotel |
| 16% | Light Industry, City museum |
| 17% | Steel Works |
| 20% | Football Stadium, Amusement park |
| 23.2% | Recycling Center |
| 25% | Technology campus |
| 30% | Dense homes (small, medium, large), Convention center |
| 32% | Regional hospital |
| 33% | Waste-to-energy plant |
| 35% | Luxury apartments |
| 38% | University campus |
| 40% | Grid battery, Grand Prix circuit |
| 42% | Solar farm |
| 45% | Grid wind turbine |
| 50% | Solar Power Plant, Computer factory, Regional airport |
| 52% | EV charging station |
| 60% | Ivory / blue apartments, Red brick apartments, Sand / green apartments, Cyan glass offices, Charcoal / bronze offices, Art Deco offices, Car factory |
| 62% | Residential skyscraper |
| 64% | Data center |
| 75% | Nuclear power station, Rocket Pad |


## 16. Neighborhoods, land value and development

### 16.1 Land value

Every tile gets a **land value score from 0 to 100**. A tile starts at **50**. Nearby buildings add or subtract points. Each effect reaches **8 tiles** and is strongest next to the source (the weight fades to zero at 9 tiles). Only the strongest source in each category counts. [34.2]

| Category | Effect | Sources and weight |
|---|---|---|
| Green | + | Park or pond 15, City Park 22 |
| Access | + | Active bus stop, station or metro stop 13 (a stop that is not working counts only 3) |
| Services | + | School, health centre, regional hospital, university 17 |
| Shops | + | Market, café, food hall, hotel, convention center, amusement park, cinema 12 |
| Heritage | + | Church or museum 8 (16 inside a historic district) |
| Nuisance | − | Heavy industry, oil refinery, coal power, tip, coal mine, oil well 24 |
| Congestion | − | Busy roads, up to 25 |
| Pollution | − | Pollution at the tile divided by 10, up to 44 |

### 16.2 Property prices

The **estimated price per tile** is **$100 plus the score squared divided by 4**. Score 0 is $100, score 50 is $725, score 60 is $1,000 and score 100 is $2,600. The Property prices map layer is colored red below $606 (score about 45) and green from $1,000 (score 60). [34.2]

### 16.3 Development levels

Homes, office towers, cafés and food halls **develop** automatically. Each has a level, **L1 to L3**, shown in its info panel. A home's capacity grows **10% per level above L1** (L3 holds 20% more than L1). [34.2]

- A building **improves** after a run of consecutive checks in which it is *thriving*: it has people, power, food and work, and the land value at its tile is at least **60 + 12 × its level**.
- A building **declines** after a run of checks in which it is *suffering*: empty, unfed, unpowered, or standing on land value below **35**.
- Inside a **gentrification** district the run needed is **half as long**. Inside a **historic** district levels are preserved.

### 16.4 New home forms

As neighborhoods improve, low-rise homes can be redesigned into a **Dacha** (stage 1) and a **Villa** (stage 2). Districts served by transit can grow **Luxury apartments** and **Residential skyscrapers**. All four also appear in the Homes drawer, with their own technology thresholds (section [14](Building-Catalogue#14-building-catalog)). [34.2]

### 16.5 Redeveloping idle factories

In a gentrification district, an idle factory site with land value of at least 60 (and not under overhead power lines) can reopen as a **Hotel** (if visitors are coming), a **Food hall** or a **Café**, if the city can afford it and the site touches a road. The news line reads "An idle factory site has reopened as …". The Property window's "View top sites and conversion proposals" lists the candidates. [34.2]


## 17. Map views and the Property window

### 17.1 Minimap views

Number keys switch the minimap view. [34.2]

| Key | View |
|---|---|
| ` (backquote) | Normal map |
| 1 | Starvation (food) |
| 2 | Unemployment |
| 3 | Power |
| 4 | Fire cover |
| 5 | Sports (cricket) cover |
| 6 | Health cover |
| 7 | Traffic |
| 8 | Pollution |
| 9 | Coal |
| 0 | Commodities |

### 17.2 Map layers

The **Property and redevelopment** window (City Hall, City Outlook tab) offers seven **map layers** drawn on the main map. [34.2]

| Layer | Meaning |
|---|---|
| Normal view | No overlay |
| Property prices | Red below $606, green $1,000 or more per tile |
| Development | Red L1, yellow L2, green L3 |
| Goods | Red below target, green supplied |
| Labor | Red below target, green staffed |
| Power | Red marks homes without electricity |
| Pollution | Green below 50, red at 200 or more |

<img src="https://raw.githubusercontent.com/Levan7/city-evolution/v0.34.3-preview/tests/ui-baselines/1920x1080/property-desk.png" alt="Property and redevelopment tools" width="560">

*Property and redevelopment tools (repository UI regression reference; layout may differ slightly in the current build).*

### 17.3 The Property and redevelopment window

- **Show property prices on the map** and **Return to normal map**.
- **Draw a gentrification zone** and **Draw a historic district**. Drag on the map to mark the zone. **Esc** cancels. Historic districts preserve building levels. Gentrification can speed up redevelopment.
- **View top sites and conversion proposals** lists the best idle-factory sites (section [16.5](#165-redeveloping-idle-factories)).

The window's own text says *L cycles map views* and *V returns to the normal map*. I could not find those two keys in the source, so treat them as **[check in game]**.
