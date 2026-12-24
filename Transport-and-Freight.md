# Transport and freight

[Wiki home](Home) · [Version notes](Versions-and-Sources)

## On this page

- [8. Transport](#8-transport)
- [8.1 Roads, tracks and power lines](#81-roads-tracks-and-power-lines)
- [8.2 Buses](#82-buses)
- [8.3 Rail, metro and elevated lines](#83-rail-metro-and-elevated-lines)
- [8.4 Traffic and vehicles](#84-traffic-and-vehicles)
- [8.5 Freight and warehouses](#85-freight-and-warehouses)

---

## 8. Transport

### 8.1 Roads, tracks and power lines

- **Tracks** unlock immediately; **Rail** at 4% technology; paved **Road** at 5%. Tracks are a useful starting network.
- Roads and tracks can carry commodities, connect bus stops and distribute electricity. Rail and dedicated power lines also conduct power.
- A transport connection is not proof of delivery. Two disconnected road islands, a flooded route, a missing buyer or insufficient capacity can still stop a supply chain.
- Bridges, rail and tunnels have their own placement and connectivity rules. For power specifically, see section [18](Power-and-Utilities#18-power-climate-and-the-clean-grid).

Connect each footprint to the appropriate network from any accessible side. Check the actual inventories and transport reports before building duplicates. [34.3]

### 8.2 Buses

| Facility | Footprint | Base cost | Walking catchment from its edge |
|---|---:|---:|---:|
| Bus stop | 1×1 | $800 | 8 tiles |
| Bus terminal | 2×2 | $7,500 | 14 tiles |

Catchment is a **reachable square area**, not guaranteed coverage through water or other buildings; pedestrians can reach a building edge but cannot walk through a building. Stops need connection to a continuous street/track route, labor and power to serve passengers. [34.3]

A commute is **home → walk to stop → ride → walk to destination**, with capacity at both stops. The network estimates journey cost; longer routes, longer walks and higher fares reduce expected trips. Local destinations already within walking reach do not require a transit trip. Shopping and work trips are separate. [34.3]

Default fare is $1 for bus and $2 for rail/metro/elevated; fares can be adjusted up to $10. Higher fares can reduce passenger demand, so watch riders and revenue together. A line may be connected but unstaffed or unused.

**Visible service (Preview 36):** buses and early-era horse carriages shuttle along actual connected street paths between staffed stops, pausing at endpoints. Several shuttles can cover a network (up to 32 visual routes per connected network); the animation represents service, not an individual passenger roster.

**How to diagnose a bus route:** open **Transport report**. If disconnected, inspect both endpoints and the continuous route; if unstaffed, inspect labor/power; if connected and staffed with very few trips, inspect reachable homes/workplaces/shops, local walking alternatives, distance, fare and endpoint capacity.

### 8.3 Rail, metro and elevated lines

- **Rail** (Rail category): passenger stations and track.
- **Metro** (Metro category): underground lines and stations.
- **Elevated** (Elevated category): raised lines and stations.
- Rail station catchment extends up to 30 tiles from the edge; metro and elevated up to 20. Walking still requires a reachable area. The network also supports qualifying transfers between modes. [34.3]

Stations and tracks need technology to unlock. Rail has its own prerequisites. [notes]

### 8.4 Traffic and vehicles

- Motor traffic depends on **technology**, not elapsed time:
  - **Below 10% technology:** horses and carriages only.
  - **At 10%:** 1% motor traffic.
  - **10% to 30%:** gradual transition.
  - **30% and above:** all traffic is motor vehicles. [notes]
- Vehicles visualize street activity. Freight/commodity transfer and passenger calculation are simulation systems; watching a vehicle sprite alone does not establish whether a shipment or commute succeeded. Congested transport also affects land value and emergency response. [34.3]

### 8.5 Freight and warehouses

This is the logistics layer.

- **Freight warehouse** (Freight category): about **$6,000**, 2 by 2 tiles. [code/notes]
- A warehouse **collects and distributes goods** to nearby businesses and markets that are connected to it by roads or tracks. Its distribution search reaches up to **48 transport tiles** for a regular warehouse, **96** for a distribution center and **16** for a local delivery hub. The hub handles food and goods; the larger facilities serve broader freight chains. A warehouse's local service radius also applies to its local collection/distribution. [34.3]
- If a producer has goods but no connected buyer, the advisor says so: for example "Ore Mine has no buyer". Connect it to a warehouse, a market or a factory that needs its goods. [code]
- Warehouses are also used for **export through ports**. [notes]

Freight conserves stock: goods moved from one place are removed from the source. Each tile has a capacity. [code]

---
