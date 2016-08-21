**Please read [This](https://github.com/CosmosOS/Cosmos/wiki/Creating-a-GUI---The-basics), before you read this.**

Assuming you have a display driver and the rings system under the belt, adding a mouse is quite easy.

It is recommended that you use a _**double Buffer**_ for this or the screen will flicker a lot.


First we create a mouse
```csharp
public static Mouse m = new Mouse();
```
Next you want to initialize the mouse with your screen size
All that remains is to draw it, (note you want to redraw every frame)
```csharp
display.SetPixel(m.X,m.Y,40);
display.SetPixel(m.X+ 1,m.Y,40);
display.SetPixel(m.X + 2, m.Y, 40);
display.SetPixel(m.X, m.Y + 1, 40);
display.SetPixel(m.X, m.Y + 2, 40);
display.SetPixel(m.X+ 1, m.Y + 1, 40);
display.SetPixel(m.X + 2, m.Y + 2, 40);
display.SetPixel(m.X +3 , m.Y +3, 40);
```

More Details [Here](http://www.codeproject.com/Articles/842576/Cosmos-Large-Cursor-GUI-tutorial)