# Troubleshooting, FAQ and glossary

[Wiki home](Home) · [Version notes](Versions-and-Sources)

## On this page

- [26. Troubleshooting: "why isn't this working?"](#26-troubleshooting-why-isnt-this-working)
- [27. Frequently asked questions](#27-frequently-asked-questions)
- [25. Glossary](#25-glossary)

---

## 26. Troubleshooting: "why isn't this working?"

Use the advisor (City Hall > All advice). Its messages match these causes.

| Message or symptom | Likely cause | What to do |
|---|---|---|
| Homes without power | Missing/weak connection, insufficient generation or voltage mismatch | Check the grid and building stocks. Connect a generator by road/track or power line; shorten loss-heavy routes or add a suitable substation. |
| Cut-off industry: touches no road | Factory has no road, track or rail | Connect it to the road or rail network. |
| Factories run slowly | Not enough technicians or engineers | Build schools and a university; add housing for skilled people. |
| Training has stopped | School or university did no work | Check its roads, workers and goods. |
| Housing shortage: people waiting | More people than homes | Build homes near food, water and jobs. |
| Harvest cannot leave | Farm storage is full | Connect farms to roads or rail; add a market or warehouse. |
| No storage (farm) | No warehouse nearby | Build a freight warehouse. |
| X has no buyer | Producer's goods have no connected buyer | Connect to a warehouse, market or factory. |
| Advice: too many engineers needed | Campus needs more engineers than exist | Build a university; wait for training. |
| Taxes always too low / going broke | Costs above tax income | Raise income tax (Budget > Taxes) or let the advisor set it. |
| Mayor "cannot spend yet" | Limited mode must retain $25,000; full mode uses adaptive protection | Inspect the Mayor report, annual cap, mode, income and protected cash. Lowering the Budget reserve does not remove the limited mode floor. |
| Buildings greyed out | Technology too low | Research via schools and universities; check the tooltip. |
| A building is greyed out in the menu | Not enough technology, or a requirement is missing (a university for a campus, enough homes for a café) | Raise technology (section [15](Technology-and-Development#15-time-technology-and-costs)). Click the greyed button to read the exact reason. |
| A classic building costs more than it used to | Costs rise with technology | Build expensive classic buildings early (section [15.3](Technology-and-Development#153-costs-rise-with-technology)). |
| Exports stopped | The product is red in Foreign Trade: closed until next year | Wait for the new year, or export a different product (section [19.1](Industry-and-Trade#191-choosing-what-to-trade)). |
| Solar output is low | Night or cloud cover | Add a Grid battery or another source (section [18](Power-and-Utilities#18-power-climate-and-the-clean-grid)). |
| Water shortage or power alert for a few days | A regional event: heat wave, flooding or a grid outage | Keep spare water and storage (section [21.3](Nature-and-Weather#213-regional-events)). |
| Snow in December in a summer city | Real-calendar override, November 15–January 1 inclusive | Intended; manual weather resumes January 2 (section [21.2](Nature-and-Weather#212-weather)). |
| Settings do not save (Linux) | Unwritable config/save path or disk problem | Hotfix 3 creates missing parents. Check disk space and directory permissions; inspect launch.log/stderr for a warning. [34.3] |
| Bus stop connected but has few riders | Unstaffed, low demand, local walk alternative, long route, expensive fare or endpoint limit | Check both stops, power/labor, destinations, fare and report. |
| Warehouse full / producer still has no buyer | Network split, buyer already full, commodity mismatch or reach limit | Trace the complete supply chain and check inventories at both ends. |

---


## 27. Frequently asked questions

**Why does the city look simpler at maximum zoom-out?** Hotfix 3 uses a cached isometric overview when each tile is about eight pixels wide or smaller. It keeps the actual terrain, road, rail, building and water positions, snow tint and district outlines without drawing thousands of tiny animations. Zoom back in to restore full artwork. Simulation speed and services are unchanged.

**Why can't I build a fire station at the start?** Fire stations unlock at 1% technology. Develop education and technology first. Fires eventually burn out even without crews, and ruined civic landmarks rebuild.

**Why is my house empty?** Homes need food, water and power, and people need jobs. Check the advisor for the missing thing.

**Why does my factory run so slowly?** It lacks technicians or engineers. Each factory needs a set number (section [7.2](Economy-and-Budget#72-what-needs-skilled-workers)). Unstaffed factories run at 25%.

**Why can't I build a technology campus?** It needs a university and schools, enough technology, and enough engineers. It waits for engineers so it does not sit empty.

**Should I let the mayor build for me?** Use **pace careful** at first, a small **district** as his area, and a yearly budget you can afford. Check the report every few years. Turn him OFF if you want to build yourself.

**Should I turn on automatic taxes?** Yes, if you are unsure. Set the ceiling first. Automatic taxes move one point a month, and they stop when you change a rate by hand.

**What does "Funding 50%" really do?** It halves how much of that service's normal running budget is spent. It does not change how far it reaches on the map.

**Is the mayor AI, and does he cheat?** He is a rule-based AI, not a language model. Construction uses normal costs and rules. The limits differ between full autonomy and limited control (section [9](Mayor-and-Autonomy#9-the-mayor)).

**How do I stop the flu?** Turn Flu transmission OFF in Budget > Automation. This also clears infections.

**Can I rename my city?** Yes: City Hall > Overview > Rename the city.

**Why did my save fail?** A failed save shows an error message. Free disk space and try again. Saves are written to a temporary file first, so the old save is not corrupted. [code]

**Where are my saves?** On Windows portable builds, in the PortableData folder next to the game. Startup messages are written to PortableData\launch.log. Linux defaults and save types are in section [23.3](Getting-Started#233-saves-and-files).

**What is the zombie event?** An optional rare event in heavily polluted cities. It can be turned off. [notes]


**What makes land valuable?** Parks, active transit, schools and health care, shops and heritage raise it. Heavy industry, busy roads and pollution lower it (section [16.1](Technology-and-Development#161-land-value)).

**Why did the price of a building go up?** Classic buildings cost more as technology rises (section [15.3](Technology-and-Development#153-costs-rise-with-technology)). Newer buildings have fixed prices.

**How do I earn money from tourism?** Build attractions, an airport and food halls, then hotels to turn visitors into income (section [20](Industry-and-Trade#20-tourism-airports-and-visitors)).

**How do I win the challenges?** Pick one on the Create World screen. *Clean grid* needs 12 powered homes on clean power by year 40. *Export port* needs $100,000 of exports in one year (section [22](Nature-and-Weather#22-challenges-and-achievements)).

**Why does technology go down?** Above 1.1% it decays every month. Keep schools and universities funded (section [15.2](Technology-and-Development#152-the-technology-level)).

---


## 25. Glossary

- **Activity / speed:** how much of its capacity a building uses. Limited by its weakest input. [code]
- **Approval (happy people):** public happiness, as a percentage.
- **Attraction:** a working circuit, amusement park, cinema, museum, convention center, Football Stadium or well-sited City Park. Attractions create visitor demand. [34.2]
- **Base cost:** a building's price at 0% technology. Classic buildings get more expensive as technology rises (section [15.3](Technology-and-Development#153-costs-rise-with-technology)). [34.2]
- **Base price weight:** the number that sets a product's value at a port. The month's quote moves 80% to 120% around it (section [19.2](Industry-and-Trade#192-prices)). [34.2]
- **Cash reserve:** budget target, default $25,000; the limited mayor separately preserves a fixed $25,000 and full autonomy has adaptive protection (section [9.7](Mayor-and-Autonomy#97-full-autonomy)).
- **Clean grid:** both a goal and a description of a power system that uses solar, wind or nuclear and no coal or waste burning (sections [18.4](Power-and-Utilities#184-clean-and-dirty), [22](Nature-and-Weather#22-challenges-and-achievements)). [34.2]
- **Connected:** a building joined to the road, track, power or water network.
- **Crew:** an emergency team sent from a fire, health or police station.
- **Development level (L1 to L3):** how improved a home, office, café or food hall is. Each level above L1 adds 10% capacity to homes (section [16.3](Technology-and-Development#163-development-levels)). [34.2]
- **District:** a named zone with a type and effects (section [6](City-Hall-and-Politics#6-districts)).
- **Engineer:** a skilled worker trained by a university.
- **Flu:** an optional infectious illness (section [7.4](Economy-and-Budget#74-flu-and-pollution-illness)).
- **Freight:** the goods movement system (section [8.5](Transport-and-Freight#85-freight-and-warehouses)).
- **Funding:** the 0–200% spending level of a public service (section [4.2](Economy-and-Budget#42-services-tab)).
- **Gentrification district:** a drawn zone where development moves faster and idle factories can be converted (sections [16.3](Technology-and-Development#163-development-levels), [16.5](Technology-and-Development#165-redeveloping-idle-factories)). [34.2]
- **Goods:** manufactured products.
- **Grid trade price:** what a connected port pays or charges per unit of high-voltage power: 2¢, 1¢ in strong sunlight, 6¢ in a heat wave or outage (section [18.3](Power-and-Utilities#183-storage-and-the-grid-price)). [34.2]
- **Historic district:** a drawn zone where building levels are preserved and churches and museums are worth more to land value (section [16.1](Technology-and-Development#161-land-value)). [34.2]
- **Housed / not housed:** living in a home, or waiting for one.
- **Labour / workers:** people available for jobs.
- **Land value:** a score from 0 to 100 for each tile, built from nearby parks, transit, services, shops and heritage, minus nuisance, congestion and pollution (section [16.1](Technology-and-Development#161-land-value)). [34.2]
- **Map layer:** a colored overlay on the main map: property prices, development, goods, labor, power or pollution (section [17.2](Technology-and-Development#172-map-layers)). [34.2]
- **Mayor:** the rule-based city manager (section [9](Mayor-and-Autonomy#9-the-mayor)).
- **Pace:** how fast the mayor builds (section [9.3](Mayor-and-Autonomy#93-pace)).
- **Plan:** a five-year strategy proposed by the mayor (section [10](City-Hall-and-Politics#10-five-year-plans)).
- **Pollution illness:** sickness caused by air pollution.
- **Quote:** the monthly price of a product at a port, 80% to 120% of its base price weight (section [19.2](Industry-and-Trade#192-prices)). [34.2]
- **Regional event:** a heat wave, river flooding or grid outage lasting about 18 days (section [21.3](Nature-and-Weather#213-regional-events)). [34.2]
- **Tech level:** progress percentage. It unlocks buildings and traffic types.
- **Technician:** a skilled worker trained by a school.
- **Technology decay:** the monthly loss of about 0.2% of the technology level above 1.1% (section [15.2](Technology-and-Development#152-the-technology-level)). [34.2]
- **Unemployed:** housed people without a job.
- **Visitor demand:** a number from 0 to 40 that grows with working attractions, airports and food halls (section [20.1](Industry-and-Trade#201-attractions-and-visitor-demand)). [34.2]
- **Warehouse:** a freight building that collects and distributes goods.

---
