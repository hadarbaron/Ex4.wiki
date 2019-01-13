![](https://www.google.com/search?q=%D7%A6%D7%99%D7%95%D7%A8+%D7%A9%D7%9C+%D7%A4%D7%A7%D7%9E%D7%9F&tbm=isch&source=iu&ictx=1&fir=4gr6DY8b5jJwLM%253A%252CtkqU6DYlILE1NM%252C_&usg=AI4_-kTy3pHRdVTeVHmTw-4kk5ZL7WkSAA&sa=X&ved=2ahUKEwidgYvCluvfAhUEUlAKHQW5B10Q9QEwAHoECAUQBA#imgrc=4gr6DY8b5jJwLM:)Automatic algorithm in the game:
The algorithm works according to the known algorithm Dykstra.

Dykstra resolves the problem of finding the shortest route from a point in the graph to a destination
 
The algorithm helps us choose a path from the player to the fruit in the shortest way possible.
The fruit selection will be done randomly from the fruits on the screen.

The problem that needs to be solved and the algorithm does not consider it is the BOXES.
The player can not pass through the BOXES and therefore we will create ways to bypass the BOXES.

How it was done:
We built ARRAYLIST of the end points of the boxers. With it we created ARRAYLIST of all possible lines that do not harm BOXES.

When the algorithm accepts the position of the player and the fruit, he will calculate with the help of the dextra the shortest path from the player to the fruit through the lines we created through which we can pass (because he circumvents the bokses).

The lines in the algorithm are the paths that do not pass through the BOXES and the source and the destination between them should arrive at the shortest way that the algorithm will enter and be considered.![](packman)