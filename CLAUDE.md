# CLAUDE.md

# Project Overview

This project is an interactive 3D portfolio built with **TypeScript**, **Three.js**, and **Vite**.

The goal is **not** to create a traditional website with 3D effects. Instead, the project should feel like a small game that happens to present a portfolio.

The visitor pilots a low-poly ship through a hub of open space, discovering planets that represent parts of the portfolio. Flying to a planet and landing on it reveals that section's content.

It should feel like a game. It doesn't need to be one. Controls stay simple and guided — never flight-sim complexity.

---

# Core Design Principles

## Navigation Through Flight

There is no traditional navigation bar.

The visitor discovers sections by piloting the ship to the planet that represents them.

Piloting the ship is the primary navigation method.

---

## Guided, Not Simulated

Ship movement should be easy to pick up immediately — no learning curve.

Movement is constrained (a bounded plane or loose path toward visible planets), not free 6DOF flight.

The priority is that it *feels* pilotable, not that it simulates real flight.

Avoid controls that are hard to use or that let the visitor get lost in space.

---

## Game Feel

Everything should feel alive.

Examples:

- smooth ship and camera movement
- animated environments
- floating/rotating planets
- particle systems (starfield, trails)
- ambient sounds
- subtle animations
- responsive interactions

Avoid static scenes.

---

## Information Through Landing

Each planet represents one portfolio section. Landing on a planet reveals its content via a 2D overlay UI (a "ship's computer" readout), layered over the 3D scene rather than replacing it.

The 3D space is for navigation and discovery. The overlay is for reading.

Instead of:

- Skills page

Create:

- Skills planet → overlay showing a constellation/list of technologies

Instead of:

- Experience page

Create:

- Experience planet → overlay showing a chronological timeline

Instead of:

- Projects page

Create:

- Projects planet → overlay showing project entries

Information should feel discovered through flight, then read through the overlay.

---

# Technical Stack

- TypeScript
- Three.js
- Vite

No React.

No UI framework unless absolutely necessary. The landing-content overlay is plain DOM/CSS or Canvas2D, not a component framework.

---

# Folder Structure

src/

    engine/
        Game.ts
        SceneManager.ts
        CameraController.ts
        Renderer.ts
        AssetLoader.ts
        Input.ts
        Audio.ts
        Time.ts

    worlds/
        Space/
        Projects/
        Skills/
        Experience/
        Contact/

    entities/
        Ship.ts
        Planet.ts
        FloatingObject.ts

    systems/
        NavigationSystem.ts
        AnimationSystem.ts
        LandingSystem.ts

    ui/
        Overlay.ts
        Tooltip.ts
        Dialogue.ts

    assets/
        models/
        textures/
        audio/
        fonts/

    shaders/

    utils/

Build only what the current milestone needs. This structure is the target shape, not a checklist to stub out upfront — see Development Philosophy.

---

# Architecture

Use composition over inheritance whenever possible.

Avoid large God classes.

Prefer many focused classes.

Example:

Planet

- rendering
- animation
- landing trigger

LandingSystem

- detects proximity/landing
- manages transition into the overlay
- manages transition back to space

Game

- owns main loop
- updates systems
- handles scene lifecycle

---

# Coding Style

Use modern TypeScript.

Enable strict mode.

Avoid "any".

Prefer immutable data.

Prefer explicit typing.

Write self-documenting code.

Keep functions small.

Avoid deep nesting.

---

# Naming

Classes

ShipController

Planet

SceneManager

Methods

update()

enter()

exit()

land()

load()

dispose()

Variables

shipPosition

planetRadius

currentWorld

---

# Rendering

Target 60 FPS.

Minimize allocations inside the render loop.

Reuse objects when possible.

Dispose of geometries, textures, and materials correctly.

Lazy-load large assets.

---

# Asset Pipeline

Models

.glb

Textures

.webp

Compressed where possible.

Keep assets lightweight and low-poly.

---

# Camera

The camera should feel cinematic, third-person, trailing the ship.

Priorities:

- smooth interpolation
- easing
- momentum
- subtle idle movement

Avoid abrupt transitions.

---

# Interaction

No UI buttons floating in the 3D world.

Interaction happens by flying and landing; content is read through the overlay after landing.

Example flow:

Approach planet

↓

Planet glows / prompt appears

↓

Land (mechanic TBD — placeholder transition for now)

↓

Overlay fades in with section content

↓

Exit overlay → return to space

---

# Worlds

Each world (planet) has a distinct visual identity, low-poly aesthetic.

## Space

Hub world.

Contains the four planets.

Peaceful.

Ambient music.

---

## Projects

Planet representing project work.

Landing opens an overlay listing projects, each explorable within the overlay.

---

## Skills

Planet representing technologies.

Landing opens an overlay visualizing skills, ideally showing connections between them.

---

## Experience

Planet representing work history.

Landing opens an overlay with a chronological timeline.

---

## Contact

Planet representing final contact info.

Landing opens an overlay containing:

- social links
- CV download
- contact information

---

# Animation

Every object should have subtle motion.

Examples:

- floating
- rotation
- breathing lights
- drifting particles
- animated emissive materials

Avoid perfectly static objects.

---

# Audio

Audio should enhance immersion.

Use:

- ambient loops
- positional sounds
- landing/thruster effects
- interaction sounds

Avoid excessive music.

Silence is valuable.

---

# Performance

Always consider performance.

Prefer:

- InstancedMesh
- texture atlases
- frustum culling
- lazy loading
- object pooling

Avoid unnecessary draw calls.

---

# Development Philosophy

Build incrementally. Build the minimal engine needed for the current milestone — don't stub out the full folder structure upfront.

Order of implementation:

1. Minimal engine (Game loop, Renderer, SceneManager, CameraController, Input, Time)
2. Space hub with ship movement (guided, constrained navigation)
3. Planets (placeholder low-poly spheres) with proximity/landing trigger
4. Landing transition (placeholder is fine — zoom/fade)
5. Overlay UI system with placeholder content per section
6. Real content per section
7. Audio
8. Polish

Do not optimize prematurely.

Prioritize clean architecture over quick hacks.

---

# AI Assistant Guidelines

When generating code:

- Follow existing architecture.
- Keep files focused.
- Do not introduce unnecessary dependencies.
- Explain complex math where appropriate.
- Prefer readability over cleverness.
- Keep rendering logic separate from gameplay logic.
- Keep gameplay logic separate from UI logic.
- Avoid duplication.
- Refactor instead of copying.
- Only build engine pieces the current milestone actually needs (see Development Philosophy).

If multiple implementation options exist, choose the simplest solution that remains extensible.

Always assume this project will grow into a polished interactive experience rather than a simple portfolio.
