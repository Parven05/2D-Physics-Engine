# Collision detection and response

[Back to README](../README.md)

The [Solver](../2D-Physics-Engine/solver.cpp) handles two collision types. A circle may hit the edges of the render window or overlap another circle.

## Window collisions

The solver compares the circle's edges with the window bounds. For a circle at (x, y) with radius r, its edges are

~~~text
left   = x - r
right  = x + r
top    = y - r
bottom = y + r
~~~

When a circle crosses a horizontal or vertical boundary, its position is clamped back into the window and the corresponding velocity component is reversed. Boundary bounces use full velocity reversal regardless of the restitution slider.

## Detecting circle collisions

Two circles overlap when the distance between their centers is less than the sum of their radii.

~~~text
dx = b.x - a.x
dy = b.y - a.y

distance = sqrt(dx² + dy²)

collision = distance < a.radius + b.radius
~~~

For example, circles with radii of 5 and 7 overlap if their centers are less than 12 pixels apart.

## Resolving a collision

`Solver::CircleCollision(a, b)` uses the line connecting the circle centers as the collision axis.

1. Compute the collision angle with `atan2(dy, dx)`.
2. Rotate the two velocity vectors into a coordinate system aligned with the collision axis.
3. Apply the one-dimensional elastic collision equations along that axis and multiply the resulting components by restitution.
4. Rotate both velocities back into the original coordinate system.

Velocity components perpendicular to the collision axis are preserved in the rotated coordinate system.

For equal masses and restitution of 1, the two circles exchange their velocity components along the collision axis. For example, in a head-on collision between circles moving at 20 and −10 pixels per second horizontally, their horizontal velocities become −10 and 20.

## Correcting overlap

Changing velocity alone can leave circles intersecting. The solver also shifts both centers away from each other along the collision axis.

~~~text
correction = (radiusA + radiusB - distance + 1) / 2
~~~

Each circle moves by this amount in the opposite direction from the other. The extra pixel of total separation helps prevent the circles from immediately remaining overlapped due to numerical precision.

## Performance and current behavior

The sandbox checks each circle against every other circle each frame, resulting in an O(n²) algorithm. A simulation with 100 circles performs 9,900 pair checks per frame. The nested loop visits each pair twice.

Other implementation details to keep in mind when revisiting the solver are

- Motion and collision processing are interleaved for individual balls, so the order of circles can affect the result.
- Mass is initialized during `Move()`. In the first frame after spawning, an overlapping circle may be encountered before its mass has been assigned.
- Circle collisions are detected at frame positions. Fast-moving circles can pass through each other between frames.
- The response is applied whenever circles overlap, including cases where their velocities already point away from each other.

These details identify useful areas for future work when experimenting with a more advanced simulation.
