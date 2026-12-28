# FloodWorks

A mobile-first 2D drainage, flood-restoration and civil-engineering simulation.

## Play
Open index.html in a modern browser. The prototype is dependency-free and designed to work on mobile browsers as well as desktop.

## Current prototype
- Stylised Greenbank district map with touch/mouse panning, zoom controls and rotation.
- Surface, underground and infrastructure map layers.
- Mobile-first contextual panels for contracts, construction, network performance, land, equipment and company progress.
- Placeable drainage components with grid snapping and purchase costs.
- Contract acceptance and completion, company funds, experience and levels.
- Local device save using browser storage.

## Controls
- Drag the map to pan.
- Pinch to zoom on touch devices; use + / − as alternatives.
- Use the rotate control to rotate the district.
- Switch map layers with the layer control.
- Select a component in Construction, then tap the map to place it.
- Complete accepted contracts from the Contracts panel.

## Project direction
FloodWorks is being developed from the confirmed game design: fictional expandable districts, separate Progression and Sandbox modes, modular drainage construction, meaningful but approachable network flow, flood restoration, land development, company management and a private local save system.

## Development notes
This is the first playable foundation, not the complete game. Current map and water behaviour are prototype abstractions. The next implementation steps are to separate the game into maintainable modules, add a proper district data model and grid/network graph, implement drainage capacity and water-flow calculations, add distinct game modes and save slots, then expand contracts, land and equipment systems.

No external libraries, paid APIs, advertising SDKs or online services are required by this initial build.
