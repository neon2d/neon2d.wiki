# A brief overview
There are two kinds of input in neon2d, both handled by your _Scene_: keyboard and mouse. This tutorial is going to be covering keyboard input. Before we do anything, add a reference to _System.Windows.Forms_ to your project and import it at the top of your file (`using System.Windows.Forms;`). Done? Great, lets begin.

# Key presses & releases
Keyboard input works a little bit differently in neon than in other tools (Java's _JFrame_'s jump to mind). While we have key down and key up readers, anything triggered through a key down must be stopped through a key up, or else it'll just keep going. Don't worry, you can trigger anything this way as well. Lets set up a new _boolean_ at the top of our file called _movingUp_: `public bool movingUp = false`. Now we can jump to _OnUpdate_ from the _Window_ tutorial where all the action happens.
# Reading input
To read the keyboard input, we can use two functions, both in the _Scene_ class. This is where its helpful to have _System.Windows.Forms_ so we can use the _Keys_ class. Within _OnUpdate_ (I recommend placing it above your rendering), lets add the following:
```c#
if(myscene.readKeyDown(Keys.Up)
{
  //up key is pressed
  movingUp = true;
}
```
Well, the key down is done, now for the release:
```c#
if(myscene.keyUp())
{
  //key was released
  movingUp = false;
}
```
Perfect! The variable will be _true_ when the up key is down, and _false_ when it isn't. However, we can take this farther. The next part is optional, but shows how we can apply this.
# Applying input
__NOTE: This part is optional__
So now we've set a variable based on input, but we can take this one step farther. Below all of our input code, lets add the following:
```c#
if(movingUp)
{
  Console.WriteLine("Gooooing up!"); //this prints the text to the console window
}
```
There we go, you should see console output whenever you press the up key, but not when you release it. This is why the _keyUp_ is important: to keep input from happening infinitely.