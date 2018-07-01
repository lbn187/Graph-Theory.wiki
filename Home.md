Welcome to the Graph-Theory wiki!
# Basic
Graph is a binary group consists of point set V and edge set E. E is a pair(x,y) which means point from x to y.
[Graph code](https://github.com/lbn187/Graph-Theory/blob/master/Graph.hpp)
[Weight_Graph code](https://github.com/lbn187/Graph-Theory/blob/master/Weight_Graph.hpp)
# Shortest Path Problem
## Single Source Shortest Path Problem
[code](https://github.com/lbn187/Graph-Theory/blob/master/Shortest_Path.hpp)
### Shortest Path Faster Algorithm(SPFA)
SPFA Algorithm is an efficient algorithm to solve the shortest path problem. It bases on Bellman-ford algorithm, however, has an efficient queue optimization. On this way, most of the graphs could get the solution very fast so as to achieve a time complexity of O(m). However, we can construct some subtle data to let the time complexity reach O(nm) in the worst case. What's more, SPFA could judge whether the graph has negative ring.
### Dijkstra Algorithm
Dijkstra Algorithm is another algorithm to solve the shortest path problem. If we use normal Dijkstra Algorithm, whose time complexity is O(n^2), however, we can't solve some big-data problems. We can use heap optimization to let the time complexity down to O(mlogm). It's worth noting that Dijkstra Algorithm could't be used in graph which has negative weight edge.
## Negative Ring Judgement
If we use SPFA algorithm, the time complexity is O(nm), however, is not very well. We can use DFS to find the negative ring and let the time complexity down to O(m).
## The Kth Shortest Path Problem
We can build the Shortest Path Tree and use Persistent Leftist Tree to solve the Kth Shortest Path Problem in O((m+k)logm).
# Bipartite Graph
[code](https://github.com/lbn187/Graph-Theory/blob/master/Bipartite_Graph.hpp)