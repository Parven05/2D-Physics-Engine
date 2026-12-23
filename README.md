# 2D Physics Engine

[![AI-DECLARATION: assist](https://img.shields.io/badge/䷼%20AI--DECLARATION-assist-fef9c3?labelColor=fef9c3)](https://ai-declaration.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A simple 2D physics sandbox written in C++17 using SFML and Dear ImGui. Built as an educational project to explore how physics engines work by implementing motion, vector mathematics, and collision response from scratch.

![Simulation demo](https://github.com/Parven05/2D-Physics-Engine-SFML/assets/101796812/fb1fe3ab-006e-4425-ae8c-cccd8e03defa)

## Features

- Circle motion with configurable gravity and damping.
- Circle-to-circle and window boundary collisions.
- Adjustable collision restitution.
- Real-time simulation controls and an FPS display.
- A custom 2D vector implementation.

## Getting started

1. Open [2D-Physics-Engine.sln](2D-Physics-Engine.sln) in Visual Studio 2022 with the **Desktop development with C++** workload installed.
2. Select **Debug | x64** from the configuration toolbar.
3. Build and run the solution with **F5**.

SFML 2.6.1 and the ImGui integration are included in the repository. See the [setup guide](docs/getting-started.md) for build details and troubleshooting.

## Documentation

| Guide | Covers |
| --- | --- |
| [Getting started](docs/getting-started.md) | Setup, build configuration and simulation controls |
| [Architecture](docs/architecture.md) | Source files, responsibilities and the simulation loop |
| [Motion and vectors](docs/motion-and-vectors.md) | Coordinates, delta time, integration, gravity and damping |
| [Collision detection and response](docs/collisions.md) | Circle and boundary collisions, restitution and overlap correction |

## AI declaration

The engine was developed without AI assistance. AI was used to prepare this documentation update. See [AI-DECLARATION.md](AI-DECLARATION.md) for details.

## License

Released under the [MIT License](LICENSE).
