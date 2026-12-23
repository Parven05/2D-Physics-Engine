# 2D Physics Engine

[![AI-DECLARATION: assist](https://img.shields.io/badge/䷼%20AI--DECLARATION-assist-fef9c3?labelColor=fef9c3)](https://ai-declaration.md)
[![Maintenance: inactive](https://img.shields.io/badge/maintenance-inactive-orange)](#project-status)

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
| [Architecture](docs/architecture.md) | Components, simulation loop and current limitations |
| [Motion and vectors](docs/motion-and-vectors.md) | Coordinates, integration, gravity and damping |
| [Collision detection and response](docs/collisions.md) | Circle collisions, restitution, overlap correction and performance |

## Project status

Development and maintenance of this project have ended. The source code and documentation are available for learning and reference. You can also fork the project and improve it under its license.

## AI declaration

The project was developed without AI assistance. AI was used only for documentation. See the [AI declaration](AI-DECLARATION.md) for details.

## License

Licensed under the [MIT License](LICENSE).
