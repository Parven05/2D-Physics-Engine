# Architecture

[Back to README](../README.md)

The engine is organized into a small set of components. SFML handles the window and drawing, Dear ImGui provides the control panel, and the project's own classes handle the simulation.

## Source files

| Component | Responsibility |
| --- | --- |
| [main.cpp](../2D-Physics-Engine/main.cpp) | Creates the game and starts the application. |
| [Game](../2D-Physics-Engine/game.h) | Owns the window, frame loop, event handling and UI. |
| [Sandbox](../2D-Physics-Engine/sandbox.h) | Owns the circle collection and coordinates motion, collisions and drawing. |
| [Shape](../2D-Physics-Engine/shape.h) | Stores position, velocity and mass, with shared physics settings. |
| [Circle](../2D-Physics-Engine/circle.h) | Extends Shape by adding a radius. |
| [Solver](../2D-Physics-Engine/solver.h) | Detects and resolves window and circle collisions. |
| [Vector2](../2D-Physics-Engine/vector2.h) | Represents two-dimensional vectors and provides common operations. |
| [config.h](../2D-Physics-Engine/config.h) | Contains window settings, radius ranges and control ranges. |

## Component relationships

~~~mermaid
flowchart TD
    main["main()"] --> Game
    Game --> Sandbox
    Game --> Solver
    Game --> SFML["SFML / ImGui"]
    Sandbox --> Circle
    Sandbox --> Solver
    Circle --> Shape
    Shape --> Vector2
    Solver --> Circle
~~~

`Game` owns the `Sandbox` and `Solver`. The sandbox stores circles by value in a `std::vector<Circle>`. The solver receives references to individual circles so it can directly update their positions and velocities.

## The frame loop

[Game::Start()](../2D-Physics-Engine/game.cpp) creates the window, initializes ImGui and spawns the initial circles. While the window is open, each frame follows this order.

1. Measure the elapsed time since the last frame in seconds.
2. Process window events and update ImGui.
3. Advance the simulation by calling `Sandbox::Simulate()`.
4. Clear the render window and draw the circles.
5. Draw the controller and display the completed frame.

ImGui is shut down when the game loop ends.

## Inside the sandbox

[Sandbox::InitializeBalls()](../2D-Physics-Engine/sandbox.cpp) clears the circle collection and creates new circles with a shared radius, random positions inside the window and initial velocity components between 100 and 200.

During `Simulate()`, each circle is moved, checked against the window, and then checked against every other circle. The solver modifies colliding circles immediately. Drawing takes place separately through `DrawBalls()`, which uses a reusable SFML circle shape and places its origin at the center.

For a deeper look at motion and the collision solver, continue with [Motion and vectors](motion-and-vectors.md) and [Collisions](collisions.md).

## Current limitations

Mass is assigned during movement instead of object construction. This allows collision checks to encounter a newly spawned object before its mass has been set. Simulation updates also interleave motion and collision handling, which makes results depend on traversal order. Drawing generates a new random color for each circle every frame, causing flicker.

See [motion and vectors](motion-and-vectors.md) for integration behavior and [collision handling](collisions.md) for numerical and performance limitations.