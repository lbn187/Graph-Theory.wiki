Welcome to the Graph-Theory wiki!
# Basic
Graph is a binary group consists of point set V and edge set E. E is a pair(x,y) which means point from x to y. Let's define **N** as the number of vertex, and **M** as the number of edge. 
[Graph code](https://github.com/lbn187/Graph-Theory/blob/master/Graph.hpp)
[Weight Graph code](https://github.com/lbn187/Graph-Theory/blob/master/Weight_Graph.hpp)
# Minimum Spanning Tree
## Kruskal
## Prim
# Shortest Paths
## Single-source Shortest Paths
[Shortest Path code](https://github.com/lbn187/Graph-Theory/blob/master/Shortest_Path.hpp)
### Shortest Path Faster Algorithm(SPFA)
SPFA is an improvement of the Bellman–Ford algorithm which computes single-source shortest paths in a weighted directed graph. It has an efficient queue optimization and work well on random graphs and is particularly suitable for graphs that contain negative-weight edges. However, the worst-case complexity of SPFA is **O(NM)**. What's more, SPFA could judge whether the graph has negative ring.
> How to hack SPFA to O(NM)? If the start vertex is 1, we add edge (i,i+1) with a small random weight, and then randomly add kn other heavy edges. In this case, SPFA algorithm will be very slow.
### Dijkstra Algorithm
Dijkstra Algorithm is another algorithm to solve the shortest path problem. If we use normal Dijkstra Algorithm, whose time complexity is **O(N^2)**, however, we can't solve some big-data problems. We can use priority queue optimization to let the time complexity down to **O((N+M)logM)**, I think it's a combine of coding time and time complexity. If we use Fibonacci heap to optimize, the time complexity could down to **O(M+NlogN)**. It's worth noting that Dijkstra Algorithm could't be used in graph which has negative weight edge.
## Negative Ring Judgement
If we use SPFA algorithm, the time complexity is O(NM), however, is not very well. We can use DFS to find the negative ring and let the time complexity down to **O(M)**.
## Floyd-Warshall Algorithm
An easy algorithm which could solve the shortest path problem from any vertex to another in **O(N^3)**.
## The Kth Shortest Path Problem
We can build the Shortest Path Tree and use Persistent Leftist Tree to solve the Kth Shortest Path Problem in O((M+K)logM).
## Shortest Paths Problem Modals
### Layered Graph
### Reduction
### System Of Difference Constraints
### Build The Shortest Paths Tree Or Topology
### Use Data Structure To Optimize Construction
# Bipartite Graph
[Bipartite Graph code](https://github.com/lbn187/Graph-Theory/blob/master/Bipartite_Graph.hpp)
[Weight Bipartite Graph code](https://github.com/lbn187/Graph-Theory/blob/master/Weight_Bipartite_Graph.hpp)
## Hungary Algorithm
We start from each left part vertex, and try to find the augmenting path. If we find the augmenting path, we reverse the matched edge and unmatched edge. In the worst case, the complexity is **O(NM)**. 
## Hopcroft-Karp Algorithm
We start from each left part vertex which is not in matching now. We use **BFS** first, and try to find the shortest augmenting paths. Then we use **DFS** to find every shortest augmenting paths and change the matching. On this way, we can add more than one matched edges at the same time. It can be proved that the time complexity is **O(MN^(0.5))**.
## KM Algorithm
KM Algorithm could solve the maximum value complete match problem. It is worth noting that the maximum value complete match is not always equal to the maximum value match.
For every vertex i in the left part, we define it's top mark as lx[i]. And for every vertex j in the right part, we define it's top mark as ly[j]. For every edge <i,j>, **lx[i]+ly[j]>=w[i][j]** is always true. 
At first, for every vertex i in the left part, let lx[i] be the maximum value edge of the connection vertex i. And for every vertex j in the left part, let ly[i] be 0. Every time we use Hungary algorithm to find the maximum match on the edges which lx[i]+ly[j]=w[i][j] until the maximum match is a complete match. If not, we change the value of top mark, and use relaxation optimization. The time complexity is **O(N^3)**.
## Bipartite Graph Problem Modals
### Minimum Vertex Coverage
We start from every vertex in the left part who is not matched, and then find a augment path which never been visited, the vertex not visited in the left part and the vertex visited in the right part make up the Minimum Vertex Coverage.
### Maximum Independent Set
Maximum Independent Set is all the point minus Minimum Vertex Coverage.
### Maximum Clique
Maximum Clique equal to the Maximum Independent Set it the anti graph.
### Get Key Vertexs
I haven't finish it. It's an easy problem and I'll finish it soon.
### Hall Theorem
It's an easy theory which could be used to solve some problems.
# Flow Network
## Maximum Flow
### Dinic