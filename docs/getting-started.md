# Getting started

[Back to README](../README.md)

## Requirements

- Windows and Visual Studio 2022 with the **Desktop development with C++** workload, MSVC v143 and a Windows SDK.
- Git and a network connection.
- [vcpkg](https://github.com/microsoft/vcpkg) for SFML dependencies.

The project includes Dear ImGui and ImGui-SFML source files. Its original project configuration also references bundled static SFML 2.6.1 libraries.

## Build and run

### Set up vcpkg

If vcpkg is already installed and available on PATH, run `vcpkg integrate install` once if needed. Otherwise, in PowerShell, choose a directory outside the project and run:

```powershell
git clone https://github.com/microsoft/vcpkg.git
cd vcpkg
.\bootstrap-vcpkg.bat
.\vcpkg.exe integrate install
$env:Path = "$PWD;$env:Path"
```

The PATH assignment applies to this PowerShell session. You only need to enable Visual Studio's user-wide integration once per vcpkg installation.

### Restore dependencies

Open the project's root directory in the same PowerShell session. Create a local project manifest and add the dependency. Run the command to create the manifest only once.

```powershell
vcpkg new --application
vcpkg add port sfml
```

Use SFML 2.6.1 because the source uses the SFML 2 API. In the generated `vcpkg.json`, keep the dependencies and add this version override. Keep the generated `vcpkg-configuration.json` for the baseline.

```json
{
  "dependencies": ["sfml"],
  "overrides": [
    { "name": "sfml", "version": "2.6.1" }
  ]
}
```

### Build in Visual Studio

1. Open [2D-Physics-Engine.sln](../2D-Physics-Engine.sln).
2. Select **Debug | x64** or **Release | x64**.
3. Open the C++ project's properties. Select **All Configurations** and **x64**. Then, under **vcpkg**, set **Use Vcpkg Manifest** to **Yes** and the triplet to `x64-windows`. Keep automatic linking enabled.
4. For both x64 configurations, remove the old `Dependencies/SFML` include and library directory entries, the explicit SFML and bundled dependency library entries, and the `SFML_STATIC` preprocessor definition. Preserve the ImGui include path, inherited settings and `opengl32.lib` required by ImGui-SFML.
5. Build with **Ctrl+Shift+B** and run with **F5**.

Visual Studio uses vcpkg to restore, include and link the package and copy required runtime DLLs. See [Microsoft's MSBuild integration guide](https://learn.microsoft.com/en-us/vcpkg/users/buildsystems/msbuild-integration/) for details.

## First run

The application opens an 800 × 800 window showing moving circles and the **Dynamic Controller** panel.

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

Positive horizontal gravity makes circles move to the right. Positive vertical gravity makes circles move down. Try changing gravity Y and lowering restitution to see how circle collisions change.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Dependency headers cannot be found | Verify vcpkg integration, manifest mode and the x64 triplet. |
| Library or runtime errors | Check the vcpkg build output and ensure automatic linking and app-local DLL deployment are enabled. |
| Compiler or API errors | Verify the toolset and SFML 2.6.1 override. |

Continue with the [architecture guide](architecture.md).