# Motion and vectors

[Back to README](../README.md)

## Coordinate system

The simulation uses the same coordinate system as SFML's default view. The origin is in the top-left corner of the window.

- Positive X points right.
- Positive Y points down.
- A circle's position represents its center, in screen coordinates.
- Its velocity represents how quickly that center moves along each axis.

For example, a circle at (100, 80) with velocity (50, 0) moves to the right by approximately 50 pixels over one second with zero gravity and damping.

## The Vector2 type

[Vector2](../2D-Physics-Engine/vector2.h) stores two floating-point components, `x` and `y`. Its default constructor creates (0, 0).

| Method | Meaning |
| --- | --- |
| `addVector(v, w)` | Adds two vectors component by component. |
| `subVector(v, w)` | Subtracts one vector from another. |
| `scaleAdd(v, s)` | Adds a scaled vector to the current vector. |
| `scaleSub(v, s)` | Subtracts a scaled vector from the current vector. |
| `scaleVector(s)` | Multiplies the current vector by a scalar. |
| `scalarMultiVector(v, s)` | Assigns the scaled vector to the current vector. |
| `scaleDivide(v, s)` | Divides each current component by the corresponding scaled component. |
| `Magnitude()` | Returns the squared length, x² + y². |
| `DotProduct(v)` | Returns x × v.x + y × v.y. |
| `Normalize()` | Returns a unit vector in the same direction, or zero for a zero vector. |

The arithmetic methods update the receiving object and return the result. `Normalize()`, `DotProduct()`, and `Magnitude()` do not change it.

## Delta time

Delta time (`dt`) is the elapsed time in seconds since the previous frame. It helps keep movement consistent as frame duration changes.

For velocity (120, 0) and `dt = 1 / 60`, the horizontal displacement is 2 pixels in that frame.

## Updating motion

[Shape::Move(dt)](../2D-Physics-Engine/shape.cpp) advances a body in three steps.

1. Set the body's mass to 5 and calculate a force using the shared gravity vector.
2. Update velocity using that force and advance the position using the updated velocity.
3. Apply damping to each positive velocity component.

The motion equations implemented by the current code are

~~~text
force    = mass × gravity
velocity = velocity + force × dt
position = position + velocity × dt
~~~

Updating velocity before position follows the semi-implicit Euler integration pattern.

The implementation uses the gravity-derived force directly in the velocity update. In conventional Newtonian mechanics, acceleration is force divided by mass, so the current gravity slider acts as a scaled acceleration control.

## Shared settings

All `Shape` instances share the static damping, gravity, and restitution settings. The ImGui sliders directly update these settings. The initial values are zero gravity, zero damping, and restitution of 1.

Damping in the current implementation subtracts `damping × dt` from positive velocity components and clamps them at zero. Negative velocity components receive no damping.

Continue with [Collision detection and response](collisions.md).
