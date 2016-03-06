# The state of neon2d's physics
I'm not super good at math. I can calculate stuff and maybe make a simple formula for gravity but when it comes to physics I have almost no experience. Because of this, neon2d's _Physics_ class is... a work in progress. That being said, collisions I _can_ do, so I'm starting there and building from there. People who know 2d physics (or a good library), please contribute!

# Rectangles
The most basic body in neon2d is a rectangle, a body with an _x coordinate_, _y coordinate_, _width_, and _height_. You can set one up using _Physics.Bodies.Rect_
```
Physics.Bodies.Rect rectangle1 = new Physics.Bodies.Rect(0, 0, 70, 70);
```
And another one, that fits inside _rectangle1_:
```
Physics.Bodies.Rect rectangle2 = new Physics.Bodies.Rect(10, 10, 50, 50); //fits within rectangle 1
```
Done! Two rectangles are now set up, but how to we know if they're colliding? We use the _Physics.World_ class.
# The _World_
All the actual physics stuff happens within _Worlds_. You can have multiple _World_s in one project and the same body in multiple _Worlds_. Setting up a world is super easy...
```
Physics.World gameworld = new Physics.World();
```
The collisions are also super easy, once your bodies are setup. _getRectCollision()_ is a _bool_, so you can use it in an if statement like this:
```
if(gameworld.getRectCollision(rectangle1, rectangle2)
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