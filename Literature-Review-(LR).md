# Route Finder Literature Review

```
İrfan Doğan BACAKSIZ, Ebru GÜNDÜZ, Ali Cem KOÇ, Nilay Gizem TEZER
Department of Computer Engineering, Cankaya University
Nov 7, 2018
```
# Table of contents
* I. [Abstract](#Abstract)
* II. [Introduction](#Introduction)
* III. [What is Public Transportation?](#WhatisPublicTransportation)
* IV. [Why Should We Use a Public Transportation?](#WhyShouldWeUseaPublicTransportation)
* V. [Mobility As A Service (MaaS)](#MobilityAsAService(MaaS))
    * V.I. [Examples of Mobility As A Service](#ExamplesofMobilityAsAService)
* VI. [Finding Best Path](#FindingBestPath)
    * VI.I. [Bellman-Ford Algorithm](#Bellman-FordAlgorithm)
    * VI.II. [Dijkstra's Algorithm](#Dijkstra'sAlgorithm)
    * VI.III. [Floyd-Warshall Algorithm](#Floyd-WarshallAlgorithm)
    * VI.IV. [Johnson's Algorithm](#Johnson'sAlgorithm)
    * VI.IV. [Topological Sort](#TopologicalSort)
    * VI.IV. [Breadth-First Search Algorithm](#Breadth-FirstSearch)
    * VI.IV. [A* Algorithm](#A*Algorithm)
* VII. [Conclusion](#Conclusion)
* VIII. [References](#References)
## Abstract

In recent years, with the development of smartphones, various applications have been developed
and continued to be developed to help passengers plan and complete their journeys. Many of
these applications are designed for trips with personal vehicles. However, people's tendencies
towards public transportation have increased due to both economic reasons and ease of use. In
this study, we aimed to develop a mobile trip planner for people using public transport. The main
objective of this application is to serve the users in the most efficient way by making distance
and time optimization, taking real-time GPS location and destination preference from the
user. The applications also use road conditions, road traffic, speed limits and environmental
factors to calculate this optimization.

Keywords: Smart Navigation, Artificial Intelligence, Mobile Application, Machine Learning,
Travel Planning, Public Transportation, Cost, Time Schedule, Travel Time, Travel Distance,
Public Road Network, Localization, Services Recommendation, Mobility As A Service(MAAS).

## Introduction

This section is to introduce the main subject of the article. Firstly, details about the application to
be developed are given. Then, the definitions of the algorithms used in similar studies and the
differences between the algorithms are explained. Finally, information was given about the
content of similar applications and is made comparison of other applications with our own
application.

Today, traffic jam is increasing directly proportional with population growth. This increase in
traffic density adversely affects human life, especially in terms of economics and causes time
loss. These negative effects caused people's orientation towards public transportation to increase.
As a result of, increasing interest in public transportation, end-user-oriented route planning
applications aiming to find the most suitable route based on location have started to become
widespread.

This study aims to present the details of the Route Finder v1.0 Application, which aims to make
the use of public transport more conscious and more effective. The Route Finder v1.0 app helps
users travel through public transport. This will enable to users of the application to display
instant location information, voyage information, route information, the most popular places on
their route, and average fare information.
<a name="WhatisPublicTransportation"></a>
## What is Public Transportation?

Leading agencies and experts in the field define public transportation systems today by their
basic forms, operation, and design [96]. However, some of these definitions hint at how we
should think of public transport. The American Public Transportation Association (APTA)
defines public transportation as “transportation by a conveyance that provides regular and
continuing general or special transportation to the public” [97]. Vukan Vuchic defines urban
public transportation as “Transport system(s) for intraurban or intraregional travel available for
use by any person who pays the established fare” [98]. He categorizes public transportation as
consisting of both transit and paratransit. While transit is noted as having “fixed routes and
schedules, such as bus, trolleybus, and rail services,” paratransit includes “modes of passenger
transportation consisting of small or medium capacity highway vehicles offering service
adjustable in various degrees to individual users’ desires. [96] ”Wikibooks’ Fundamentals of
Transportation/Transit defines public transit as “a mode of transportation that involves moving
persons from one place to another using a common form of conveyance, allowing multiple
persons to share a common vehicle while traveling” [99].

If we to summarize public transport in line with these definitions; public transport is a form of
transportation shared by multiple users.

<a name="WhyShouldWeUseaPublicTransportation"></a>
## Why Should We Use a Public Transportation?

It is possible to show the answer of this title with a single image. A figure 1 that has circulated
for years that originated with the City of Muenster in Germany shows space requirements for
travel by car, bus, or bicycle. As seen in the first picture, if people try to travel with their
personal vehicles, they will face various problems such as traffic, parking problem and time.
When we look at the third picture, although traveling by bike may seem a bit more advantageous
than traveling by car, it has its disadvantages. For example, it is very difficult to travel by bicycle
in difficult weather conditions (etc. snow or rain). When we compare bus and other 2
transportation types (bike and car), we can see that all kinds of buses are advantageous.

![1xMJn.jpg](https://i.imgyukle.com/2019/01/05/1xMJn.jpg)
<a name="MobilityAsAService(MaaS)"></a>
## Mobility As A Service (MaaS)


Mobility as a Service (MaaS) is a new transportation solution as a mobility concept. In other
words, it is the services offered to go from one place to another. The definition of MaaS was
made by Hietanen in 2004:

In recent years, the increasing number of transport services offered in cities and the
advancements in technology and ICT have introduced an innovative Mobility as a Service
(MaaS) concept. It combines different transport modes to offer a tailored mobility package,
similar to a monthly mobile phone contract and includes other complementary services, such as
trip planning, reservation, and payments, through a single interface (Hietanen, 2014) [101].

Mobility as a Service (MaaS) is a new concept that is expected to create significant changes in
transport applications.

This conceptual model consists of two components: customer (user) and Mobility as a Service.

![1xlBM.jpg](https://i.imgyukle.com/2019/01/05/1xlBM.jpg)

The MaaS system offers alternatives to meet different demands for transportation:


- Owned vehicles: The system will integrate all available vehicles (the models and limitations
of current ride sharing platform can be seen as a first step implementing this);
- Public transport: This is the main component of the transport system which will provide
transport and mobility services in the MaaS system. The role of public transport will be increased
and the priority in traffic as well as in investment will be main aspects in planning new systems.
- Taxi, Car sharing: The main characteristics of the user’s profile as well as the availability of
vehicles will include taxi system in MaaS system as provider of specific transport services (and
other similar systems).
- Bikes: This component includes parking areas for bikes and rent-a-bike systems for both,
private and public bikes.
- Ped. Ways: Another direction is to include walking as an important mode for a multimodal
transport system support for MaaS.
- Shops: The role of shops is, on the one hand, as destinations for urban trips (transport of
people) and, on the other hand, as provider of goods (transport of goods).
- Other services: Any other services could be integrated in MaaS to increase the value of the
service (for instance, fast food service integration – drive in service as part of the mobility as a
service) [102].

The main components of MaaS:

- Registration
- Travel planning
- Reservation
- Ticket system
- Payment

The system recommends the optimum travel plan according to the preferences chosen while
planning the trip. The system is also integrated with service providers. The generated travel plan
includes information about the vehicle to be used, average cost, and estimated travel time.

<a name="ExamplesofMobilityAsAService"></a>
### Examples of Mobility As A Service

In this section, we will describe similar applications to the application we will develop.

### 1) Google Maps: 
Google Maps application offers users the public transportation, walking
route, vehicle route and instant traffic information livingly. After receiving the user's
location automatically, the searched place, together with the current traffic information,
provides the routes to be used to reach the destination to user. When the Google Maps
application offers these routes to the user, offers the possibility to choose different
transportation methods such as walking, personal vehicle, public transport, bicycle and
airplane.

There are also some disadvantages, as there are many advantages of this application. If
we are going to use public transport to reach the target, this application may not always
give the right results. The arrival time is not correct. It doesn't mention the amount of
money that can be spent on average. You cannot use the application in real time
according to the public transport mode. As a difference of our application from Google
Maps application, we aim to correct these disadvantages this application.

### 2) Moovit: 
The Moovit app delivers its users to the destination through only public
transport. Compared to Google Maps, the time spent on reaching the goal is more
accurately calculated. Moovit is developing its database through volunteer users, not by
its own means. This makes the Google Maps application more comprehensive and more
reliable than Moovit. OpenStreetMap provides the infrastructure of the map to its users.
This application is similar to the application we will develop. However, in addition to this
application, we will make recommendations to popular places near targeted route.

### 3) İBB Yol Gösteren: 
İBB Yol Gösteren is an application developed for İstanbul only. The
application provides users with access to mobese cameras and time of travel of public
transport, routes and location of its and location of stations in the city. The biggest
disadvantage of İBB Yol Gösteren is that it does not work when the user cannot
determine user’s position.

### 4) Yandex Navi: 
The Yandex Navi app allows users to reach their goals only when using
their personal tools. In addition to using up-to-date traffic information such as Google
Maps; It provides vital information for drivers, such as road works, road accidents, speed
limits, the user's instantaneous speed. This information is obtained adding by users to the
map. Yandex Navi also shows the empty parking spaces in your area with the latest
update. However, this feature is still in the beta version does not work exactly right.

### 5) Ego Cepte: 
Ego Cepte app is an application developed only for Ankara. It offers its users
the facilities such as the time of public transport, the routes of public transport, the instant
location of public transport, and the location of public transport in the city. However, we
can use this application to load money to our Ankara Card.

### 6) 9292.nl: 
9292.nl has provided travel information about public transport in the
Netherlands for more than 20 years. The main goal of 9292.nl is to make life easier for all
people involved in public transport. Only for the Netherlands, this application allows you
to create a travel route using public transport options such as buses, trains, ferries, trams
and subways. Also in this application disabled users are not forgotten. There is a different
category for disabled users. The use of public transport for animals is also not forgotten.
In addition, the application creates a route plan for the user by obtaining the information
on which time and date you will use. It shows the user the average fare to be spent on the
journey and the details of how much he would pay to the public transport vehicle. The
application we will sample ourselves while developing our application is 9292.nl.
<a name="FindingBestPath"></a>
## Finding Best Path

In this section we mention about algorithms commonly used in similar jobs.
The shortest path problem was first discussed in 1958 with the Bellman algorithm [81]. Then
in 1959 the Dijkstra algorithm and in 2013 Bousquet, Constans and El Faouzi (2009) [82]
presented a dynamic labeling algorithm to calculate the shortest path in a one-way and
multimode and proposed a strategy to solve the two-way problem [3]. Khani (2012) and others
[91][94] propose a simple but effective algorithm to find the most appropriate way in the
intermodal urban transport network. As part of this algorithm, they use the Trip-Based Transit
Shortest Path algorithm [3], which takes advantage of the hierarchical features of transfer
stations and transfer stations to find the shortest path from common tagging algorithms. Nassir
(2012) and others [91][94] offers an effective Repeater Tagging algorithm for finding an
intermodal optimal tour (from origin to origin) in a time-dependent transport network for a
traveler with a number of targets to visit [3].

![1x8uy.jpg](https://i.imgyukle.com/2019/01/05/1x8uy.jpg)
<a name="Bellman-FordAlgorithm"></a>
### 1) Bellman-Ford Algorithm:
 
Bellman-Ford Algorithm stands out for its simplicity and
comprehensiveness. The Bellman-Ford algorithm solves the single-source problem in the general
case, where edges can have negative weights and the graph is directed. If the graph is undirected,

it will have to modified by including two edges in each direction to make it directed [29].
Bellman-Ford has the property that it can detect negative weight cycles reachable from the
source, which would mean that no shortest path exists. If a negative weight cycle existed, a path
could run infinitely on that cycle, decreasing the path cost to. If there is no negative weight cycle,
then Bellman-Ford returns the weight of the shortest path along with the path itself.

Pseudocode [5]:
```
function bellmanFord(G, S)
for each vertex V in G
distance[V] <- infinite
previous[V] <- NULL
distance[S] <- 0
for each vertex V in G
for each edge (U,V) in G
tempDistance <- distance[U] + edge_weight(U, V)
if tempDistance < distance[V]
distance[V] <- tempDistance
previous[V] <- U
for each edge (U,V) in G
If distance[U] + edge_weight(U, V) < distance[V}
Error: Negative Cycle Exists
return distance[], previous[]
```
<a name="Dijkstra'sAlgorithm"></a>
### 2) Dijkstra's Algorithm: 
This algorithm delivers the shortest path from a given node i to a single
destination node or all other nodes within a graph with nonnegative edge path costs [21].

In this algorithm, we first determine a node. Then algorithm works on this node. The algorithm
initially assigns endless (∞) value to all nodes, assuming that there is no access yet. So, in the
initial state yet we cannot go to any node. It then navigates all nodes that are adjacent to the start
node and updates the reach to these nodes. After this update, the updated nodes update their
neighbors and continue until all nodes are updated and there is no new update on the shape.
The weakness of the Dijkstra algorithm: The algorithm does not work successfully if there is an
edge minus (-). This is because the edge minus (-) produces a better result than the current state
and the algorithm can never stabilize.

Dijkstra Algorithm gives more accurate results than Bellman-Ford. The values found are precise
and unchanging. According to the researches [1], the Dijkstra algorithm is better than Bellman-
Ford Algorithm when performing the shortest path calculations.

Pseudocode [28]:
```
function dikstra(G, S)


for each vertex V in G
distance[V] <- infinite
previous[V] <- NULL
If V! = S, add V to Priority Queue Q
distance[S] <- 0
while Q IS NOT EMPTY
U <- Extracr MIN from Q
for each unvisited neighbour V of U
tempDistance <- distance[U] + edge_weight(U, V)
if tempDistance < distance[V]
distance[V] <- tempDistance
previous[V] <- U
return distance[], previous[]
```
<a name="Floyd-WarshallAlgorithm"></a>
### 3) Floyd-Warshall Algorithm: 

The Floyd-Warshall algorithm solves the all-pairs shortest path
problem. It uses a dynamic programming approach to do so. Negative edge weight may be
present for Floyd-Warshall. Floyd-Warshall takes advantage of the following observation: the
shortest path from A to C is either the shortest path from A to B plus the shortest path from B to
C or it's the shortest path from A to C that's already been found. This may seem trivial, but it's
what allows Floyd-Warshall to build shortest paths from smaller shortest paths, in the classic
dynamic programming way. [29]

Pseudocode [21]:

![1xWz6.jpg](https://i.imgyukle.com/2019/01/05/1xWz6.jpg)

If we compare Floyd-Warshall and Dijkstra algorithms time complexity, Floyd-Warshall
algorithm has a time complexity that can perform the Dijkstra algorithm n times. However,
Floyd is usually faster than executing Dijkstra’s algorithm for each node [21].
<a name="Johnson'sAlgorithm"></a>
### 4) Johnson's Algorithm: 

While Floyd-Warshall works well for dense graphs (meaning many
edges), Johnson's algorithm works best for sparse graphs (meaning few edges) [29]. If we
compare Johnson's and Floyd-Warshall algorithms in sparse graphs, Johnson’s algorithm has a
lower running time.

Johnson's algorithm takes advantage of the concept of reweighting, and it uses Dijkstra's
algorithm on many vertices to find the shortest path once it has finished reweighting the edges
[29]. It works by using the Bellmann-Ford algorithm to compute a transformation of the input
graph that removes all negative weights [21].

Pseudocode [12]:
```
Johnson(G)

create G` where G`.V = G.V + {s},
G`.E = G.E + ((s, u) for u in G.V), and
weight(s, u) = 0 for u in G.V
if Bellman-Ford(s) == False
return "The input graph has a negative weight cycle"

else:
for vertex v in G`.V:
h(v) = distance(s, v) computed by Bellman-Ford
for edge (u, v) in G`.E:
weight`(u, v) = weight(u, v) + h(u) - h(v)
D = new matrix of distances initialized to infinity
for vertex u in G.V:
run Dijkstra(G, weight`, u) to compute distance`(u, v) for all v in G.V
for each vertex v in G.V:
D_(u, v) = distance`(u, v) + h(v) - h(u)
return D
```
<a name="TopologicalSort"></a>
### 5) Topological Sort [29]: 
For graphs that are directed acyclic graphs (DAGs), a very useful tool
emerges for finding shortest paths. By performing a topological sort on the vertices in the graph,
the shortest path problem becomes solvable in linear time.

A topological sort is an ordering all of the vertices such that for each edge (u,v) in E ,u comes
before v in the ordering. In a DAG, shortest paths are always well defined because even if there
are negative weight edges, there can be no negative weight cycles.

Pseudocode [13]:
```
for i from 1 to N
select some vertex v with indegree(v) equal to 0


add v to our topological sort
remove v and all edges leading from it
```
<a name="Breadth-FirstSearch"></a>
### 6) Breadth-First Search Algorithm (BFS) [30]: 
Breadth-First Traversal (or Search) for a graphis a similar to Breadth First Algorithm of a tree. The only catch here is, unlike trees, graphs maycontain cycles, so we may come to the same node again. To avoid processing a node more thanonce, we use a Boolean visited array. For simplicity, it is assumed that all vertices are reachable
from the starting vertex.

For example, in the following graph, we start traversal from vertex 2. When we come to vertex 0,
we look for all adjacent vertices of it. 2 is also an adjacent vertex of 0. If we don’t mark visited
vertices, then 2 will be processed again and it will become a non-terminating process. A Breadth
First Traversal of the following graph is 2, 0, 3, 1. (Figure 5)

![1xUax.jpg](https://i.imgyukle.com/2019/01/05/1xUax.jpg)

Pseudocode [14]:
```
Starting from vertex v:
create a queue Q
mark v as visited and put v into Q
while Q is non-empty
remove the head u of Q
mark and enqueue all (unvisited)
neighbours of u
```
<a name="A*Algorithm"></a>
### 7) A* Algorithm:

A* algorithm is developed by Hart, Nilsson and Raphael in 1968 [18].
The A* algorithm is a more general approach than Dijkstra’s algorithm for finding the shortest
path between two nodes in a graph [22][23]. It guarantees to find the optimum route from start
point to end point if there is route. It is usually used for network routing, finding shortest path for
games etc. [19][20]. It chooses the next point by current cost from starting point and heuristic
distance to ending point
```
f (n) = g (n) + h (n) (1)
```
Basically, it calculates the heuristic function f (n) for each point. In this formula (1), g(n)
represents the cost from starting point to point n and h (n) represents the heuristic distance from
point n to end point. According to calculated f(n) values, points are stored in an ordered stack.
The algorithm calculates the route by selecting points from stack by order and checks the route is
it is optimum. It stops when the next point in the stack is end point. [18]

Pseudocode [4]:
```
1. Initialize the open list
2. Initialize the closed list
put the starting node on the open
list (you can leave its f at zero)
3. while the open list is not empty
a) find the node with the least f on
the open list, call it "q"
b) pop q off the open list
c) generate q's 8 successors and set their
parents to q
d) for each successor
i) if successor is the goal, stop search
successor.g = q.g + distance between
successor and q
successor.h = distance from goal to
successor (This can be done using many
ways, we will discuss three heuristics-
Manhattan, Diagonal and Euclidean
Heuristics)
successor.f = successor.g + successor.
ii) if a node with the same position as
successor is in the OPEN list which has a
lower f than successor, skip this successor
iii) if a node with the same position as
successor is in the CLOSED list which has
a lower f than successor, skip this successor
otherwise, add the node to the open list
end (for loop)
e) push q on the closed list
end (while loop)
```
![1xtMh.jpg](https://i.imgyukle.com/2019/01/05/1xtMh.jpg)

If we sort the algorithms by time complexity in figure 4, A* algorithm has the highest
performance in the shortest path finding algorithms. Topological Sort, Bellman and BFS
algorithms follow these algorithms. Dijkstra algorithm is slower than these algorithms, but it is
faster than Johnson algorithm. The algorithm with the greatest time complexity is the Floyd
algorithm and hence this is the slowest algorithm.
<a name="Conclusion"></a>
## Conclusion

In this CENG407 project, we talked about the mobile excursion utility that aims to find the best
and shortest route according to the personal preferences of people using public transport. This is
aimed at making the use of public transport more conscious and effective for the best user
experience; Using the easy-to-use Google Maps interface and SDK, it allows mobile app users to
easily search for their destination. As a result of this search, the application will inform the user
of the minimum, maximum and average cost that can be given along the route by selecting the
best route both time and way. Although many algorithms are used in the calculation of the route,
we decided to use the A* algorithm which is the most current and most effective among these
algorithms. In addition, our artificial intelligence-assisted application aims to improve the user's
travel experience by showing the user the important places to travel around while traveling,
which helps the user not to miss out on attractions such as parks, museums, banks or historic
sites. In general, the mobile trip planner can help travelers to design their travel routes in the best
way before the trip begins.
<a name="References"></a>
## References
```
[1] Demirkol, Ö. E., & DEMİRKOL, A. (2003). DIJKSTRA VE BELLMAN-FORD EN KISA YOL
ALGORİTMALARININ KARŞILAŞTIRILMASI. Sakarya Üniversitesi Fen Bilimleri Enstitüsü Dergisi, 7(3), 55-
62.
[2] Flushing, E. F., Kudelski, M., Gambardella, L. M., & Di Caro, G. A. (2014, June). Spatial prediction of wireless
links and its application to the path control of mobile robots. In Industrial Embedded Systems (SIES), 2014 9th IEEE
International Symposium on (pp. 218-227). IEEE.
[3] Casey, B., Bhaskar, A., Guo, H., & Chung, E. (2015). Design and implementation of an intermodal trip planner.
Road & Transport Research: A Journal of Australian and New Zealand Research and Practice, 24 (4), 45.
[4] VibhakarMohta. A Search Algorithm. GeeksforGeeks. Retrieved from https://www.geeksforgeeks.org
[5] Anonymous. Bellman Ford Algorithm. Programiz. Retrieved from https://www.programiz.com/dsa/
[6] Chumbley A., Moore K., Yang J. Floyd-Warshall Algorithm. Brilliant. Retrieved from https://brilliant.org/wiki/
[7] Crainic, T. G., Ricciardi, N., & Storchi, G., “Advanced freight transportation systems for congested urban areas”,
Transportation Research, Part C: Emerging Technologies, 12(2), 119-137, 2004.
[8] Taniguchi, E., Thompson, R. G., Yamada, T., & Van Duin, R., “City Logistics. Network modelling and
intelligent transport systems”, Amsterdam : Pergamon, 2001.
[9] Crainic, T. G., Gendreau, M., & Potvin, J. Y., “Intelligent freight- transportation systems: Assessment and the
contribution of operations research”, Transportation Research Part C: Emerging Technologies,
17(6), 541-557, 2009.
[10] Azevedo, J.A., & Martins, E.Q.V., “An algorithm for the multiobjective shortest path problem on acyclic
networks”, Investigação Operacional, 11 (1), 52–69, 1991.
[11] Clímaco, J.C.N., & Martins, E.Q.V., “On the determination of the nondominated paths in a multiobjective
network problem”, Methods in Operations Research 40, 255–258, 1981.
[12] Chumbley A., Moore K., Khim J. Johnson's Algorithm. Brilliant. Retrieved from https://brilliant.org/wiki/
[13] Anonymous (2015). Topological Sort. Algorithmist. Retrieved from [http://www.algorithmist.com/index.php/](http://www.algorithmist.com/index.php/)
[14] Anonymous. University of Nottingham. Retrieved from
[http://www.cs.nott.ac.uk/~psznza/G5BADS04/graphs2.pdf](http://www.cs.nott.ac.uk/~psznza/G5BADS04/graphs2.pdf)
[15] Corley, H.W., & Moon, I.D., “Shortest paths in networks with vector weights”, Journal of Optimization Theory
and Applications 46, 79–86, 1985.
[16] Tung, C.T., Chew, K.L., “A multicriteria Pareto-optimal path algorithm”, European Journal of Operational
Research 62, 203–209, 1992.
[17] Luè, A., Ciccarelli, D., Colorni, A., “A GIS-Based Multi-Objective Travel Planner for Hazardous Material
Transport in the Urban Area of Milan.. In: Bersani, C., Boulmakoul, A., Garbolino, E., & Sacile, R. (Eds)”,
Advanced Technologies and Methodologies for Risk Management in the Global Transport of Dangerous Goods, 45,
IOS Press, 2008.
[18] Hart, P. E., Nilsson, N. J., Raphael B., "A formal basis for the heuristic determination of minimum cost paths",
Systems Science and Cybernetics, IEEE Transactions on 4.2, pp. 100-107, 1968.
[19] Cui, X., & Shi, H., “A*-based pathfinding in modern computer games”.International Journal of Computer
Science and Network Security, 11(1), 125-130,2011.
[20] Wang, J. Y., Lin, Y. B., “Game AI: Simulating Car Racing Game by Applying Pathfinding Algorithms.
International Journal of Machine Learning and Computing”, 2(1).
[21] K. Gutenschwager, S. Völker, A. Radtke and G. Zeller, "The shortest path: Comparison of different approaches
and implementations for the automatic routing of vehicles," Proceedings of the 2012 Winter Simulation Conference
(WSC), Berlin, 2012, pp. 1-12.
[22] Hart, P. E., N. J. Nilsson, and B. Raphael. 1968. “A Formal Basis for the Heuristic Determination of Minimum
Cost Paths”. IEEE Transactions on Systems Science and Cybernetics 4:100–107.
[23] Hart, P. E., N. J. Nilsson, and B. Raphael. 1972. “Correction to ’A Formal Basis for the Heuristic
Determination of Minimum Cost Paths”’. SIGART Newsletter 37:28–29.
[24] Luè, A., Colorni, A., “A multicriteria spatial decision support system for hazardous material transport In: R.
Bisdorff, R, Dias, L., Meyer, P., Mousseau, V., & Pirlot, M. (Eds)”, Evaluation and Decision Models with Multiple
Criteria: Case studies, Springer-Verlag, Berlin, 2015.
[25] Sastry, V.N., Janakiraman, T.N., Mohideen, S.I., “New algorithms for, multi objective shortest path problem”,
Opsearch 40, 278–298, 2003.
[26] Sastry, V.N., Janakiraman, T.N., Mohideen, S.I., “New polynomial time algorithms to compute a set of Pareto
optimal paths for multiobjective shortest path problems”, International Journal of Computer Mathematics 82, 289–
300, 2005.
[27] Russell, S., Norvig, P., “A modern approach. Artificial Intelligence”, Prentice-Hall, pp. 69, 1995.
[28] Anonymous. Dijkstra's Algorithm. Programiz. Retrieved from https://www.programiz.com/dsa/
[29] Chumbley A. Shortest Path Algorithms. Brilliant. Retrieved from https://brilliant.org/wiki/
[30] Anonymous. Breadth First Search or BFS for a Graph. GeeksforGeeks. Retrieved from
https://www.geeksforgeeks.org
[31] Karp, R. M., “Reducibility Among Combinatorial Problems”, Complexity of Computer Computations, New
York, Plenum, pp. 85-103.
[32] Hart, P. E., Nilsson, N. J., Raphael B., "A formal basis for the heuristic determination of minimum cost paths",
Systems Science and Cybernetics, IEEE Transactions on 4.2, pp. 100-107, 1968.
[33] Cui, X., & Shi, H., “A*-based pathfinding in modern computer games”.International Journal of Computer
Science and Network Security, 11(1), 125-130,2011.
[34] Wang, J. Y., Lin, Y. B., “Game AI: Simulating Car Racing Game by Applying Pathfinding Algorithms.
International Journal of Machine Learning and Computing”, 2(1).
[35] Dorigo M., “Optimization, Learning and Natural Algorithms”, PhD thesis, Politecnico di Milano, Italy, 1992.
[36] Gambardella, L. M., Taillard, É., Agazzi, G., “Macs-vrptw: A multiple colony system for vehicle routing
problems with time windows. In New ideas in optimization”,1999.
[37] Parpinelli, R. S., Lopes, H. S., Freitas, A. A. “Data mining with an ant colony optimization
algorithm”. Evolutionary Computation, IEEE Transactions on, 6(4), pp.321-332,2002.
[38] J. Pearl, Heuristics: Intelligent Search Strategies for computer Problem Solving. Addison Wesley,
Reading, Massachusetts, 1984.
[39] S. Russell and Peter Norving, Artificial Intelligence a Modern Approach. Prentice Hall, Upper Saddle River,
New Jersey, 2003.
[40] H. Halaoui, Smart Traffic Online System (STOS): Presenting Road Networks with time-Weighted Graphs".
IEEE International Conference on Information Society (i-Society 2010) London, UK. June 2010, pp. 349-356.
[41] Google Earth Blog Google Earth Data Size, Live Local, New languages coming Available:
[http://whatis.techtarget.com/definition/Google-Maps.](http://whatis.techtarget.com/definition/Google-Maps.) Retrieved: September, 2015.
[42] H. Halaoui, “Smart Traffic Systems: Dynamic A*Traffic in GIS Driving Paths Applications”. Proceeding of
IEEE CSIE09, IEEE, Los Angeles, USA. March, 2009, pp. 626-630.
[43] H. Halaoui,” Intelligent Traffic System: Road Networks with Time-Weighted Graphs”. International Journal for
Infonomics (IJI), Volume 3, Issue 4, December 2010, pp. 350-359.
[44] Google Maps. Available: https:// Maps.google.com. Retrieved: September, 2015.
[45] H. Halaoui. “Spatial and Spatio-Temporal Databases Modeling: Approaches for Modeling and Indexing Spatial
and Spatio-Temporal Databases”. VDM Verlag, 2009.
[46]Arsanjani, J. J., A. Zipf, P. Mooney, and M. Helbich, ed. 2015. OpenStreetMap in GI-
Science: Experiences, Research, and Applications. Springer International Publishing.
[47] Luxen, D., and C. Vetter. 2011. Real-time routing with OpenStreetMap data. In
Proceedings of the 19th ACM SIGSPATIAL International Conference on Advances
in Geographic Information Systems, 513–516. GIS ’11. New York, USA: ACM.
[48] Ozimek, A., and D. Miles. 2011. Stata utilities for geocoding and generating travel time
and travel distance information. Stata Journal 11(1): 106–119.
[49] Voorheis, J. 2015. mqtime: A Stata tool for calculating travel time and distance using
MapQuest web services. Stata Journal 15(3): 845–853.
[50] Huber, S., & Rust, C. (2016). Calculate travel time and distance with OpenStreetMap data using the Open
Source Routing Machine (OSRM). Stata J, 16 , 416- 42 3.
[51] Kumbhar, M., Survase, M., Mastud, P., Salunke, A., & Sirdeshpande, S. (2016). Real Time Web Based Bus
Tracking System. International Research Journal of Engineering and Technology, 3 (02), 632-635.
[52] Fan, L., & Mumford, C. L. (2010). A metaheuristic approach to the urban transit routing problem. Journal of
Heuristics, 16 (3), 353-372.
[53] Dr. Saylee Gharge, Manal Chhaya, Gaurav Chheda, Jitesh Deshpande, “Real time bus monitoring system using
GPS,” An International Journal of Engineering Science and Technology, Vol. 2, Issue 3, June 2012.
[54] Abid Khan, Ravi Mishra, “GPS-GSM based tracking system,” International Journal of Engineering Trends and
Technology, Vol. 3, Issue 2, pp: 161-164, 2012.
[55] Swati Chandurkar, Sneha Mugade, Sanjana Sinha, Pooja Borkar, “Implementation of real time bus monitoring
and passenger information system,” International Journal of Scientific and Research Publications, Vol. 3, Issue 5,
May 2013.
[56] Pankaj Verma, J. S. Bhatia, “Design and development of GPS-GSM based tracking system with Google map
based monitoring,” International Journal of Computer Science, Engineering and Applications, Vol. 3, No.3, June
2013.
[57] Madhu Manikya Kumar, K. Rajesekhar, K. Pavani, “Design of punctually enhanced bus transportation system
using GSM and Zigbee,” International Journal of Research in Computer and Communication Technology, Vol. 2,
Issue 12, December 2013.
[58] N. Vijayalashmy, V. Yamuna, G. Rupavani, A. Kannaki@VasanthaAzhagu,“ GNSS based bus monitoring and
sending SMS to the passengers,” International Journal of Innovative Research in Computer and Application
Engineering, Vol. 2, Special Issue 1, March
2014.
[59] R. Manikandan, S. Niranjani, “Implementation on real time transportation information using GSM query
response system,” Contemporary Engineering Sciences, Vol. 7, No.11, pp: 509-514, 2014.
[60] G. Raja, D. NaveenKumar, G. Dhanateja, G. V. Karthik, Y. Vijay Kumar, “Bus Position monitoring system to
facilitate the passengers,” International Journal of Engineering Science and Advanced Technology(IJESAT),
Volume-3, Issue-3, pp: 132-135, 2014.
[61] S. Eken, A. Sayar, “A Smart bus tracking system based on location aware services and QR codes,” IEEE
International Symposium on Innovations in Intelligent and Applications Proceedings, pp: 299-309, 2014.
[62] Vishal Bharte, Kaustubh Patil, Lalit Jadhav, Dhaval Joshi , “ Bus Monitoring System Using Polyline Algorithm
,” International Journal of Scientific and Research Publications, Volume 4, Issue 4, April 2014.
[63] Shekhar Shinde , Vijaykumar Nagalwar , Nikhil Shinde , B.V.Pawar, “ Design of E-City Bus Tracking System
,”Int. Journal of Engineering Research and Applications, ISSN : 2248-9622,
[64] Biesinger, J., Burr, L., & Terry, T. (2017). Final Group Project-Optimal Route Finding
[65] Amirgholy, M., Golshani, N., Schneider, C., Gonzales, E. J., & Gao, H. O. (2017). An advanced traveler
navigation system adapted to route choice preferences of the individual users. International Journal of
Transportation Science and Technology, 6 (4), 240-254.
[66] Szabó, C., & Sobota, B. (2012). Path-finding algorithm application for route-searching in different areas of
computer graphics. In New Frontiers in Graph Theory. InTech.
[67] Verma, R., Shrivastava, A., Mitra, B., Saha, S., Ganguly, N., Nandi, S., & Chakraborty, S. (2016, April).
UrbanEye: An outdoor localization system for public transport. In INFOCOM 2016-The 35th Annual IEEE
International Conference on Computer Communications, IEEE (pp. 1-9). IEEE.
[68] H. Aly and M. Youssef, “Dejavu: An accurate energy-efficient outdoor localization system,” in Proc. of
SIGSPATIAL’13. New York, NY, USA: ACM, 2013, pp. 154–163.
[69] R. Mandal, N. Agarwal, S. Nandi, P. Das, A. Anvit, S. Sanyal, and S. Saha, “Stoppage pattern analysis of
public bus GPS traces in developing regions,” in Proc. of PerCom ’15, 2015, pp. 276–279.
[70] P. Zhou, Y. Zheng, and M. Li, “How long to wait? predicting bus arrival time with mobile phone based
participatory sensing,” IEEE Transactions on Mobile Computing, vol. 13, no. 6, pp. 1228–1241, June 2014.
[71] J. Biagioni, T. Gerlich, T. Merrifield, and J. Eriksson, “Easytracker: Automatic transit tracking, mapping, and
arrival time prediction using smartphones,” in Proc. of SenSys ’11. New York, NY, USA: ACM, 2011, pp. 68–81.
[72] T. Vincenty, “Transformation of co-ordinates between geodetic systems,” Survey Review, vol. 18, no. 137, pp.
128 – 133, 1965.
[73] J. Eriksson, L. Girod, B. Hull, R. Newton, S. Madden, and H. Balakr- ishnan, “The pothole patrol: using a
mobile sensor network for road surface monitoring,” in Proc. of MobiSys ’08. ACM, 2008, pp. 29–39.
[74] R. Bhoraskar, N. Vankadhara, B. Raman, and P. Kulkarni, “Wolverine: Traffic and road condition estimation
using smartphone sensors,” in Proc. of COMSNETS ’12, Jan 2012, pp. 1 – 6.
[75] Halaoui, H. (2015). Smart navigation: using artificial intelligent heuristics in navigating multiple destinations.
Proceedings of SOTICS.
[76] Casey, B., Bhaskar, A., Guo, H., & Chung, E. (2015). Design and implementation of an intermodal trip planner.
Road & Transport Research: A Journal of Australian and New Zealand Research and Practice, 24 (4), 45.
[77] Ahuja, RK, Mehlhorn, K, Orlin, J & Tarjan, RE 1990, ‘Faster algorithms for the shortest path problem’, Journal
of the Association for Computing Machinery, 37, 213–23.
[78] Casey, B, Bhaskar, A, Guo, H & Chung, E 2014, ‘Critical review of time dependent shortest path algorithms,
an intermodal trip planner perspective’, Transport Reviews: A Transnational Transdisciplinary Journal, DOI:
10.1080/01441647.2014.921797.
[79] Dantzig, GB 1960, ‘On the shortest route through a network’, Management Science, 6, 187–90.
[80] Dial, RB 1969, ‘Algorithm 360: shortest-path forest with topological ordering [H]’, Communications of the
ACM, 12, 632–33.
[81] Bellman, RE 1958, ‘On a routing problem’, Quarterly of Applied Mathematics, 16, 87–90.
[82] Bousquet, A, Constans, S & El Faouzi, N-E 2009, ‘On the adaptation of a label-setting shortest path algorithm
for one-way and two-way routing in multimodal urban transport networks’, Proc. International Network
Optimization Conference 2009, available at [http://www.di.unipi.it/](http://www.di.unipi.it/) optimize/Events/proceedings/.
[83] Dijkstra, EW 1959, ‘A note on two problems in connexion with graphs’, Numerische Mathematik, 1, 269–71.
[84] Fu, L, Sun, D & Rilett, LR 2006, ‘Heuristic shortest path algorithms for transportation applications: State of the
art’, Computers and Operations Research, 33, 3324–43.
[85] Goldberg, AV. & Harrelson, C 2005, ‘Computing the shortest path: A search meets graph theory’, Proc. 16th
Annual ACM-SIAM Symposium on Discrete Algorithms, Society for Industrial and Applied Mathematics, 156–65.
[86] Hart, PE, Nilsson, NJ & Raphael, B 1968, ‘A formal basis for the heuristic determination of minimum cost
paths’, IEEE Transactions on Systems Science and Cybernetics, 4, 100–07.
[87] Johnson, EL 1972, ‘On shortest paths and sorting’, Proc. ACM Annual Conference 19 72 – Volume 1, Boston,
Massachusetts, United States, pp. 510–17.
[88] Research Record: Journal of the Transportation Research Board, No. 2284, 40–46.
[89] Miska, MP, Nantes, A, Torday, A, Jin, H & Chung, E 2013, ‘Model-free networks as basis for transport data
hub’, Transportation Research Board 92nd Annual Meeting, Compendium of Papers, Paper 13-3481.
[90] Pohl, I 1969, Bi-directional and Heuristic Search in Path Problems. Department of Computer Science, Stanford
University.
[91] Khani, A, Lee, S, Hickman, M, Noh, H & Nassir, N 2012, ‘Intermodal path algorithm for time-dependent auto
network and scheduled transit service’, Transportation
[92] Schulz, F 2005, Timetable Information and Shortest Paths. PhD Dissertation, Karlsruhe Univ.
[93] Translink (Online), Translink Public Transport Performance Data - General Transit Feed Specification
Translink, Brisbane. Available at:
[http://translink.com.au/about-translink/reporting-and-publications/public-transport-performance-](http://translink.com.au/about-translink/reporting-and-publications/public-transport-performance-)
data.
[94] Nassir, N, Khani, A, Hickman, M & Noh, H 2012, ‘Algorithm for intermodal optimal multidestination tour
with dynamic travel times’, Transportation Research Record: Journal of the Transportation Research Board, No.
2283, 57–66.
[95] Nalepa, G. J., & Bobek, S. (2014). Rule-based solution for context-aware reasoning on mobile devices.
Computer Science and Information Systems, 11 (1), 171-193.
[96]https://scholarcommons.usf.edu/cgi/viewcontent.cgi?referer=https://scholar.google.com.tr/&httpsredir=1&articl
e=1740&context=jpt
[97]Neff, J. and M. Dickens. 2017. 2016 Public Transportation Fact Book, 67th Edition. Washington, DC: American
Public Transportation Association, Retrieved from
[http://www.apta.com/](http://www.apta.com/) resources/statistics/Documents/FactBook/2016-APTA-Fact-Book.pdf
[98]Vuchic, V. 2007. Urban Transit Systems and Technology. Hoboken, NJ: John Wiley & Sons, Inc.
[99]Wikibooks. 2017. Fundamentals of Transportation/Transit. Retrieved from https://en.wikibooks.
org/wiki/Fundamentals_of_Transportation/Transit
[100]Richard, M. 2009. “Amount of Space Required to Transport People by Car, Bus, or Bicycle.” Treehugger.
Retrieved from https://www.treehugger.com/cars/amount-of-space-requiredto-transport-people-by-car-bus-or-
bicycle.html
[101] Jittrapirom, P., Caiati, V., Feneri, A. M., Ebrahimigharehbaghi, S., Alonso González, M. J., & Narayan, J.
(2017). Mobility as a service: A critical review of definitions, assessments of schemes, and key challenges.
[102] NEMÞANU, F., SCHLINGENSIEPEN, J., BURETEA, D., & IORDACHE, V. (2016). Mobility as a service
in smart cities. RESPONSIBLE ENTREPRENEURSHIP VISION, DEVELOPMENT AND ETHICS, 425.
[103] Deloitte. Deloitte: Retrieved from https://www2.deloitte.com/content/dam/Deloitte/nl/Documents/consumer-
business/deloitte-nl-cb-ths-rise-of-mobility-as-a-service.pdf
[104] MaaS Alliance. Retrived From: https://maas-alliance.eu
[105]ÇELİKBAŞ, M. K. (2018, July 25). Prezi: Retrived From: https://prezi.com/6visatymves0/maas/
```


