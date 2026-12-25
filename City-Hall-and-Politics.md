# City Hall, districts, plans and politics

[Wiki home](Home) · [Version notes](Versions-and-Sources)

## On this page

- [5. City Hall](#5-city-hall)
- [5.1 Overview](#51-overview)
- [5.2 Districts](#52-districts)
- [5.3 Plan](#53-plan)
- [5.4 Mayor](#54-mayor)
- [5.5 City Outlook (sky, weather and goals)](#55-city-outlook-sky-weather-and-goals)
- [6. Districts](#6-districts)
- [6.1 Making a district](#61-making-a-district)
- [6.2 District types and their effects](#62-district-types-and-their-effects)
- [10. Five-year plans](#10-five-year-plans)
- [10.1 How a plan works](#101-how-a-plan-works)
- [10.2 Ten plan focuses](#102-ten-plan-focuses)
- [10.3 Plan rules that matter](#103-plan-rules-that-matter)
- [24. Happiness, approval and elections](#24-happiness-approval-and-elections)

---

## 5. City Hall

Open with **F6** or the City Hall button. It has five tabs.

### 5.1 Overview

Shows happiness, elections, businesses, the workforce and the advisor messages.

- **Happy people:** the approval rating. Elections report it. [code]
- **Homes with electricity:** how many homes have power.
- **Workforce:** how many technicians and engineers exist, how many are needed, and how much of the need is met.
- **[Advisors](Advisors)** opens the nine departments. Choose an office to inspect local problems, its tools or a proposed plan. Select **All advice** for the combined report.
- **Rename the city.** Type a new name and press Enter. The name is saved with the city.

### 5.2 Districts

See section [6](#6-districts).

### 5.3 Plan

See section [10](#10-five-year-plans). The five-year plan.

### 5.4 Mayor

See section [9](Mayor-and-Autonomy#9-the-mayor).

### 5.5 City Outlook (sky, weather and goals)

The fifth City Hall tab (older versions call it *Sky*, then *Sky & Goals*) is now **City Outlook**. It holds the controls and facts about the world around the city. [34.2]

- **Day and night** change automatically. The sun rises and sets by itself, and days last about 8 to 16 minutes, nights 3 to 6. [notes]
- **Seasons** (city calendar or quick), **Weather** (Automatic, Snow or Clear; holiday mode temporarily locks the switch), and **People visible** (section [21](Nature-and-Weather#21-seasons-weather-and-regional-events)). [34.3]
- **Sunlight for solar**, **spiritual wellbeing** (how many homes a church serves), **visitor demand**, the **grid trade price** and any **regional alert** (sections [18](Power-and-Utilities#18-power-climate-and-the-clean-grid), [20](Industry-and-Trade#20-tourism-airports-and-visitors), [21](Nature-and-Weather#21-seasons-weather-and-regional-events)).
- The text of your **challenge** and its progress (section [22](Nature-and-Weather#22-challenges-and-achievements)).
- The **Property and redevelopment** button opens the land value tools (section [17](Technology-and-Development#17-map-views-and-the-property-window)).

---


### 5.6 Civic landmarks and public demonstrations (Preview 36)

The City Hall management button remains available whether or not you build a physical hall. The City Hall and Parliament are ceremonial landmarks, with no resource requirements or direct economic bonuses. Query them to see approval, police protection, current status and leading citizen concerns. Only one of each may exist.

**Historic preservation:** a Gothic City Hall does not automatically modernize when technology reaches 25%. If protesters start a fire and it completely ruins the hall, the rebuilt design becomes modern at 25% technology or higher. If firefighters save the building, it remains Gothic; if an ordinary fire ruins it, it rebuilds in its existing style. A new hall placed at high technology starts modern. Parliament remains modern.

Demonstrations are normal even in well-run cities. The monthly chance is 4% at approval 65 or higher, 12% at 40–64, 35% at 20–39 and 60% below 20. Crowds animate and hold signs. A demonstration can escalate into a fire when approval is poor or effective police protection is low. Police coverage depends on budget, supplies, distance, accessible routes and crews already responding. Fund police and fire services, provide access, and address citizens' concerns. Fire stations unlock at 0% technology. With no crew responding, civic landmarks are ruined after 120 game days and their fire burns out 240 game days after ignition. Once the fire is extinguished or burns out, rebuilding takes 30 game days. A crew can rescue the original building or extinguish the ruins sooner. Previously stuck fires in saved cities also resolve.

### 5.7 Crime, theft and justice

Crime risk incorporates joblessness, education, bank stress and public-service coverage, with local police protection affecting the likelihood of theft. The news identifies the named district (or map coordinates) and a modeled contributing risk. Theft removes up to five goods from a residence's actual inventory; the police dispatch to the incident, and a successful resolution restores stolen stock up to the home's available capacity. The visual thief and police response represent the incident. A staffed courthouse improves citywide justice coverage, wellbeing and investigations.

See **F7 → Law / Bank** for crime reports, solved thefts, justice coverage and financial investigations. See the [Budget guide](Economy-and-Budget#44-law--bank-tab-preview-36) for corruption and banking.

## 6. Districts

A **district** is a named, coloured zone you draw on the map. It can cover buildings you have already built.

### 6.1 Making a district

1. Open City Hall, **Districts** tab.
2. Choose the type with **New zone type**.
3. Press **Draw zone on the map**, then drag a rectangle (at least 2 by 2 tiles).
4. Type a name and press Enter.

You can have up to **12 districts**. You can rename, retype or delete them. Deleting a district leaves its buildings in place. In overlapping zones the newest district wins; building membership is evaluated at its origin tile. [34.3]

### 6.2 District types and their effects

| Type | Outline colour | Effect (Preview 35) |
|---|---|---|
| Industrial | orange | With **2 or more factories** inside, the factories run **20% faster**. |
| Technology | blue | A **technology campus** with a school or university in the same district runs **20% faster**. |
| University | purple | Schools and universities inside train **25% more** people. |
| Farming | green | No speed effect yet. The advisor warns about full farm storage and missing warehouses. |
| Trade | yellow | No speed bonus. The advisor warns if it has no port or warehouse. |
| Gentrify | See map | Eligible properties develop sooner; idle factory sites can be proposed for conversion (section [16](Technology-and-Development#16-neighborhoods-land-value-and-development)). |
| Historic | See map | Preserves development levels/character and boosts local heritage appeal (section [16](Technology-and-Development#16-neighborhoods-land-value-and-development)). |
| Residential | mint | Homes with food and water in stock and local pollution below 100 gain 12 desirability points. The mayor prefers housing sites here and avoids major polluters. |

Districts also appear in the advisor messages and in the mayor's work area. Hover over a district with the query tool to see its name and contents in the status bar. [code]

**District visibility:** open City Hall → Districts and select **Hide district outlines** (or **Show district outlines**). The same toggle is also available under Map overlays. This hides permanent district and mayor work-area borders without disabling their effects. The selection is saved with the city; drawing a new district still displays its rectangle.

**Tip:** the district effects multiply the staffing effects in section [7](Economy-and-Budget#7-skills-workers-and-factories).

---


## 10. Five-year plans

The mayor can propose a **five-year plan** for the city. You decide whether it runs.

### 10.1 How a plan works

1. The mayor can propose a plan at a monthly review once there are at least four homes in the work area and residents in the city. You can also draft one from [Advisors](Advisors).
2. Review the targets, reasons and estimated cost. Change the focus, adjust the annual budget in 10% steps with a $5,000 minimum step, or reject the proposal. After rejection automatic proposals wait one year.
3. **Approval switches the mayor on, even if he was off.** Close City Hall and let the simulation run. The mayor works toward the targets each month. The selected area and permissions still apply. You may also build toward the targets yourself.
4. **Auto-approve** requires the mayor to be on. It may authorize a pending draft at the next monthly review. During an active plan you can adjust spending or stop the mayor, but the focus stays locked.
5. After five years the review scores the targets and compares project spending with the estimate. The previous budget returns. A mayor switched off by the player stays off. A mayor who was off before approval returns to advice only.

### 10.2 Ten plan focuses

| Focus | What the mayor aims to build or achieve |
|---|---|
| Livable city | Schools and parks, with earlier healthcare when illness is present. Also targets 70% approval. |
| Skills and education | Schools and a university. Allow four schools per university and time for graduates to enter the workforce. |
| Technology hub | Education and a technology campus. The campus can wait for 20 engineers or three elapsed years. |
| Industry | A supply chain chosen from local gold, timber, ore, coal and technology. Possibilities include a commune with pottery, a wood farm with sawmill, or a producer with a warehouse. |
| Housing | Two additional homes and a market if one is missing. |
| Public transit | Two bus stops. Check they share a street network and have staff. |
| Law and order | A police station and courthouse. Check funding and supplies separately. |
| Clean city | Two parks and a recycling centre. |
| Basic utilities | A well and a windmill. Check underground water and electrical connections. |
| Recovery | A market, or a farm if the area already has a market. The review also checks for nonnegative cash and operating balance. |

### 10.3 Plan rules that matter

- A plan respects the same permission switches as the mayor. If Basic services is blocked, it will not build schools, even if the plan needs them. [code]
- A finished plan never gives the mayor more authority than you left him with. [code]
- Elections review the cabinet every four years. The five-year plan retains its original deadline and targets through an election.

---


## 24. Happiness, approval and elections

Approval is the simulated public satisfaction percentage. The monthly assessment rewards fed, employed and powered homes, amenities and spiritual well-being; pollution, negative cash and income taxes above 20% can reduce it. The reported approval is smoothed across assessments, not an instant rating. Unhappy cities lose skilled workers faster (section [7](Economy-and-Budget#7-skills-workers-and-factories)). [34.3]

**Elections occur every four simulated years** (4,800 days), and report the approval rating. They do not remove the player's building control. The election also affects tax authority:
- The default legal income tax limit is **30%**.
- In City Hall, propose a 10-percentage-point increase. At the next election, approval of 60% or more passes the pending proposal, up to a maximum legal limit of 70%.
- Approval below 50% at an election restores an elevated limit to 30%, clamps the actual rate and automation ceiling accordingly.
- The legal limit is not the actual rate, and is distinct from the automatic tax ceiling.

For example, proposing a 40% limit does not set taxes automatically to 40%; it lets the city use a higher rate after voter approval. Keep the tax burden and residents' conditions in mind.
