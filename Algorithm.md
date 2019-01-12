Algorithm:
The algorithm works like this:
First of all we would like to know if we have boxes that intersect with each other, so we will not have to beware of all their vertices. Now we build a graph from which the player starts, through the boxes where he goes to the fruit to which he arrives.
Then we get the path between the player and the fruit, using the Dijkstra algorithm.

![github-small](https://raw.githubusercontent.com/orh92/Packgame5/master/6.bmp)


 And now he calculates the shortest route through which it pays to pass on the way to the fruit.
 The algorithm gets the data of the game, goes over all the fruits and boxes, and sends them to the graph.
Then the player advances himself on the goals (redraws) while being careful not to collide with boxes.