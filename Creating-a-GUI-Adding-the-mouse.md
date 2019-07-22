After you have intialised the screen, adding a mouse is quite simple.
```csharp
//Initialise the canvas
var canvas = FullScreenCanvas.GetFullScreenCanvas();
```

To get the state of the mouse, you can use the [MouseManager](https://github.com/CosmosOS/Cosmos/issues/601) class in Cosmos.System.

First initialize the mouse with your screen size.
```csharp
Sys.MouseManager.ScreenWidth = (uint)canvas.Mode.Columns;
Sys.MouseManager.ScreenHeight = (uint)canvas.Mode.Rows;
```
All that remains is to draw it, (note you want to redraw every frame)
```csharp

Pen pen = new Pen(Color.Red);
int X = Sys.MouseManager.X;
int Y = Sys.MouseManager.Y;
canvas.DrawLine(pen, X, Y, X + 5, Y);
canvas.DrawLine(pen, X, Y, X, Y - 5);
canvas.DrawLine(pen, X, Y, X + 5, Y - 5);

```