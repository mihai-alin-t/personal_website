---
date: 2026-07-02
topic: ship-navigation-portfolio
---

# Ship Navigation Portfolio

## What We're Building

A personal 3D portfolio where the visitor pilots a low-poly ship through space, discovering planets that represent portfolio sections (Projects, Skills, Experience, Contact). Flying to and landing on a planet triggers a 2D overlay UI — like a "ship's computer" readout — showing that section's content. It's a solo showcase project, not a job-hunting funnel: the priority is that it *feels like a game*, not that it *is* one.

This supersedes the "walk through portals into dimensions" concept originally described in CLAUDE.md — the core metaphor is now space flight + planets, not on-foot exploration + portals.

## Why This Approach

Considered on-foot/portal exploration (original CLAUDE.md), orbit/point-and-click camera, and full flight-sim controls. Rejected in favor of:
- **Ship + planets over on-foot + portals**: matches the user's actual vision of a "story" — piloting through space to visit destinations feels more like a game than walking between portals.
- **Constrained/guided navigation over full flight sim**: explicit user directive — avoid overengineering controls that are hard to use. The ship should feel pilotable without requiring flight-sim precision (bounded plane or path-guided movement, not free 6DOF flight).
- **2D overlay over in-3D planet surfaces**: much lower scope for v1 while still reading as thematic (sci-fi "computer readout"). In-3D planet surfaces (CLAUDE.md's original "futuristic city," "constellation" ideas) can be revisited later per-planet if desired.
- **Minimal engine, grown incrementally over full skeleton upfront**: matches CLAUDE.md's own "build incrementally, don't optimize prematurely" philosophy. Build just `Game`, `Renderer`, `SceneManager`, `CameraController`, `Input`, `Time` to get one world (the hub/space scene) working, add `Audio.ts`/`AssetLoader.ts` etc. only when a feature actually needs them.

## Key Decisions

- **Core loop**: Ship flies through space hub → approaches a planet → "landing" (mechanism TBD, likely camera zoom/fade transition) → 2D overlay shows section content → return to space.
- **Sections/planets**: Projects, Skills, Experience, Contact — kept from CLAUDE.md.
- **Controls**: Guided/constrained navigation (bounded plane or loose path-following), not free flight-sim controls. Priority is "feels like a game," not full simulation fidelity.
- **Content presentation**: 2D UI overlay per planet, not a fully modeled in-3D surface world. Simpler to build, still on-theme.
- **Visual style**: Low-poly, flat-shaded aesthetic — also helps performance (fits CLAUDE.md's InstancedMesh/lightweight-asset goals).
- **Engine scope**: Minimal viable engine first (loop, renderer, scene manager, camera, input, time), grow other pieces on demand rather than stubbing everything from CLAUDE.md's original folder structure upfront.
- **Content**: Placeholder text/data for all four sections initially; real content slotted in later.
- **Success criteria for v1**: Smooth ship travel and smooth transitions between space and planet overlays. No fixed deadline.

## Open Questions

- Exact "landing" mechanic/animation (zoom, fade, docking sequence?) — deferred, can be a simple placeholder transition initially.
- Ship visual design (abstract probe/ship model) — not yet chosen, low-poly placeholder (e.g., low-poly cone/wedge) fine for v1.
- Whether CLAUDE.md itself should be rewritten to reflect this pivot (portals → planets, on-foot → ship) so future sessions aren't misled by the outdated doc.

## Next Steps

→ Recommend updating CLAUDE.md to reflect this revised vision before implementation, then `/workflows:plan` for implementation details.
