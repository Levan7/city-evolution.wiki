# Versions, sources and bug reporting

[Wiki home](Home) · [Version notes](Versions-and-Sources)

## On this page

- [28. Version notes and known limits](#28-version-notes-and-known-limits)
- [28.1 Release timeline](#281-release-timeline)
- [31. Source verification and reporting an issue](#31-source-verification-and-reporting-an-issue)

---

## 28. Version notes and known limits

- This wiki targets **Preview 38 Hotfix 3 / v0.38.3-preview**. New Preview 38 features are documented alongside inherited details. Items explicitly marked [34.3] were checked against that release source. Earlier [34.2], [code] and [notes] values are inherited where not independently rechecked; consult the in-game Help if a detail disagrees.
- The **Godot port** of the game is a separate project. It has a different interface and fewer systems. This wiki describes the C++ game.
- Balance (how hard the economy is) is still being tuned. Long-term city sizes are not fully tested.
- The **interface** can change between versions. Use the in-game Help and tooltips for the current layout.


### 28.1 Release timeline

| Release | Main changes |
|---|---|
| Preview 10 | Four passenger networks (bus, rail, metro, elevated), fares and the passenger report. |
| Preview 12 | Audit and clean-up of Preview 11. City Hall pages restored. |
| Preview 15 | Full mayor autonomy; destination-based street trips. |
| Preview 16 | Management windows pause the simulation while open. |
| Preview 17 | Bus stops recognise tracks; direct transit journeys. |
| Preview 18 | Budget window rebuilt; auto-adjust taxes fixed. |
| Preview 19 | Warehouses at zero technology; transit and power groundwork. |
| Preview 20 | Budget advisor corrected; manual funding 0 to 200%. |
| Preview 21 | Market catchment 14 tiles; warehouses reach 48 transport tiles. |
| Preview 22 | Larger bus catchments; panel overflow fixed. |
| Preview 23 | Month-end autosave; named saves; drag-to-build City Park. |
| Preview 24 | Autosave every 30 minutes; rail and metro catchments. |
| Preview 25 | Port import crash fixed. |
| Preview 26 | Audit fixes: finance panel receipts, building report enlarged. |
| Preview 27 | Local windmills and grid wind turbines separated. |
| Preview 28 | Slower aircraft and cars; fire crew animation. |
| Preview 29 | Fishing, wood farms, sawmills, vineyards, wineries, sparkling wine, distilleries, gold, oil, refinery, jewelry. New installs start with a 100 × 100 map and a starter village. |
| Preview 30 | City Parks painted by dragging any rectangle. |
| Preview 31 | Faster startup: sounds decode in the background and each map sprite is decoded once. |
| Preview 32 | Smarter full-autonomy mayor; timber chain. |
| Preview 33 | Weather, holiday snow and seasons. |
| Preview 34 | Audit fixes and weather improvements. |
| Preview 34 Hotfix 1 | Real-calendar snow override through January 1; save validation and prioritized mayor access planning. |
| Preview 34 Hotfix 2 | Readable accumulated snow restored across terrain and objects. |
| Preview 34 Hotfix 3 | Synchronized visible snow animation frames, stronger tree frost and denser snowfall, scrollable Council advice, first-run folder fixes. |
| Preview 35 | Goods readiness and education balance, Gothic homes, civic landmarks and protests, residential districts, outline visibility, coastal maps. |
| Preview 36 | Historical City Hall preservation, policing and animated theft, corruption investigations, courts, municipal banking, connected bus shuttles, accounting fixes, new ambient music, remastered classic soundtrack and renewed project credits. |
| Preview 37 | Nine advisory departments, election appointments, ten five-year plans, supplier decisions, medical dispatch and a soundtrack selector. |
| Preview 38 | Personal advisor introductions, three new pieces of ambient music, a rebalanced audio mix, Christmas through January 15 and midnight fireworks. |
| Preview 38 Hotfix 1 | Restored effects, 10% music lift, peak protection and land-rich terrain generation. |
| Preview 38 Hotfix 2 | Placement sound, park panning, quieter effects, compact Gothic architecture, non-modal debt notice, early fire stations and finite fires. |
| Preview 38 Hotfix 3 | Cached distant overview, 1% fire station unlock, detached-building cleanup, safer error paths and expanded reliability tests. |

Dates and details are condensed from the release notes. [34.2]
---


## 31. Source verification and reporting an issue

**Edition target:** [v0.38.3-preview](https://github.com/Levan7/city-evolution/releases/tag/v0.38.3-preview). The following source files describe the current C++ implementation.

- [Advisor reports](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/src/lincity/advisors.cpp)
- [Plan targets and approval](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/src/lincity/mayor_plan.cpp)
- [City setup and controls](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/src/lincity-ng/GameCouncil.cpp)
- [Mayor construction, adaptive reserve and ranked routes](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/src/lincity/autonomous_mayor.cpp)
- [Limited mayor, approval, election limits](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/src/lincity/city_evolution.cpp)
- [Taxes, funding and emergency crews](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/src/lincity/civic_services.cpp)
- [District types and bonuses](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/src/lincity/districts.cpp)
- [Transit catchments, fares and routes](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/src/lincity/transit.cpp)
- [Transit constants](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/src/lincity/transit.hpp)
- [Freight network](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/src/lincity/freight.cpp)
- [Road power and substation delivery](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/src/lincity/road_power.cpp)
- [Weather preferences and holiday period](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/src/lincity/city_evolution.hpp)
- [Snow particle rendering and holiday calendar](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/src/lincity-ng/GameViewEffects.cpp)
- [Snow sprite layers and animation](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/src/lincity-ng/GameView.cpp)
- [Configuration and first-run directories](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/src/lincity-ng/Config.cpp)
- [Soundtrack and audio settings](Soundtrack-and-Audio)
- [Original project credits](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/data/gui/upstreamcredits.xml)
- [Release history](https://github.com/Levan7/city-evolution/blob/v0.38.3-preview/CHANGELOG.md)


When filing a bug on [GitHub Issues](https://github.com/Levan7/city-evolution/issues), state:
- Game version and operating system (Windows portable, Linux AppImage or source build).
- World seed/map size, simulated date and relevant real date for holiday weather.
- What you expected, what happened, and exact steps to reproduce.
- A screenshot or brief video, affected building's information panel, and relevant report or log if available.
- A copy of the relevant save when safe to share. Remove personal paths or information from logs before publishing.

Avoid claiming that a preview is fully balanced, all platforms are tested, or a feature is supported when it has only been proposed. Distinguish a suggestion from a confirmed bug and a verified mechanic from a gameplay recommendation.

---
