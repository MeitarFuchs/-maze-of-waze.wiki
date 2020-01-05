Welcome to the -maze-of-waze wiki!

Welcome to the OOP_Ex2 wiki! This project is about direct graph it contains a few classes.  the project contains the DGraph class, NodeData class (who represent the vertex), EdgeData class (who represent the edge of the graph ), graph_algo class (alogoritms for the graph) and the GUI_JRAME (to draw the graph).
NodeData: This class represent the vertex of the graph . he contains a few contractor (to build the vertex) , getters and setters. 
EdgeData: This class represent the edge of the graph . He contains a few contractor (to build the edge) , getters and setters. 
DGraph: This class represent the data structures of the graph. He use the NodeData and EdgeData class ( to represent the vertex and the edge of the graph).  He also have the following functions:
1.getNode(int key):This method return the node_data by the node id she get and if the node id she get doesn't exist she return null.
2.  getEdge(int src, int dest): This method get a node id of  a source and destination and  return the data of the edge between this source and destination. She return null if the is no edge.
3.addNode(node_data n): this method add the node_data she get in the graph.
4.connect(int src , int dest , double w): connect an edge with the weight she get between the source and destination she get. If the source and destination is the same the method doesn't do anything and if one of them don't exists she create it and after that creating the edge.   
5.getV(): creating a collection of all the vertex of the graph and return that collection.
6.getE(int node_id): creating a collection of all the edge who's to the node id she get is his source and return the collection.
7.removeNode(int key): get a node id and check if it exists. If so she remove it from the graph and also remove all the edge which starts or ends at this node.
8. removeEdge(int src , int dest): check if the source and the destination she get exsists. If they exsists she remove the edge between them (and if not she print a message that the edge doesn't exsists).
9. nodeSize():  return the number of the vertex in the graph.
10.edgeSize():  return the number of the edge in the graph.
11.getMC(): return how many changes was done in the graph.
Graph_algo: This class has few algorithms for the graph.
1.init(graph g):This method builds the graph of the class with the graph she get. 
2.init(String file-name):  This method get a string with a  name of the file she need to load and load that file ,we used try and catch in case he doesn't succeed to read it. 
3.save(String file-name): This method get a string with a    name of the file she need to save and save that file, we used try and catch in case he doesn't succeed to save it.
4.isConnected(): Check iff there is a valid path from every node to each other node . we start with a random vertex and go to the their neighbors and update their tag to 1 and they go to them neighbors etc. If at the end all the tags is 1 the graph is connected and the method return true else she return false. 
5. checkAllTag1(): this method help the isConnected() method to check if all the tag of all the vertex is 1. If so the method return true else she return false.    
6.initColor(int i): the method put in all the tag of all the node the number she get.
7.infinityNodeW():the method put in all the weight of all the node infinity.

8.shortestPath(int src , int dest): We verify what is the shortest path from the source to the destination and update that in the info of the vertex, in the weight of the vertex we update the minimum weight to go their. . The method return the info of the destination as a list.
9.shortestPathDist(int src , int dest): the method return the distance of the  shortest path between the source and the destination she get. She used .shortestPath function and return the weight who's in the destination.
10.TSP(List<Integer> targets):  computes a relatively short path which pass each vertex in the targets list she get. We send 2 vertex to shortestPath and put it in a new list we advanced in the target list and send the 2 next vertex to shortestPath until we finish the target . At the end in the new list we get a path who's passed in all the vertex we get in the target and return that new list.
11 .copy(): create a new graph and compute a deep copy to the new graph and return it.
GUI_JRAME: This class draw the graph and have some functions.
1. paint(Garphics g): This method pass on all the vertex and edge of the graph  with a iterator and draw it with JFrame.
2.actionPerformed(ActionEvent e): This method update that the functions can be activate by the menu bar in the drawing in JFrame.

