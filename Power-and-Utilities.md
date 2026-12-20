# Power and clean grid

[Wiki home](Home) · [Version notes](Versions-and-Sources)

## On this page

- [18. Power, climate and the clean grid](#18-power-climate-and-the-clean-grid)
- [18.1 Voltage and distribution](#181-voltage-and-distribution)
- [18.2 Sources](#182-sources)
- [18.3 Storage and the grid price](#183-storage-and-the-grid-price)
- [18.4 Clean and dirty](#184-clean-and-dirty)

---

## 18. Power, climate and the clean grid

### 18.1 Voltage and distribution

**High voltage** is produced by grid-scale generators. Low voltage is consumed by homes and many businesses; a local windmill produces low voltage directly. The grid can deliver to connected consumers and convert high voltage to low voltage at a 2:1 unit ratio when appropriate. Substations also distribute low voltage within a local area, with radius **up to 14 tiles** based on actual received power. [34.3]

Unlike the original power-line-only explanation, City Evolution supports **road-based distribution**. The network searches continuous conductors with distance losses. It checks the building footprint/perimeter, so the connection need not be on a particular facing side.

| Connected tile | Loss weight per entered tile |
|---|---:|
| Power line or overhead grid line | 1 |
| Rail / underground / elevated conductor | 2 |
| Road | 3 |
| Track | 5 |

These weights are implementation values, not real electrical units. The delivery ratio for the route is approximately 100 / (100 + accumulated loss). For equal stock and demand, a route with loss 30 can deliver about 77% of the source quantity, before voltage conversion and rounding. A shorter/direct wired connection or upgraded network may improve delivery efficiency. Flood interruptions can break a route. [34.3]

Example layouts: **windmill → connected track/road → homes**, or **grid generator → power lines / connected transport → substation → neighborhood**. Check actual output, available stock, route continuity, voltage and demand. A building in a geometric coverage area is not necessarily receiving enough electricity.

### 18.2 Sources

| Source | Kind | Output | Notes |
|---|---|---|---|
| Coal Power Station | Dirty | High-voltage | Burns coal. Can also burn **fuel gas** piped from a refinery to cut its coal use. |
| Solar Power Plant | Clean | High-voltage | Output follows daylight and cloud. |
| Solar farm | Clean | High-voltage | Utility-scale, 5×5. |
| Grid wind turbine | Clean | High-voltage | 45% technology. |
| Nuclear power station | Clean | High-voltage | Needs labor and water. Makes waste. |
| Waste-to-energy plant | Dirty | High-voltage | Burns waste. |
| Local windmill | Local | Low-voltage | For nearby homes and farms. |

The **City Outlook** tab shows **Sunlight for solar** as a percentage. It changes with the time of day and the weather. [34.2]

### 18.3 Storage and the grid price

- A **Grid battery** charges from surplus high-voltage power and releases it into shortages on the same grid.
- **Grid trade price** (what the grid pays and charges per unit when a connected port trades power): **2¢ normally**, **1¢ when sunlight for solar is 70% or more**, and **6¢ during a heat wave or a grid outage**. [34.2]

### 18.4 Clean and dirty

For the *Clean grid* goal (section [22](Nature-and-Weather#22-challenges-and-achievements)), solar plants, solar farms, wind turbines and nuclear stations count as **clean**. Coal power stations and waste-to-energy plants count as **dirty**. [34.2]
