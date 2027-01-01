# 3D Game Engine in C++

A 3D game engine written from scratch in C++ and OpenGL: its own math library, renderer, physics, resource and scene management, and a two-game demo built on top of it.

Final thesis in Game Design and Development — Universidad San Jorge, Zaragoza, 2022–23.
**[Read the thesis (PDF, 84 pages, English)](GameDesignThesisGermanSanchez.pdf)**

![The engine running the asteroids demo](docs/img/asteroids-demo.png)

## Status

The source code for this project has been lost. The thesis is what remains, so this repository documents the engine rather than shipping it; every figure below comes from the PDF.

It is also a final-year undergraduate project. It is kept as a record of what I built at the time, and is not representative of how I write C++ today.

## Overview

The engine is a hybrid between an entity-component system and an object-oriented one. Entities are collections of components addressed by ID and laid out so that related data stays close in memory, as in an ECS; unlike a pure ECS, the components carry their own logic, and a single component manager iterates over them instead of a separate system per component type.

Everything — managers and components alike — implements a common `RootBehaviour` interface, which defines the lifecycle hooks the engine calls: awake, start, update, destroy.

| | |
|---|---|
| Language and tooling | C++, OpenGL, Visual Studio 2022 |
| Dependencies | OpenGL for rasterisation; standard library containers and JSON. Math, rendering, physics and resource handling written from scratch |
| Entities | Hybrid ECS — components with behaviour, iterated by one manager |
| Components | Transform, Collider, RigidBody, MeshRenderer, Camera, Light, AudioSource, AudioListener |
| Managers | Game, Scene, Entity, Render, Physics, Resource, File, Time, Input, Sound — singletons coordinated by the game manager |
| Math | Vector, Matrix and Quaternion types implemented with SSE/AVX intrinsics |
| Concurrency | Rendering and physics run on their own threads, joined each frame |
| Serialisation | Scenes saved and loaded as JSON; resources deduplicated by the resource manager |

## Architecture

The game manager orchestrates the others. Each frame it updates every manager in a fixed order, steps physics on a fixed timestep on its own thread, and joins both worker threads before any queued scene change is applied.

<table>
<tr><td width="50%"><img src="docs/img/manager-hierarchy.png" alt="Manager class hierarchy"></td>
    <td width="50%"><img src="docs/img/engine-lifecycle.png" alt="Engine update and lifecycle"></td></tr>
<tr><td><em>Manager hierarchy under the common interface.</em></td>
    <td><em>Update loop and engine lifecycle.</em></td></tr>
<tr><td><img src="docs/img/game-loop.png" alt="Game manager update"></td>
    <td><img src="docs/img/render-pipeline.png" alt="Render loop and rasterisation stages"></td></tr>
<tr><td><em>The update itself, with the render and physics threads.</em></td>
    <td><em>Render loop and the stages of rasterisation.</em></td></tr>
</table>

## Math and rendering

The math types are the one place where the engine is deliberately low-level: vectors, matrices and quaternions are aligned and operated on with SSE and AVX intrinsics rather than scalar loops, since they sit in the hot path of both the transform hierarchy and collision resolution.

The render manager walks the scene, resolves each transform to world space, applies the camera projection, and issues the draw calls with its own shaders and lighting stage. Cameras expose the projection matrix, field of view and clip planes directly.

<table>
<tr><td width="50%"><img src="docs/img/simd-math.png" alt="Dot product with SSE intrinsics"></td>
    <td width="50%"><img src="docs/img/scene-json.png" alt="A scene serialised as JSON"></td></tr>
<tr><td><em>Dot product, written against SSE intrinsics.</em></td>
    <td><em>A scene as stored on disk.</em></td></tr>
</table>

## Demo

Two scenes ship with the engine, switchable at runtime, chosen to exercise different parts of it.

An asteroids-style flight demo covers rendering and physics: free rotation and translation through space using quaternions, a camera that follows by interpolation and widens its field of view with speed, a parented planet and moon to test the transform hierarchy, colliders on ship and asteroids, sound on firing, and a generator that spawns asteroids of varying size and shape around the player.

A snake game covers the rest. It keeps a logical grid mapped onto world positions, steps thirty times a second, and has each segment read its direction from the cell the head wrote — the point being that the same engine runs a game with almost no physics or 3D rendering in it.

## Repository

```
├── GameDesignThesisGermanSanchez.pdf   Full thesis
└── docs/img/                           Figures taken from it
```

![Visual Studio solution](docs/img/project-structure.png)

*The solution as it was, from the thesis — the closest thing left to the codebase itself.*

## Limitations

The engine has no editor, no animation system and no networking, and rendering stops at rasterisation with basic lighting. Collision handles spheres and boxes only. These were scoped out to keep the focus on the core systems rather than breadth.
