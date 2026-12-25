# Mayor and autonomy

[Wiki home](Home) · [Version notes](Versions-and-Sources)

## On this page

- [9. The mayor](#9-the-mayor)
- [9.1 On and off](#91-on-and-off)
- [9.2 Where he works (area)](#92-where-he-works-area)
- [9.3 Pace](#93-pace)
- [9.4 Money limits](#94-money-limits)
- [9.5 Permissions](#95-permissions)
- [9.6 What he will and will not do](#96-what-he-will-and-will-not-do)
- [9.7 Full autonomy](#97-full-autonomy)
- [9.8 Road repair and connection priorities](#98-road-repair-and-connection-priorities)
- [9.9 Choosing a play style](#99-choosing-a-play-style)

---

## 9. The mayor

The **mayor** is a rule-based city manager. It is **not** a language model and does not plan the whole city optimally. It follows the rules below. [code]

Open the mayor from the **Mayor** button (top right) or City Hall > Mayor.

### 9.1 On and off

- **Mayor ON:** the mayor builds inside his area and budget.
- **Mayor OFF:** the mayor only gives advice and builds nothing. Turning it off is the safe way to play entirely by hand.

**Approving a [five-year plan](City-Hall-and-Politics#10-five-year-plans) turns the mayor on.** He can start building at the next monthly review. Drafting a plan leaves control unchanged. Review **Auto-approve plans** before leaving an unapproved draft with an active mayor.

### 9.2 Where he works (area)

- **Whole city.** Default.
- **A district.** He works only inside one district you name.
- **A drawn zone.** Press **Draw a work zone on the map**. His area is outlined in pink on the map.

He never builds outside his area.

### 9.3 Pace

| Pace | Buildings per month | Road tiles per month |
|---|---|---|
| Careful | 1 | 4 |
| Normal | 3 | 12 |
| Fast | 6 | 30 |

These are the limits. He may build fewer if he has no needs, no money or no permission. [code]

### 9.4 Money limits

- **Yearly budget**, from $5,000 up to $1,000,000. The default is **$10,000 a year**. [code]
- **Limited-control reserve:** he refuses construction that would leave less than **$25,000**, regardless of the adjustable Budget reserve. This is not a rule for full autonomy. [34.3]
- **Yearly mandate limit:** he stops once his yearly budget is spent.

An active plan uses its own budget from $5,000 to $2,000,000 per year. This is a spending ceiling. The treasury must still cover purchases. Money the mayor has already spent this calendar year counts against the cap. The plan review tracks spending on plan projects.

### 9.5 Permissions

- **Basic services** (schools, clinics, fire stations and similar): allowed or blocked.
- **Parks:** allowed or blocked.
- **Roads:** allowed or blocked. When allowed, he connects isolated buildings by finding a route to the road network and building along it. [code]

Turning a permission off makes him skip that kind of building, even inside a five-year plan. [code]

### 9.6 What he will and will not do

- He will **not demolish** anything you built. [code]
- He places buildings using the normal construction and affordability rules.
- He looks for needs such as food, goods, police and housing capacity, and chooses a building for them.
- Limited mode primarily connects isolated buildings. Full autonomy also tries to reconnect disconnected freight supply and demand and plans routes for new projects. It is a rule-based planner rather than a guaranteed optimal network designer. [34.3]

### 9.7 Full autonomy

**Full autonomy** (Budget > Automation or City Hall > Mayor) enables the broader planner, gives service/park/road permissions, selects Fast pace and enables automatic taxes and funding. It can start immediately, using normal building costs and requirements; the selected work area still matters. An approved plan applies its annual spending limit in both modes. Outside an active plan full autonomy uses cash and its adaptive reserve.

| | Advice only | Limited control | Full autonomy |
|---|---|---|---|
| Constructs buildings | No | Within mandate | Within mandate |
| Annual mayor spending cap | — | Enforced | During an approved plan |
| Construction cash protection | — | Fixed $25,000 | Adaptive reserve plus fiscal runway |
| Road planning | Advice | Connect isolated sites | Reconnect supply chains and prioritize needs |
| Tax and service automation | Independently set | Independently set | Enabled when activated |

**Cash protection in full autonomy [34.3]:**

- Under 1,000 residents in the mayor's area: protect the smaller of $1,000 and 10% of treasury cash (never negative).
- At 1,000 residents or more: protect the smaller of the configured Budget reserve and the larger of $1,000 or 20% of treasury cash.
- At 700 residents or more: also estimate six months of monthly operating deficit, with the buffer limited to $50,000. Protect the larger of this buffer and the adaptive reserve.
- No construction on borrowed cash or free funds. The mayor also checks technology, terrain, permissions and remaining monthly construction allowances.

*Illustrative example:* a 300-resident village with $8,000 in cash protects $800 under full autonomy; limited mode would make no construction because it cannot keep $25,000. This difference is intentional: full autonomy can help a small village establish a supply chain.

**Turning automation off:** switching off full autonomy returns to limited mayor rules. To prevent all automatic construction, also turn the Mayor OFF. To control financial policy yourself, verify Auto taxes and Auto funding are off as well. Do not assume that one toggle disables the other systems. [34.3]

The [advisor directory](Advisors) covers all 101 tools. The autonomous planner checks local demand and supplier recipes, including selected factories, farms and workshops. Site-specific tools, manual controls and destructive actions remain under player control. A tool appearing in a briefing does not guarantee automatic placement.

### 9.8 Road repair and connection priorities

Hotfix 1 improved full-autonomy access planning; Hotfix 3 retains it. "Road repair" here means **building missing links**, not paying to repair a simulated pavement durability bar.

The mayor first looks for opportunities to reconnect road components with stocked food/goods suppliers and undersupplied destinations. For isolated sites, he ranks current benefit against route effort; water/bridge routes cost more. An occupied, hungry neighborhood, water/power access, food distribution or an active emergency call can outrank an empty housing plot. Jobs/production and cost of reaching the site also matter. A short useful connection can beat a very long project.

Example: if one empty home and one hungry occupied neighborhood both lack roads, the latter receives more need-based priority, although route costs can change the choice. The mayor builds a legal next segment and reassesses, rather than committing the entire route at once. Check his **report** for the chosen reason or blockage. [34.3]

### Residential districts (Preview 35)

The mayor prefers designated Residential districts when looking for housing sites, and avoids placing major polluters such as heavy industry, coal power and refineries in them. These are placement preferences, not a restriction on the player's manual construction. Well-supplied homes with low pollution gain desirability. To hide map clutter without changing the mayor's permitted area, use City Hall → Districts → Hide district outlines; the same option is available from Map overlays and hides the mayor work-area border as well.

### 9.9 Choosing a play style

- **Hands-on:** keep Mayor OFF and choose tax/funding settings individually.
- **Cooperative:** set a small drawn zone or district, Careful pace and an annual cap. Review decisions before widening the area.
- **Autonomous:** enable full autonomy and let the mayor establish or expand the settlement. Monitor tax/funding after activation, and review supply, cash and the monthly report. This mode is not guaranteed to solve every map or economy.
