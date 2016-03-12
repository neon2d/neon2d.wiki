__This tutorial assumes you are using a *Console Application*__
__Feel free to replace the names and values in the code snippets with whatever you please__
# Getting started
To get a window up and running with neon2d all you need to do is inherit the _BasicGame_ class.
This class provides a set of virtual functions which should be overloaded.
These functions are
```c#
BasicGame.OnUpdate()
```
and
```c#
BasicGame.OnStart()
```
`OnUpdate()` is run every frame and `OnStart()` is executed once - when the window is loaded.

## Making a window appear
As stated above, all you need to do to get a window up and running is inherit the _BasicGame_ class.
For example:
```c#
using neon2d;

class Demo : BasicGame
{
        public Demo()
                : base(800, 600, "The title of this awesome window!")
        { }

        public override void OnStart()
        {
                 // The Program has started!
        }

        public overide void OnUpdate()
        {
                // This is called every frame!
        }
}
```

Here we provide our width, height and title directly to the base constructor.
```c#
base(width, height, title, [optional] fullscreen)
```

Finally, for our window to appear, we need to create a new instance of _Demo_ within our main method/entry point.
```c#
public static void Main(string [] args)
{
        Demo demo = new Demo();
}
```

Now our window is all set up for _input_ and _rendering_!
To start rendering, move on to "Rendering Basics".
To start getting input, move on to "Keyboard Input".