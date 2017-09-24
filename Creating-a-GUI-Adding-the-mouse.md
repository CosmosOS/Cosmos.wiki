**Please read [This](https://github.com/CosmosOS/Cosmos/wiki/Creating-a-GUI-The-basics), before you read this.**

Assuming you have a display driver and the rings system under the belt, adding a mouse is quite easy.

It is recommended that you use a _**double Buffer**_ for this or the screen will flicker a lot.


First we create a mouse
```csharp
public static Mouse m = new Mouse();
```
Next you want to initialize the mouse with your screen size
All that remains is to draw it, (note you want to redraw every frame)
```csharp

Pen pen = new Pen(Color.Red);
canvas.DrawLine(pen, m.X, m.y, m.X + 5, m.y);
canvas.DrawLine(pen, m.X, m.y, m.X, m.y - 5);
canvas.DrawLine(pen, m.X, m.y, m.X + 5, m.y - 5);

```


(PRE CGS)
More Details [Here](http://www.codeproject.com/Articles/842576/Cosmos-Large-Cursor-GUI-tutorial)