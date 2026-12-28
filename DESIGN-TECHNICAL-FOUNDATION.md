# FloodWorks — Technical Foundation

## Product principles
- Mobile-first input and layout, with desktop support.
- Stylised, bright, readable 2D hybrid top-down/isometric presentation.
- Fictional procedural districts; no dependence on paid map providers.
- Simple construction interactions backed by meaningful drainage/network simulation.
- Progression and Sandbox are separate experiences with separate saves.
- Offline-first; no ads, in-app purchases or pay-to-win systems.

## Initial architecture direction
The first prototype is intentionally a single static HTML file so it can be opened directly from GitHub Pages and tested easily on a phone. As systems mature, split it into:
- src/core/ — game state, time, economy, progression and save management.
- src/world/ — district generation, plots, roads, buildings, camera and map layers.
- src/drainage/ — components, connection graph, capacity, water levels and flow.
- src/construction/ — catalogue, grid snapping, placement previews, costs and build actions.
- src/contracts/ — listings, requirements, job stages, completion grades and rewards.
- src/company/ — staff, teams, equipment, finances and unlocks.
- src/ui/ — responsive panels, navigation, accessibility and settings.
- assets/ — original icons, tiles and audio where required.

## Prototype scope
The first browser build establishes:
1. Responsive game shell and district canvas.
2. Pan, zoom and rotation controls.
3. Surface, underground and infrastructure layers.
4. Basic construction catalogue and grid placement.
5. Contract acceptance and completion.
6. Starter company funds, XP and level.
7. Local save/load.

## Important follow-up work
- Replace placeholder geometry with a proper tile/plot-based district renderer.
- Add explicit Progression/Sandbox creation flow and independent save slots.
- Add real connected drainage network data and automatic compatible connections.
- Implement capacity-based water flow, storage, pumping and surface flooding.
- Add project previews and land purchase/redevelopment workflows.
- Add staff/equipment selection and contract requirement validation.
- Add tutorials, settings, accessibility and robust save versioning.
- Test on iPhone Safari/Chrome and desktop browsers at varied screen sizes.

## Current limitations
- The district is a visual procedural placeholder, not a persistent generated city yet.
- Drainage components are placed and counted but are not yet connected into a simulated hydraulic network.
- Contract completion is currently a prototype action; it does not yet validate equipment, work stages or quality.
- The current local save is a first-pass browser save and does not yet provide multiple save slots or cloud sync.
