# Getting started

[Back to README](../README.md)

## Requirements

- Windows and Visual Studio 2022.
- Desktop development with C++ workload, MSVC v143 toolset and Windows SDK.
- C++17 (already configured for x64).

The repository includes the SFML 2.6.1 headers and libraries in [Dependencies/SFML](../Dependencies/SFML) and the Dear ImGui and ImGui-SFML source files in [2D-Physics-Engine/imgui](../2D-Physics-Engine/imgui).

## Build and run

1. Open [2D-Physics-Engine.sln](../2D-Physics-Engine.sln) in Visual Studio.
2. Select **Debug** and **x64** from the toolbar.
3. Press **Ctrl+Shift+B** to build the solution.
4. Press **F5** to run with the debugger or **Ctrl+F5** to run without it.

The application opens an 800 × 800 window with two small moving circles and a **Dynamic Controller** panel.

For an optimized build, choose **Release | x64**.

## Simulation controls

| Control | Behaviour |
| --- | --- |
| FPS | Displays the current estimated frames per second. |
| Damping | Reduces positive velocity components over time. Range 0 to 200. |
| Enable Gravity X | Shows the horizontal gravity slider. Unchecking it hides the slider and preserves its value. |
| Gravity X | Accelerates circles horizontally. Range −100 to 100. |
| Gravity Y | Accelerates circles vertically. Range −100 to 100. |
| Restitution | Scales the velocities along the circle collision axis after a collision. Range 0 to 1. |
| Total Balls | Selects a new circle count from 2 to 10,000. |
| Reset Simulation | Recreates the circles with random positions and velocities using the selected count and the existing simulation settings. |

Positive horizontal gravity moves circles right, and positive vertical gravity moves circles down. Try changing gravity Y, then lowering restitution to observe how circle collisions change.

## Build troubleshooting

- Use x64. The Win32 configurations include machine-specific paths.
- If SFML or ImGui headers cannot be found, open the solution from its original directory and check that the bundled folders are present. The x64 include paths are based on the solution directory.
- If the linker cannot find an SFML library, verify that the library directory points to `Dependencies/SFML/lib`. Debug and Release use different static library names.
- If the v143 toolset or Windows SDK is missing, install it using the Visual Studio Installer.

The project settings use static SFML libraries and define `SFML_STATIC` for x64.

## Next steps

Read [Architecture](architecture.md) to follow the engine from its entry point to each simulation frame.
