the Diakstra method receives a node and maps out all other nodes in the graph and assigns the nods weight value as the distance from the received node.
the way it works is it first assigns all nodes weights to infinity.
then it builds a priority queue and starts going over the nodes and entering all nodes `that were not visited yet. every time it gets to a unvisited node it checks if the distance to the this node is smaller then what is currently stored as its weight. if so it update it.
at the end of the algorithm all nodes will have their weight value corresponding with the shortest distance from the origin to that node.
   