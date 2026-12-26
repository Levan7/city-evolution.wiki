# Economy, taxes and public funding

[Wiki home](Home) · [Version notes](Versions-and-Sources)

## On this page

- [3. The core economy](#3-the-core-economy)
- [3.1 What a city needs](#31-what-a-city-needs)
- [3.2 Homes and people](#32-homes-and-people)
- [3.3 Money](#33-money)
- [4. Taxes and the Budget window](#4-taxes-and-the-budget-window)
- [4.1 Taxes tab](#41-taxes-tab)
- [4.2 Services tab](#42-services-tab)
- [4.3 Automation tab](#43-automation-tab)
- [4.4 Law / Bank tab](#44-law--bank-tab-preview-36)
- [7. Skills, workers and factories](#7-skills-workers-and-factories)
- [7.1 The workforce](#71-the-workforce)
- [7.2 What needs skilled workers](#72-what-needs-skilled-workers)
- [7.3 Staffing and speed](#73-staffing-and-speed)
- [7.4 Flu and pollution illness](#74-flu-and-pollution-illness)
- [7.5 Emergency crews and incidents](#75-emergency-crews-and-incidents)
- [11. Public services and buildings](#11-public-services-and-buildings)

---

## 3. The core economy

### 3.1 What a city needs

Every building has inputs and outputs. The main resources are:

| Resource | What it is | Where it comes from |
|---|---|---|
| Food | Eaten by residents | Farms, markets, food halls |
| Water | Needed by most buildings | Water wells, water towers |
| Power (electricity) | Needed by most buildings and homes | Coal power, wind, solar, windmills, substations |
| Labor (workers) | People who work in buildings | Residents who are housed and employed |
| Goods | Manufactured products | Light industry, heavy industry, workshops |
| Ore, coal, steel | Raw and intermediate materials | Mines, heavy industry |
| Timber, grapes, wine, sparkling wine, spirits | The forestry and wine chain | Wood farms, vineyards, wineries, sparkling cellars, distilleries (section [14](Building-Catalogue#14-building-catalog)) |
| Computers | High-technology product | Computer factory (section [14](Building-Catalogue#14-building-catalog)) |
| Gold, crude oil, fuel gas | Mining and refining | Gold mine, oil well, oil refinery (section [14](Building-Catalogue#14-building-catalog)) |
| Money | Your treasury | Taxes, fares, port trade |

A building runs at a fraction of its capacity. Its **activity** depends on how much of each input it has. For example, a factory that gets only half its ore produces at about half speed. [code]

#### Goods supply in Preview 35

The Stats panel now shows **Goods Ready**: immediate consumer requirements covered by stock, weighted by the goods needed for the next essential purchase or production batch. Empty transport and warehouse storage no longer depress the reading. N/A means there are no active goods consumers. This is a stock-readiness estimate, not a guarantee of tomorrow's production.

Start with pottery, textile mills, blacksmiths, sawmills or port imports as technology allows. Make sure they receive their raw inputs and connect them to markets and freight warehouses. Freight warehouses now recover surplus circulating goods and prioritize low-stock buyers, including occupied homes. If a goods shortage persists, inspect each actual producer, market and consumer rather than building additional empty storage.

Schools now use 30 goods and generate 10 waste per teaching day (formerly 75 and 25). Universities use 150 goods and generate 50 waste (formerly 750 and 250). These changes retain technology and skill-training rates. A pottery producing 35 goods can nominally cover one school, but a university still needs several producers or imports.

### 3.2 Homes and people

- Homes come in tiers: low, medium and high. Each tier has variants. Richer tiers need more food, goods and services. [notes]
- **Housed** people live in a home. **Not housed** people are waiting for housing. The advisors report both, with the number of free places. [notes]
- **Unemployed** people have no job. The advisor counts only housed people for unemployment. [notes]
- Occupancy and electricity are separate: an occupied home can lack power. A shortage affects its living conditions and consumption; do not confuse the powered-home count with population or housing capacity. The advisor warns about homes without power. [34.3]

- **Home sizes.** The original homes hold **50, 100 or 200 people**. A second, denser tier unlocks at 30% technology and holds **100, 200 or 400**. Apartment blocks hold **600**. Dachas, Gothic homes, villas, luxury apartments and skyscrapers start at **70, 80, 90, 355 and 680**. [34.2]
- **Development.** Homes improve from L1 to L3 as land value and services allow, and each level above L1 adds 10% capacity (section [16.3](Technology-and-Development#163-development-levels)). [34.2]

### 3.3 Money

- **Cash** is shown at the bottom-right of the game screen and in the Budget window.
- **Income** comes from income tax, goods tax and port and transit fares.
- **Costs** come from building upkeep (running costs), services, social support and construction.
- The **cash reserve** is the minimum you want in the treasury. The Budget reserve defaults to **$25,000**. The limited mayor separately protects a fixed $25,000 and obeys his annual cap; full autonomy uses an adaptive reserve and a deficit buffer instead (section [9.7](Mayor-and-Autonomy#97-full-autonomy)). The reserve informs tax/funding decisions; it does not prevent all ordinary expenses or manual spending. [34.3]

Crossing into debt no longer opens a repeated warning dialog. A deduplicated City Times notice directs players to the Finance Advisor, while genuinely unaffordable purchases still show a warning.

The Budget window shows last month (or a monthly baseline if no measured month is available): revenue, running costs and balance. The annual financial statistics are a separate historical view. [34.3]

---


## 4. Taxes and the Budget window

Open the window with **F7**. It has four tabs.

### 4.1 Taxes tab

- **Income tax.** The main tax on residents and businesses. The default is **8%**. Each point of income tax is worth roughly income tax revenue divided by the rate. The Budget estimates monthly income tax and the effect of changing the rate. [34.3]
- **Goods tax.** A tax on goods. The default is **1%**. [code]
- **Social support.** Money paid to jobless people, the "dole". The default is **15**. Higher support costs more and keeps unemployed people fed. [code]
- **Tax ceiling for automation.** The highest rate the automatic tax system may set. The default is **15%**. [code]
- **Financial advisor.** Gives a recommended income tax rate and the reason. It is never above the ceiling. [code]
- **Set taxes automatically now.** Sets income tax to the advisor's rate immediately, then reviews it once a month, moving one point at a time. Turn it off with the same button. Changing a tax by hand switches automation off. [code]

**How the advisor decides [34.3]:** it uses the latest measured monthly fiscal history (annual-history fallback when available) and taxable labor, not simply current treasury cash. It estimates non-income-tax receipts and the income tax needed to cover operations.

- When running costs exceed projected receipts, it recommends the rate needed to close the gap, capped by the automation ceiling and the legal income-tax limit.
- When costs are covered but cash is below the configured reserve, it recommends one extra point if possible.
- When cash is greater than four times the reserve and the surplus exceeds one quarter of operating costs, it may reduce the rate toward 8%.
- With no measured taxable labor it cannot calculate a useful rate; establish working businesses and allow the simulation to measure activity.
- Turning automatic taxes on applies the recommendation immediately; later monthly reviews change the rate by one percentage point.

**Worked example (illustrative in-game dollars):** if monthly operating costs are $1,200, non-income-tax receipts are $400 and the measured taxable labor base is $10,000, the projected break-even income tax is (1,200 − 400) / 10,000 = **8%**. If the ceiling were 6%, the projected deficit would still be $200/month. Raising a ceiling is not the only remedy: improve jobs and trade, or reduce expenses.

The legal income-tax limit begins at 30%; the automation ceiling is a separate control, initially 15%. Read section [24](City-Hall-and-Politics#24-happiness-approval-and-elections) for elections and tax referendums.

### 4.2 Services tab

Four funding dials: **Education**, **Health**, **Fire** and **Police**. Each is set from **0% to 200%** in **5% steps**, with 100% as the normal level. [34.2]

Funding is **not map coverage**. It scales service costs and governs whether a service can run. At 5%, a school is eligible to operate on roughly 5 of 100 days **if** supplies are available. Daily eligibility is capped at 100%; above 100%, funding can increase service capacity and response strength where supported, but does not create extra calendar days. [34.3]

| Setting | Practical effect |
|---|---|
| 0% | Funding disabled; funded operations and new dispatches are disabled. |
| 50% | Reduced spending and operating eligibility. |
| 100% | Standard funding; supplies, access and labor still matter. |
| 150–200% | Higher spending; selected service capacities/response are increased. Not extra school days. |

With no schools or universities, education funding costs nothing. [notes]

Each funding change in the window applies at once. Changing a dial by hand switches **Auto funding** off.

**Auto funding** aims at 100% normally or 75% under fiscal pressure. During an outbreak affecting more than 5% of the population, health aims at 125% normally or 100% under fiscal pressure. Routine reviews adjust by at most 10 points per service per month. [34.3]

**The status line** shows flu cases, pollution illness, education level, incident risk and the number of emergency crews.

### 4.3 Automation tab

- **Full autonomy.** The mayor builds and manages his area, and turns on automatic taxes and funding. See section [9](Mayor-and-Autonomy#9-the-mayor). [notes]
- **Mayor: area, budget and pace.** Opens City Hall's Mayor page.
- **Cash reserve.** The amount the automatic systems keep in the treasury.
- **Flu transmission** on or off. See section [7.4](#74-flu-and-pollution-illness).


### 4.4 Law / Bank tab (Preview 36)

- **Corruption:** in a city with at least 100 residents, three consecutive months below 40% police funding or without staffed police can trigger a scandal. Missing funds are deducted from the actual treasury and recorded as a fiscal expense; the first scandal displays a warning and subsequent losses appear in news. Restore funding to at least 60%, supply police stations and build staffed courts. Investigations return part of the outstanding amount each month, faster with justice coverage.
- **Courts:** build a courthouse from Civic at 8% technology. Each working court covers up to 3,000 residents, requires labor and goods, and has modest operating costs. Court coverage improves approval, lowers crime risk and accelerates investigations; it complements police rather than replacing them.
- **Municipal banks:** unlock at 20% technology. Each staffed bank supports a notional loan portfolio of up to $50,000, also limited to $100 per resident. The default annual lending rate is 5%; it is adjustable from 1% to 25%. Interest enters the treasury monthly, and defaults create monthly losses. Rates above 8% increase default risk nonlinearly, especially with unemployment and low approval. Banking stress reduces wellbeing and residential desirability. Keep the rate sustainable and check monthly net revenue rather than maximizing interest.
- These are aggregate simulation rules: the current version does not track individual debt, deposits or household credit histories.


---


## 7. Skills, workers and factories

### 7.1 The workforce

Two kinds of skilled workers exist:

- **Technicians**, trained by **schools**. One fully working school trains about **6 technicians a month**. [code]
- **Engineers**, trained by **universities**. One fully working university trains about **5 engineers a month**. [code]

Training is gradual. One university takes about 8 months to staff one technology campus. [notes]

Skilled people **retire** at about **0.3% a month** (3 per 1,000). Fractions carry over, so a group of 10 still loses people over time. [code]

- **Housing limit:** technicians are capped at **1 per 10 residents**. Engineers have no housing limit. [code]
- **Unhappy cities lose skilled workers faster.** Below 40% approval, the loss rate rises about ten times. [code]

### 7.2 What needs skilled workers

- **Light factory:** needs **6 technicians and 1 engineer**. [code]
- **Heavy factory:** needs **10 technicians and 3 engineers**. [code]
- **Technology campus:** needs **20 technicians and 40 engineers**. [code]

### 7.3 Staffing and speed

- A factory with **no** skilled staff still runs, but at **25% speed**.
- A fully staffed factory runs at **100%**.
- In between, speed rises with the share of staff that exists. Half-staffed means about **62%**. [code]
- A technology campus works a share of days equal to its staffing. At 22% staffing it works about 22% of days. [code]

**Your workforce line in the Overview tells you the shares.** The advisor will say, for example: "Your school did no work last month: it is missing workers or goods, check its roads."

### 7.4 Flu and pollution illness

Two separate illnesses:

- **Pollution illness** comes from air pollution. It reduces the labour available from homes. Clean air and healthcare help recovery. There is no second death penalty. [notes]
- **Flu** is optional and can be switched off in the Automation tab. Prototype rules: about **10 days of incubation, 30 days infectious, 180 days immunity**. Import starts after day 600 in cities of at least 100 residents. Winter spreads it faster. Ambulances help recovery. Turning flu off clears all infections. [notes]

Flu values are game tuning, not medical advice or a model of any real disease.

### 7.5 Emergency crews and incidents

- Fire stations, health centres and police stations send **crews** to incidents.
- Crews travel along roads. Roads are fastest, congested roads slow them, open land and trees slow them more. Water needs a usable crossing.
- **Funding sets crew count:** a funded, non-evacuating station can dispatch up to max(1, funding ÷ 50 rounded down), subject to incidents and routing; 100% supports two crews, 150% three, 200% four. A zero-funded station cannot dispatch. [34.3]
- Fire stations can be built at 1% technology. Ordinary unanswered fires destroy buildings after 600 game days; remaining flames and smoke clear naturally within another 400 days. Civic landmarks have a faster 120-day destruction and 240-day natural burnout timeline, followed by 30 game days of rebuilding. Firefighters can prevent destruction or clear the fire sooner.

---


## 11. Public services and buildings

> Exact costs, sizes, unlock levels and inputs for every building are in the catalog in section [14](Building-Catalogue#14-building-catalog). [34.2]

These buildings provide services. Their **funding** is set in the Budget > Services tab.

- **Schools and universities.** Train skilled workers. See section [7](#7-skills-workers-and-factories).
- **Health centres.** Recovery from illness; ambulances.
- **Fire stations.** Available at 1% technology. Crews fight fires; funding sets crew count.
- **Police stations.** Staffed police reduce incident risk. [notes]
- **Church.** $6,000, 3 by 3 tiles, no technology needed. It takes 2 labour and 1 goods a day, gives +1 technology point a day while it works, and raises the mood of homes within about 8 tiles. A closed church gives no benefit. [notes]
- **Parks and monuments.** Green space and approval. [notes]

Public buildings are optional. A city without a church has no religious penalty. [notes]

---
