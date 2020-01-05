This GUI class represents a display of a graph. built with Jframe class.
The window with components allows you to display, save, and run a graph and his algorithms and present the result.

our GUI built by inherits Jframe class and works like a window with components
To run the GUI you must create a new object of the Graph_GUI class, you can initialize a new object of our Gui by creating new Empty Gui or by passing an object of Graph_Algo.
Graph_GUI gui = new Graph_GUI(); Graph_GUI gui = new Graph_GUI(graph_algo);
You can see our gui Options in the img below, click on Show Graph to see the graph drawing.

The class represents a graphical interface: allows you to display, save, and run a graph
Agglomerates - and present their results. Note: If the graph changes (outside of this class) its display is updated

The class Graph_GUI draw the graph and his algorithms by stdDraw library. the stdDraw is a familiar library in java that we have edited some changes and added some function. The class receives a graph and opens a graphical window and draw inside the window the vertices and the edges in the graph. you can also test the algorithms with this graphical window נy clicking on the type of algorithm you want to execute.