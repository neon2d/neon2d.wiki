__EDITED: All render functions were condensed into one (commit [ceecd71](https://github.com/neon2d/neon2d/commit/ceecd712fd67c90f3cef8c68c5101684a0c220d9))__

__This tutorial assumes you are using a *Console Library* and have followed the previous *Creating a Window* tutorial__
# Props v. Sprites
Rendering images in neon2d can be done one of two ways: through a _Prop_ or through a _Sprite_. In a nutshell, _Prop_s are static images whereas _Sprites_ cycle through an array of images like a flip-book. Today, we'll be working with _Prop_s, the simpler of the two.

# Creating the Bitmap
The first step to rendering a _Prop_ is the _Bitmap_. For this, you're going to need to reference _System.Drawing_ and then add `using System.Drawing` at the top right where you imported _neon2d_. This will allow you to use Bitmaps and to set the colors of various things in later tutorials. We're going to be spending the rest of our time in _updatevoid_, so jump down there now and create a _Bitmap_ with an image saved on your computer.
```c#
Bitmap myimage = new Bitmap(@"C:/path/to/image/file/theimage.png");
```
There you go, your _Bitmap_ has been created and is ready to be used.
# Rendering the Actual Prop
All we have left is another two lines. This will create the prop at a certain location on screen and will render it.
```c#
Prop myprop = new Prop(myimage, 150, 150);
myscene.render(myprop);
```
__NOTE: The width and height default to the source's width and height but can be modified (right after *x* and *y*).__
If we build and run our project now, you should see your image rendered onto the screen at the position you specified. Rendering a _Sprite is very similar, but requires you to define an _array_ of _Bitmap_s and voluntarily cycle through them (probably once per refresh).