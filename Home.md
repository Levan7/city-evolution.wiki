# City Evolution Wiki

This wiki documents the Preview 29 regional industry update with permanent gold and oil deposits. The reference uses the game source at [`c94e075`](https://github.com/Levan7/city-evolution/tree/c94e075bc118f281dff55b76d87dab5fcee6a1b5).

| Start here | What you will find |
| --- | --- |
| [Object Reference](Object-Reference) | All 93 registered construction types. Includes their build drawer, technology unlock, cost, footprint, storage, operating inputs and outputs, and special placement rules. Terrain and tools are covered separately. |
| [Troubleshooting](Troubleshooting) | Step-by-step diagnosis for shortages, stalled factories, unpowered districts, crowded stops, trade failures, fires and Mayor plans. |

## Starting a city

1. A fresh configuration defaults to a 100 × 100 map with a starter village. You can change the size or disable the village in New World.
2. Check your homes, market, farm and Water Tower with **Query**. Connect their street access and let the city run long enough for inventories to move.
3. Add jobs where residents can reach them. Grow Food and Water deliveries as housing fills. To start producing Goods, connect a pottery to Ore, Coal and Labor, or connect a staffed Wood Farm to a Sawmill once the technology unlocks.
4. Choose an electricity source for your budget and technology. A Local windmill supplies low voltage. Grid sources supply high voltage, which a Substation can convert for nearby low-voltage users.
5. Use the **Transport** report for trips and congestion, **City Advisors** for location links, and the object panel for input stocks. These show different parts of the same problem.

## Reading the reports

- **Inventory** shows what the selected building has. **Production** shows what moved through the operating counters during the reporting period.
- **Storage limit** is inventory capacity. **Operating requirement** is what must be available for a batch. A building can show positive stock while still lacking a full batch.
- **Transport access** means the building touches the relevant route. To deliver a resource, the supplier and buyer also need a usable connection and matching trade directions.
- **Labor** is a simulated commodity. A building's Labor inventory, the city's population and the city's number of skilled workers are separate measures.
- A game month has 100 simulation days. Per-batch recipes and per-month totals use different time bases.

For a support question, identify the build version, object name and coordinates. Include an Inventory screenshot, the nearest supplier and receiver, and any warning. The [Troubleshooting guide](Troubleshooting) explains which checks distinguish those symptoms.
