# Collision

The collision detection function are provided as static methods in the **Collide** class. This class contains only static methods.

Example:

```
from pgzhelper import Collide

circle_x = 300
circle_y = 200
circle_radius = 50

point_x = 320
point_y = 180

if Collide.circle_point(circle_x, circle_y, circle_radius, point_x, point_y):
    print('Collide with point')
else:
    print('No collision')
```

## Available Shapes

The following shapes are available:
* Point
* Line
* Circle
* Rect (...these are AABB)
* OBB (...these are OBB rectangles)

There are functions available to detect collision between most of these shapes. Exceptions are listed in the section for each shape below.

Some collision detection functions comes with an additional plural form. For example, **circle_points** as opposed to the singular form **circle_point** (...no "s" at the end). The plural forms take a list of the second shape as input and returns the index of the first shape that collides (...or -1 if none of them collides), and are faster than iterating through using the singular form. Note that the first shape to collide isn't necessarily the nearest.

### Points
Points collision are the fastest to calculate, but note that there are no functions to detect collision between a point and another point, or a point and a line.

In games, points are useful to represent small objects such as bullets, where the radius of the object can be safely ignored without much loss of accuracy.

If the point is fast moving (eg. moving 40 steps at a time) and the target is small (eg. 10 pixels radius), you may find that the point may "jump" pass the target without colliding with it. Avoid this by either...
1. Making multiple small sub-steps within each update (...make 8 moves of 5 steps each within a single update(), checking for collision after each small move)
2. Use a line to represent the path of the point.

### Lines
Lines are a little special; they provide additional functions to detect the nearest point of collision and the distance to this point. Examples:

* line_circle_XY() : Returns the XY coordinate of the nearest collision point.
* line_rect_dist() : Returns the distance between the first point in the line and the nearest collision point.
* line_rect_dist_squared() : Same as line_rect_dist(), but returns the square of the distance rather than the actual distance.

Note that all distances are relative to the **first** point provided to the function. While the _XY and _dist functions can be used to detect collision (...they return **(None, None)** or **None** if there are no collisions), they are slower than the normal collision detection function (...those without the _XY or _dist at the end).

Lines can be used to represent the path of a fast moving object such as a bullet. This lets us accurately detect collision regardless of the size of the target or the speed of the bullet. However, if there are multiple collisions (eg. bullet path collides with a shield and a player), you may need to perform additional steps to see which collision occurs first (eg. if the bullet collision with the shield is nearer, then the player is safe, else the player is hurt).

If you just need to find which is the nearest collision, use **_dist_squared()** as this is faster than using **_dist()**. Only use **_dist()** if you need the actual distance.

### Circles
Circle are often good for representing players, enemies, and items. Even if the character isn't perfectly round, you will often find that a circle can provide a reasonably good fit.

Circle collisions are fast to calculate, and the fact that circles are not affected by rotation makes them immune to certain problems faced by other shapes.

## Rect (AABB)
In pgzhelper, **rect** refers to **Axis Aligned Bounding Box (AABB)** rectangles. This means that the top and bottom are always parallel to the X-axis and the left and right edges parallel to the Y-axis.

AABB rectangle collisions are fast to calculate, making them good choices for representing players, enemies, and items.

AABB rectangles can be rotated 90 degrees by swapping the width and the height, but be careful with this, as it can often cause the character to be stuck on walls. It's often best to never rotate an AABB rectangle. If you need to rotate the rectangle to any other angles other than 90 degrees, use an OBB rectangle instead.

## OBB
In pgzhelper, **obb** refers to **Oriented Bounding Box (OBB)** rectangles. These are rectangles that can be rotated to any angles. There are currently no functions to check for collision between an obb and another obb.

OBB collisions are the slowest to calculate, and they should be avoided if possible. That said, the performance is usually acceptable if you only have a hundred or so collisions to check for each update().

OBB collisions benefits the most from the use of the plural form.