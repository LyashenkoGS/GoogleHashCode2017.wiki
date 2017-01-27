## DFS algorithm adaptation
According to the last one discussion, the most efficient algorithm for the pizza task is the [Deep first search](https://en.wikipedia.org/wiki/Depth-first_search) with some customizations. Instead of a graph, we have a 2D array. Instead of nodes - "steps". See also [traversing graphs visualization](https://visualgo.net/dfsbfs)
Step as an entity is an amount of a pizza cells, that can be added to a slice of a pizza or a pizza cell.
Step as an action is a process of 

* adding cells to a start cell or a start slice
* validate generated slice according to the pizza slicing instructions
* if validation passed -> cutting the start cell with added cells from the pizza

[Diagrams on the draw.io](https://drive.google.com/file/d/0Bx7QUcP3ps_TcDg3eUxHajlvTWs/view?usp=sharing)