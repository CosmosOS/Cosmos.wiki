**Updated by ShiningLea as of April the 6th of 2020.**
**NOTE: There is the Cosmos Graphics Subsystem, but right now you can't do much with it. This tutorial will use a proper VGA driver instead of CGS.**

# Creating a GUI - The basics
Creating a GUI in Cosmos is hard. The code itself is easy to understand, but most of the tutorials out there are quite outdated and no longer work. Once you have a screen object the rest is quite simple but most COSMOSers get stuck at the first hurdle.

## VGA Driver
First, we need a VGA Driver. This is the core of every GUI. Here, we will use VMware's SVGA II driver. To do so, add a line in your code like so:
```c#
public static void InitGUI()
{
   Cosmos.HAL.Drivers.PCI.Video.VMWareSVGAII driver = new Cosmos.HAL.Drivers.PCI.Video.VMwareSVGAII();
}
```

Well done. Let's now set a `Mode` for our driver. It will basically set the resolution of your screen.
```c#
driver.SetMode(800, 600);
```

Please note that the driver we're using has a 32-bit only color depth.
And now, let's clear the screen with blue:
```c#
driver.Clear(0x255);
```

In order to calculate uint (RRGGBB) colors, you will have to go to this website:
`https://www.shodor.org/stella2java/rgbint.html`
The format is: `0xRGB INT`. For example, if RR is 0, GG is 0 and BB is 255 (basically pure blue) then it will be: `0x255`.

Now to call your method in the `Run()` method of your kernel, and... BOOM! A working SVGAII driver with a blue screen.

Well done! You now have a working VGA (or SVGAII) driver, ready to be used. It's way more complete than CGS for now, and so is better to use.

On the next page, you'll learn how to properly make a flawlessly moving mouse!

~ ShiningLea