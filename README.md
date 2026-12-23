# 2D Physics Engine

[![AI-DECLARATION: assist](https://img.shields.io/badge/䷼%20AI--DECLARATION-assist-fef9c3?labelColor=fef9c3)](https://ai-declaration.md)

A 2D physics sandbox written in C++17 using SFML and Dear ImGui. It explores motion, vector mathematics and collision response through a custom physics implementation.

![Simulation preview](https://github.com/Parven05/2D-Physics-Engine-SFML/assets/101796812/fb1fe3ab-006e-4425-ae8c-cccd8e03defa)

## Features

- Circle motion with configurable gravity and damping
- Circle-to-circle and window boundary collisions
- Adjustable collision restitution
- Real-time simulation controls and FPS display
- Custom 2D vector implementation

## Getting started

Requires Visual Studio 2022 with C++ support and vcpkg.

1. Set up vcpkg and restore SFML 2.6.1.
2. Open [2D-Physics-Engine.sln](2D-Physics-Engine.sln) and select **x64**.
3. Enable vcpkg manifest mode, remove the legacy static SFML settings as described in the guide, then build and run with **F5**.

Follow the [setup guide](docs/getting-started.md) for detailed instructions.

## Documentation

| Guide | Description |
| --- | --- |
| [Getting started](docs/getting-started.md) | Setup, build and simulation controls |
| [Architecture](docs/architecture.md) | Components and simulation loop |
| [Motion and vectors](docs/motion-and-vectors.md) | Coordinates, integration, gravity and damping |
| [Collision detection and response](docs/collisions.md) | Circle collisions, restitution and overlap correction |

## Limitations

- **Physics accuracy.** Gravity is scaled by mass and damping only affects positive velocity components. See [Motion and vectors](docs/motion-and-vectors.md).
- **Collision handling.** Circle pairs are checked twice per frame, even while moving apart. Collision responses can depend on traversal order. See [Collision detection and response](docs/collisions.md).
- **Scalability.** All-pairs collision checks grow quadratically, making the upper ball-count setting expensive.
- **Stability.** Variable time steps and discrete collision detection can miss fast-moving objects. Circle colors are randomized on every draw, causing flicker.

## AI declaration

The project was developed without AI assistance. AI was used only for documentation. See the [AI declaration](AI-DECLARATION.md) for details.

## License

Licensed under the [MIT License](LICENSE).
