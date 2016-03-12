*@DontBelieveMe recently made drastic modifications to the Physics system*
# The state of neon2d's physics
I'm not super good at math. I can calculate stuff and maybe make a simple formula for gravity but when it comes to physics I have almost no experience. Because of this, neon2d's _Physics_ class is... a work in progress. That being said, collisions I _can_ do, so I'm starting there and building from there. People who know 2d physics (or a good library), please contribute!

# neon2d.Physics
Physics functionality is now available through the _neon2d.Physics_ namespace (`using neon2d.Physics`). This changed in commit `4cda730`

# Rectangles
The most basic body in neon2d is a rectangle, a body with an _x coordinate_, _y coordinate_, _width_, and _height_. You can set one up using the _Rect_ class.
```c#
Rect rectangle1 = new Rect(0, 0, 70, 70);
```
And another one, that fits inside _rectangle1_:
```c#
Rect rectangle2 = new Rect(10, 10, 50, 50); //fits within rectangle 1
```
Done! Two rectangles are now set up, but how to we know if they're colliding? We can use _intersects(Rect other)_ within our first _Rect_ (_rectangle1_).
## .intersects(Rect other)
All the actual collisions stuff happens within _.intersects_. We can use this in an if statement as a _boolean_:
```c#
if(rectangle1.intersects(rectangle2))
{
  // The rectangles are colliding!
  colliding = true;
}
else
{
  // The rectangles are not colliding
  colliding = false
}
```
As seen above, bool values set while colliding should be unset when not colliding to prevent the same thing from triggering over and over.
## .intersects(Vector2x other)
This method checks if a 2D vector is inside of the rect.
This method works the same for _Vector2i_ s and _Vector2f_ s.
In order to see if our vector is inside the rect we use _Rectangle.intersects(Vector2x other)_.
For example:
```c#
Rect rectangle = new Rect(0, 0, 100, 100);
Vector2i point = new Vector2i(50, 50);
if(rectangle.intersects(point))
{
  // The point is in the rectangle!
}
```