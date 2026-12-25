# Nature, weather and regional events

[Wiki home](Home) · [Version notes](Versions-and-Sources)

## On this page

- [13. Land, environment and nature](#13-land-environment-and-nature)
- [21. Seasons, weather and regional events](#21-seasons-weather-and-regional-events)
- [21.1 Seasons](#211-seasons)
- [21.2 Weather](#212-weather)
- [21.3 Regional events](#213-regional-events)
- [22. Challenges and achievements](#22-challenges-and-achievements)
- [22.1 Challenges](#221-challenges)
- [22.2 Achievements](#222-achievements)

---

## 13. Land, environment and nature

> Exact costs, sizes, unlock levels and inputs for every building are in the catalog in section [14](Building-Catalogue#14-building-catalog). [34.2]

- **Land tools** (Land category) clear, terrace and shape the ground, and plant forests.
- **Pollution** comes from some industry and power plants. It causes pollution illness (section [7.4](Economy-and-Budget#74-flu-and-pollution-illness)) and lowers desirability nearby. [notes]
- **Water** is needed by most buildings. Water wells and water towers provide it.
- **Trees and forests** slow vehicles and crews. They can be cleared with the bulldoze tool. [notes]

---


### Large coastal maps (Preview 38 Hotfix 1)

New natural terrain maps of 150×150 tiles or more have a navigable, winding coastline along the southern edge. The coastal band now scales with map size, approximately as follows:

| Map size | Approximate coastal band |
|---|---:|
| 150×150 | 4.5% |
| 200×200 | 6% |
| 300×300 | 9% |
| 400×400 | 12% |

Rivers and estuaries add a variable amount of water. Medium maps keep natural, narrower rivers and substantially more contiguous land. Tiny disconnected surface-water patches (fewer than 12 tiles) are removed before ecology is generated, and wet soil no longer randomly becomes a water tile. Underground water remains available. Ports still obey their existing placement and navigation rules.

These changes apply only to newly generated terrain. Existing city saves and the flat barren sandbox are unchanged. In an existing city, the bulldozer can clear unwanted water tiles manually.

## 21. Seasons, weather and regional events

<img src="https://raw.githubusercontent.com/Levan7/city-evolution/v0.34.3-preview/tests/ui-baselines/1920x1080/climate-goals.png" alt="City Outlook reference view" width="560">

*City Outlook reference view (repository UI regression reference; layout may differ slightly in the current build).*

### 21.1 Seasons

- Winter is December to February, Spring is March to May, Summer is June to August, Autumn is September to November.
- **Farm output** follows the season: **85%** in winter, **100%** in spring, **110%** in summer, **105%** in autumn. [34.2]
- In the City Outlook tab, **Seasons** can follow the **city calendar** (default) or run **quickly** (about two minutes per season) to watch the cycle.

### 21.2 Weather

- **Weather: Automatic** produces seeded weather events across seasons (clear, cloud, rain, storm and snow); the City Outlook button cycles Automatic → Snow → Clear outside the holiday override. Event timing is preserved across saves. [34.3]
- **Snow** builds up on grass, bare ground, trees, gardens, farmland and rooftops, and melts slowly. Open water, moving people and the map layers stay unchanged.
- **Christmas in your city** runs from **November 15 through January 15**, inclusive, using your computer's local date. Snow falls and settles even in a simulated summer. Look for Christmas trees in parks and along streets, and strings of colored lights on buildings and streetlamps. City Outlook shows Holiday snow and temporarily locks the weather control. On January 16 your saved preference takes effect again. Ordinary seasonal snow can still fall.
- **New Year's Eve** brings a one-time fireworks show. Keep the city view open from 23:59 on December 31 through local midnight. Rockets rise over the rooftops and the show builds to a finale over 24 seconds. Starting a game on January 1 or reaching a new year on the simulation calendar won't trigger it.
- **Hotfix 3 visuals:** animated frames and snow layers are prepared together; trees have stronger patchy snow coverage and snowfall density scales with screen size (about 209 flakes at 720p and 471 at 1080p). Roads, objects and buildings remain readable. Existing seasons and simulation rules are unchanged. [34.3]
- **Sunlight for solar** (City Outlook) shows how much sun reaches solar plants right now.
- The **People visible** toggle shows or hides walking residents.

The new Gothic home, both styles of City Hall and Parliament participate in the existing seasonal snow overlays, rainy weather and night lighting. Snow coverage is intended to preserve visible roofs and building identity. Hotfix 2 reduces the Gothic home and City Hall sprite heights without changing their footprints; the snow layers and lights follow the resized artwork.

### 21.3 Regional events

From the fourth month of a city's life, a **regional event** can appear. Each month has about a **3-in-19 chance** of one, and it lasts about **18 days** in the middle of the month. The schedule is **seeded per world**, so no two cities get the same calendar. The City Outlook tab shows "No regional alert" or the current event. [34.2]

| Event | What happens |
|---|---|
| **Heat wave** | Homes need **one third more water** and the grid is under load. |
| **River flooding** | Low-lying waterfront roads and businesses may be interrupted for the duration. |
| **Grid outage** | Fuel-powered plants have restricted output. A **Grid battery** can cover the shortage. |

Heat waves and outages push the **grid trade price** to 6¢ per unit (section [18.3](Power-and-Utilities#183-storage-and-the-grid-price)). Plan for them with spare water and storage.


## 22. Challenges and achievements

### 22.1 Challenges

On the **Create World** screen, the **challenge button** picks a goal. The goal runs from the day the world is created. The City Outlook tab shows the goal text and progress. [34.2]

| Challenge | How to win |
|---|---|
| **Clean grid by year 40** | Within 40 years (48,000 days), have **at least 12 homes, all powered**, with **clean generation feeding the grid and no dirty generation** (section [18.4](Power-and-Utilities#184-clean-and-dirty)). |
| **Export port economy** | Earn **$100,000 of exports in one year** while owning at least one port. |

### 22.2 Achievements

Achievements are saved with the city and announced when earned. [34.2]

| Achievement | Condition |
|---|---|
| Clean grid | The Clean grid goal is met. |
| Export port | The Export port goal is met. |
| Tourist destination | A hotel, an airport and at least two attractions (section [20.3](Industry-and-Trade#203-the-tourist-destination-achievement)). |

### Civic buildings in winter

City Hall, Parliament, the courthouse and municipal bank use the existing building snow masks, day/night lighting and weather effects. Weather changes the visual surfaces; it does not change the independent crime, court and banking formulas.
