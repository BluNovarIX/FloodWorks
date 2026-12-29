# FloodWorks — Mobile Game Direction

**Status:** New authoritative direction, replacing the earlier large-scale management and district-construction specification.

## Product concept
FloodWorks is a casual, satisfying mobile drainage and flood-cleanup simulator. It takes inspiration from the broad appeal of DrainSim—solving local flooding problems with practical tools, clearing drains, moving water and visibly restoring places—but uses its own original art, interface, scenarios and mechanics. It is not a direct copy.

## Core loop
1. Select a job from a compact job board.
2. Load directly into that job's self-contained worksite.
3. Inspect the visible flooding and identify the blockage or water source.
4. Choose a suitable tool from a small, clear tool tray.
5. Complete a short touch interaction: clear debris, dig a small channel, place a simple barrier, or position and start a pump.
6. Watch the water level fall and the area become usable again.
7. Receive a completion grade and reward; unlock tools and more challenging jobs.

## Camera and navigation
- Use a fixed, readable top-down / slight isometric worksite camera.
- The player sees the actual job location, not an abstract district overview.
- No district-versus-section system in the core gameplay.
- No map-marker hunting or tapping tiny map targets to find work.
- A job card opens the correct worksite directly. A simple objective arrow or highlight may guide the player within the scene.

## Touch-first controls
- Large tap targets and short contextual toolbars.
- Tap a drain or object to select it.
- Drag to place a pump, barrier or simple channel segment where appropriate.
- Tap/hold or swipe for simple actions such as raking debris or digging.
- Clear visual feedback for selected tool, target, water level and objective progress.
- Keep menus compact and avoid covering the active work area.

## Tools and mechanics
Start with a small set:
- Rake / drain rod: clear visible debris from grates and drains using a short, forgiving interaction.
- Shovel: remove a small obstruction or dig a short diversion channel.
- Portable pump: place in a flooded area, connect automatically and switch on.
- Simple barrier: stop or redirect incoming water.
- Later unlocks can add larger pumps, improved tools and specialist equipment.

Water simulation should be lightweight and understandable: water occupies visible low areas, flows along simple paths, responds to drains, channels and barriers, and reduces as pumps operate. It must look satisfying without attempting expensive real-fluid physics.

## Jobs
Use self-contained handcrafted or procedurally varied scenarios such as:
- Blocked street drain.
- Flooded garden or courtyard.
- Waterlogged road.
- Flooded small shop or workshop.
- Overflowing ditch or stream.
Each job has a clear goal, visible problem, limited tool requirement and completion condition. Early jobs should teach one mechanic at a time.

## Progression
Keep progression light:
- Earn money / stars from completed jobs.
- Unlock a few new tools and upgrades.
- Unlock more job scenarios and slightly more complex challenges.
- Optional time or quality bonus, but no punishing timers.
No staff management, detailed company accounts, land purchases, district unlocking, or complex business simulation in the core experience.

## Visual direction
- Bright, polished, stylised 2D/2.5D graphics.
- Detailed enough to make streets, drains, buildings, water, mud, debris and equipment immediately recognisable.
- Strong water colour and animation feedback: flowing, draining, rippling and clearing.
- Friendly, clean mobile-game presentation; readable at phone scale.
- Use original assets and a consistent visual language.

## Scope exclusions
The previous direction's large expandable districts, named map sections, plot ownership, freeform city development, complex underground networks, staff/team management, depots, loans, investors and multi-panel management interface are removed from the core game. Do not reintroduce them unless the user explicitly asks.

## Design rule
Every screen and mechanic must support the immediate loop: **find the water problem → choose a tool → fix it → watch the water clear → earn a reward**. If a feature makes this harder to understand or awkward on a phone, simplify or remove it.
