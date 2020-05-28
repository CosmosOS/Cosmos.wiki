# Canvas changes overview
1. We can now Use Canvas on Real hardware due to the implementation of the VGA Driver
2. VGAFonts have been implemented which will help in case of #3
3. Finally we can return from Canvas to text mode!

## More Explanation
With the upcoming merge of the CGSE branch we will get some long awaited features!

Lets start with the obvious: Canvas on Real hardware!

The standard way of adding :
``` C#   
public class Kernel : Sys.Kernel
{
        private Canvas canvas;
        protected override void BeforeRun()
        {
            canvas = FullScreenCanvas.GetFullScreenCanvas(new Mode(320,200,ColorDepth.ColorDepth8));   
            canvas.Clear(Color.Blue);
        }
}
```

of course still works and now supports the VGA Driver, but there is another way we can use to check that it really works:

`canvas = new VGACanvas(new mode(320,200,ColorDepth.ColorDepth8));`
this will specifically load the VGACanvas skipping the auto detection, if you plan on debugging on VMWare/bochs and Real hardware i recommend not using this.
Now you might have noticed that I use the mode 320x200x8, reason for this is that there are more modes available which are sadly somewhat slow at the current implementation point.

Now I am going to combine the features 2 and 3 above as they tie together here.
in our : `protected override void Run()` we can now do the following.
### Warning: 
keep in mind that when using the default font i.e: screenFont.CreateVGAFont() changing the screenFont.CharHeight WILL break the display as VGAFonts do not scale, this is meant for future implementations of font loading abilities.
``` C#
if (Console.ReadKey(true).Key == ConsoleKey.H)
{
        canvas.Disable();
        PCScreenFont screenFont = new PCScreenFont();
        VGAScreen.SetFont(screenFont.CreateVGAFont(), screenFont.CharHeight);
}
```
Well hello , we successfully exited canvas and are back in text mode, but wait what is that? the run is not working as expected *gasp*, ok lets fix this!

Before our `protected static void BeforeRun()` we will add an bool like this `protected static bool enabled;`
now we can fix this by setting `enabled = true` in our Run() after we initialized the canvas. all we have to do now is use `if(enabled) { }` around the ConsoleReadKey to disable the canvas, then we set the bool to false BEFORE we disable the canvas, now our console will work as expected again.

# Custom Fonts:
The Text mode now Supports loading of PSF Font files, a tool to convert those to the string required has been added to the:
[Resources](https://github.com/CosmosOS/Cosmos/wiki/Resources)

Another useful tool to Edit/Create psf files has been updated by Quajak to Python 3 and is available here:
[afe](https://github.com/quajak/afe)
if you already have python installed and get an error about `wx` please run `pip install wxPython`
