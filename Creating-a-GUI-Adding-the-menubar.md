## Wut
Alright... So I came across this page and it was empty. So allow me, Lrios4403, to walk you through on how to add a menubar, otherwise known as a taskbar, and that weird little bar at the bottom of Windows.

## Drawing it

First, we need to draw it. ![*insert mind blown image here*](https://media1.giphy.com/media/l0NwHXQy3kUSfFF60/200.webp#5)

First, we need to find the width and the height of our screen. I am currently using 320,200 as my size.

`for(int w = 0; w < 320; w++)`

`{`

`    for(int h = 0; h < 200; h++`

`    {`

`    }`

`}`

Second, we need to get x and y to set it in.

`for(uint w = 0; w < 320; w++)`

`{`

`    for(uint h = 0; h < 30; h++)`

`    {`

`          uint x = w;`

`          uint y = 170 - h;`   

`    }`

`}`


Finally, we need to SET the pixels

`for(uint w = 0; w < 320; w++)`

`{`

`    for(uint h = 0; h < 30; h++)`

`    {`

`          uint x = w;`

`          uint y = 170 - h;`   

`          screen.SetPixel(x,y,30) //SetPixel(x,y,color)

`    }`

`}`

and there we go, we just made a rectangle at the bottom of the screen.

## Mouse Handling

Now we need to sense if the mouse has clicked in the area. Every time we search we need to see if the mouse is clicked


`if (mouse.Buttons == Mouse.MouseState.Left && mouse.y >= 170) //No need to check x`

`     doSomethingIfWeClickedTaskbarOrWhatev();`