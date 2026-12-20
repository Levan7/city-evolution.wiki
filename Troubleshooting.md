# Troubleshooting

> **Historical guide — Preview 29.** For current Preview 34 Hotfix 3, use [Troubleshooting and FAQ](Troubleshooting-and-FAQ), the [Strategy Guide](Strategy-Guide), and the [current Wiki home](Home). Older examples below are preserved for context.

[Home](Home) · [Object Reference](Object-Reference)

For Preview 29 with the permanent-deposit industry update. Start with a specific building and the commodity it needs. Trace the chain from production, through storage and transport, to that building's inventory.

## Supply path checklist

1. **Name the shortage and read the receiving inventory.** Open City Hall → City Advisors and follow the location link for a Goods or Labor shortage. Use Query to inspect the actual object. Look up its full operating recipe in the [Object Reference](Object-Reference).
2. **Check whether the supplier is producing.** Inspect its inputs and output space. A report can show last month's output even after current production stops. Check operating conditions such as daylight, visitor demand, staffing, funding and flood exposure.
3. **Check stock that can leave.** An exporter, importer, warehouse and market can each hold the same commodity with different routing rules. A port set to export is an outlet. A port set to import is a potential supplier if it has stock and staffing. Warehouse reserves and receiving limits can affect quantities.
4. **Follow the route tile by tile.** Both endpoints need access to a usable network. Two disconnected stretches that each touch a building still leave a gap. Follow road or tracks on the correct layer. A warehouse with both road and rail access can hand cargo between modes. Covered bridges, water and floods can affect connectivity.
5. **Check what can enter the buyer.** Markets have receive and supply settings. Some hubs only handle Food and Goods. Full inventories and waste can shut a facility down even if the demanded input reaches it.
6. **Let the simulation advance.** Check inventory at the buyer again after game days pass. Some facilities work in batches every few days. Compare the change before adding another factory.

## Symptoms and actions

### A home needs Goods while the city has plenty

- Follow the Advisor link and inspect the home's Goods inventory.
- Find the local market or an active passenger connection to a stocked market. A warehouse normally supplies markets and other buyers, and the market supplies nearby homes.
- At the market, verify Labor and that receiving and supplying Goods are enabled as needed. Then trace Goods from a producer or import port to the market.
- For local shortages, use an existing stocked route or a local delivery hub where it can reach both ends. For an actual production deficit, add or repair a producer such as [Pottery](Object-Reference#object-29), [Sawmill](Object-Reference#object-81) or [Jewelry shop](Object-Reference#object-100).

### Goods production or a farm is backed up

- Inspect output inventory and Waste. A producer can stall when either lacks space. A port can be set to export the output, and markets or warehouses can take it if their routes and settings allow.
- If a farm is full and houses are hungry, inspect the staffed market serving those houses. Measure actual Food at each stop in the chain. Adding another farm will not reconnect two networks.
- For local food, a working [Fishing station](Object-Reference#object-79) supplies the ordinary Food commodity. It needs navigable shoreline, Labor and an accessible outlet.

### Wood Farm, Vineyard or Sparkling Cellar waits with some stock

- Check the full batch requirements and the operating interval. A Wood Farm with 16 Labor still needs 2 more. It takes 18 Labor plus 12 Water and makes up to 200 Timber every 10 days.
- Follow Timber to a [Sawmill](Object-Reference#object-81). A Sawmill turns 16 Timber and 12 Labor into 44 Goods and 1 Waste. A local delivery hub does not carry Timber. Supply the Sawmill by a supported route or warehouse.
- A Vineyard batches every seven days. A Sparkling Cellar batches every three days and needs Wine, Goods, Labor and low voltage. See both the inputs and output storage for those buildings.

### A port is idle or no export income appears

- Check that the port has at least 100 Labor and that the product has exactly one direction selected.
- Check whether trade for that product is currently closed. Global permission is separate from the checkbox you selected at that port.
- A shipment is a fraction of the eligible stock or space. Very small remaining quantities can fall below the minimum shipment. Imports also need money. Use History and check whether the period includes a completed trade month.
- Set up a land-side freight route and a supplier or buyer. Ports trade resources. They do not produce the resource locally. Grid power uses a power connection instead of a warehouse.
- A full export warehouse may hold some stock in reserve for the city. Read the buyer and source inventories to see what actually transferred. [Port](Object-Reference#object-17)

### A mine or well refuses placement, or a refinery does not help the grid

- Gold Mine unlocks at 2% and the Oil Well at 8%. Select the relevant tool and click a buildable area to open its separate survey purchase. Gold survey costs $3,500 and oil survey costs $9,500. Put the tool's top corner on a highlighted deposit once surveyed.
- Gold and oil deposits do not deplete in this build. Inspect Labor, Water or low voltage as required, plus transport and output storage. Coal and Ore use different reserve mechanics.
- The refinery requires Crude oil, Labor, Water and low voltage. It makes Goods and up to 24 Fuel gas per operating batch. Supply that gas to a coal plant by a freight route that carries Fuel gas. A coal plant still needs Labor and some Coal to operate. Check the plant's Fuel gas inventory to confirm delivery.
- For useful material recovery, use a [Recycling Center](Object-Reference#object-20). For electricity from Waste, use a [Waste-to-energy plant](Object-Reference#object-84).

### Homes show no electricity even though a generator has stock

- Query the source to identify its voltage. Local windmill emits low voltage. Grid wind, coal, utility solar and nuclear emit high voltage. Low-voltage users can be served through the grid distribution rules, including step-down at substations.
- Follow the actual connection. Dedicated wires can cross roads, rail and water. For substations, check live coverage after supply arrives. Maximum reach is 14 tiles, and incoming supply controls the effective reach.
- Check generator inputs, output buffer and current weather or outage. A full output buffer can indicate an unavailable outlet. An already-full battery cannot absorb more power.
- Use a charged Grid Battery for backup on the same connected grid. Its daily transfer limit means stored power and peak deliverable power are separate.

### A bus stop is busy but nearby workplaces need Labor

- Read staffed status, journeys and trips through the stop, then inspect the other end of the route. A bus stop consumes 2 Labor per operating day and has capacity for 200 trips per month. A terminal handles up to 1,000.
- Check walking access from homes to one endpoint and the workplace to another. Water and buildings can block walking even inside an apparent radius. Bus routes follow their road/track corridor, rail follows rail, and metro uses the correct track layer.
- Check occupancy, household supplies and Labor at the actual workplace. Ordinary Labor and skilled coverage are separate. A Technology campus can still operate slowly if the city lacks engineers or technicians.
- A crowded stop can justify another stop or terminal if the additional walking area and service route actually reach the affected people.

### A University, Campus or service is unavailable

- The University unlocks at 15% and requires four elementary schools per university citywide. Count existing universities before planning another.
- The industrial Technology campus requires an existing university and skilled citywide workers for sustained operation. Its recipe also needs Steel.
- The University campus is a separate advanced education building. It needs an existing university, the education budget, Goods and utilities. The Regional hospital requires an existing health centre and the health budget.
- Fire, police and health incidents depend on staffed, supplied coverage and usable response routes. Check the funding settings and bridges before adding duplicate stations.

### An airport, hotel, charger or Data Center earns nothing

- Airport and venues require operable transport access and full supplies. Check the fare, upkeep, operating days and Waste storage. The animation alone is not a revenue report.
- Hotels need visitor demand from the operating tourist economy. Check attractions and the airport before adding rooms.
- EV demand comes from occupied homes reached by nearby paved roads. Check road links to housing, staffing and low voltage.
- A Data center consumes Computers specifically. Route them from a Computer factory or importing port through freight able to handle specialty cargo. Check Water, Labor, low voltage and Waste as well.

### The Mayor pauses or keeps building the same things

- Open the Mayor report. Check mode, allowed construction types, scope, budget or reserve, technology and site availability.
- Budget and unlocks apply to Mayor construction. Five-year plan measurements count structures in the selected area, while some prerequisites and skills are citywide.
- The Mayor can join short, buildable street gaps to deliver stocked supplies. Inspect the destination if the route crosses a boundary, terrain blocks it, or the missing connection involves a rail or metro layer.
- For an unsupported strategic choice, place or configure the relevant industry or trade route yourself. The Mayor uses rules based on the city's conditions and permissions.

### A crash or suspected bug needs a report

Include the City Evolution version or commit, platform, building coordinates, steps to reproduce and the save if it reproduces after load. Include a screenshot of relevant inventory and the Mayor or Advisor report. If available, include the relevant crash log or launcher log. Note whether the issue started after a particular update. These details help distinguish a simulation rule from a broken route or code defect.

## Using the wiki with an assistant

Give the assistant this guide and the [Object Reference](Object-Reference) for the version you play. Ask it to name the specific consumer, identify its full recipe, trace a real connected source, and recommend the first check that distinguishes likely causes. An accurate answer should identify any missing screenshot or stock value rather than assume that citywide Goods, a visual road connection or a maximum coverage preview proves delivery.

[Freight implementation](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/freight.cpp) · [Transit implementation](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/transit.cpp) · [Power routing](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/road_power.cpp) · [Mayor rules](https://github.com/Levan7/city-evolution/blob/c94e075bc118f281dff55b76d87dab5fcee6a1b5/src/lincity/autonomous_mayor.cpp)
