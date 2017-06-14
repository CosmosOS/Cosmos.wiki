# Welcome!
Do you want to create a GUI for COSMOS? Well, this tutorial will tell you how to create one! And yes, this does use CGS.
# NOTE
You will need the DevKit, as the UserKit will not work. This is also a tutorial for a C# kernel, so be aware of that.
# Steps
1. First, put `Canvas canvas;` in `public class Kernel : Sys.Kernel`.
2. In a public void, type in `canvas = FullScreenCanvas.GetFullScreenCanvas();`
3. In the same public void, type in `canvas.Clear(Color.Blue);`. You can also replace the color with anything you want.
# Testing
Test your OS, and when it gets to the part when the public void gets ran, you will most likely see 1 color on your screen with nothing on it. That is a good sign, because that means you have successfully created your GUI! In the next part, you will be able to add stuff to the GUI!