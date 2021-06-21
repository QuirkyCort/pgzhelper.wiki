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

### Points
There are functions to detect if a circle, a rect (AABB), or a rect (OBB) is colliding with a point. There are however, no functions to detect collision between a point and another point, or a point and a line.

In games, points are useful to represent small objects such as bullets, where the radius of the object can be safely ignored without much loss of accuracy. Points collision are the fastest to calculate.

If the point is fast moving (eg. moving 40 steps at a time) and the target is small (eg. 10 pixels radius), you may find that the point may "jump" pass the target without colliding with it. Avoid this by either...
1. Making multiple small sub-steps within each update (...make 8 moves of 5 steps each within a single update(), checking for collision after each small move)
2. Use a line to represent the path of the point.

### Lines
There are functions to detect if a line is colliding with a circle, rect (AABB), rect (OBB), or another line.

Lines provide some additional functions to detect the nearest point of collision and the distance to this point. Examples:
* line_circle_XY() : Returns the XY coordinate of the nearest collision point.
* line_rect_dist() : Returns the distance between the first point in the line and the nearest collision point.
* line_rect_dist_squared() : Same as line_rect_dist(), but returns the square of the distance rather than the actual distance.

Lines can be used to represent the path of a fast moving object such as a bullet. This lets us accurately detect collision regardless of the size of the target or the speed of the bullet. However, if there are multiple collisions (eg. bullet path collides with a shield and a player), you may need to perform additional steps to see which collision occurs first (eg. if the bullet collision with the shield is nearer, then the player is safe, else the player is hurt).

If you just need to find which is the nearest collision, use **_dist_squared()** as this is faster than using **_dist()**. Only use **_dist()** if you need the actual distance.

###