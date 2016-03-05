__This tutorial assumes you are using a *Console Application*__
__Feel free to replace the names and values in the code snippets with whatever you please__
# The Window class
The _Window_ class is primarily powered by a _Form_ (_System.Windows.Forms_). All of the _Form_'s properties, events, etc. are handled automatically by neon, but if you wish to modify the _Window_ further, add a reference to _System.Windows.Forms_ in your project. The form is _Window.gamewindow_.

# Creating a _Game_
Before you use a window, you have to set up a _Game_ for it to run under and a _Scene_ to render onto it. Open your _Program.cs_ file and add the following code right above the entrypoint.
```
public static Window mywindow;
public static Scene myscene;
```
__NOTE: These variables are static so we can use them within the entrypoint.__

Now we can use our _Window_ and _Scene_ to render things! Within your entrypoint (or somewhere else loaded on startup), create the classes like so:
```
mywindow = new Window(800, 600, "Window Title!");
myscene = new Scene(mywindow);
```
We're almost there! The next step is to create our _Game_ class, which manages all the updating, rendering, etc. behind the scenes. Lets define it and start it running like so. You'll also need to set up a _void_ to call when updating.
```
Game mygame = new Game(mywindow, myscene, new Action(updatevoid);
mygame.runGame(); //any code after runGame will not trigger until the window is closed, so watch out!
```
Now we're going to create _updatevoid_:
```
public static void updatevoid()
{
//this code triggers whenever the window refreshes
//all your rendering & input goes here
}
```
Now we can save our work and run the game - the result should be a console window, followed shortly by a black _Form_.
To start rendering, move on to "Rendering Basics"