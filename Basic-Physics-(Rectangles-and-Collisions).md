*@DontBelieveMe recently made drastic modifications to the Physics system*
# The state of neon2d's physics
I'm not super good at math. I can calculate stuff and maybe make a simple formula for gravity but when it comes to physics I have almost no experience. Because of this, neon2d's _Physics_ class is... a work in progress. That being said, collisions I _can_ do, so I'm starting there and building from there. People who know 2d physics (or a good library), please contribute!

# neon2d.Physics
Physics functionality is now available through the _neon2d.Physics_ namespace (`using neon2d.Physics`). This changed in commit `4cda730`

# Rectangles
The most basic body in neon2d is a rectangle, a body with an _x coordinate_, _y coordinate_, _width_, and _height_. You can set one up using the _Rect_ class.
```
Rect rectangle1 = new Rect(0, 0, 70, 70);
```
And another one, that fits inside _rectangle1_:
```
Rect rectangle2 = new Rect(10, 10, 50, 50); //fits within rectangle 1
```
Done! Two rectangles are now set up, but how to we know if they're colliding? We can use _intersecting(Rect other)_ within our first _Rect_ (_rectangle1_).
# .intersecting(Rect other)
All the actual collisions stuff happens within _.intersecting_. We can use this in an if statement as a _boolean_:
```
if(rectangle1.intersecting(rectangle2))
{
  //the rectangles are colliding!
  colliding = true;
}
else
{
  //the rectangles are not colliding
  colliding = false
}
```
As seen above, bool values set while colliding should be unset when not colliding to prevent the same thing from triggering over and over.