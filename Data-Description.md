## Data Format

We have provided the network data of Amsterdam that has been used for 3D partitioning study and processed speed data in three different formats
* **CSV** - https://en.wikipedia.org/wiki/Comma-separated_values
* **JSON** - https://en.wikipedia.org/wiki/JSON
* **MAT** - MATLAB data (binary file for storing variables)

All the format contains the same tables with the same variable names and values which is explained in the next section.

## Tables

There are three tables provided. 2 tables are for the network description - links and nodes, and 1 table is for the speed data.

### Links 
There are 208 links in the Amsterdam network. In the links table, there are 5 variables for the network description.
```
id         -   unique link id number
o_node     -   origin node id of the link
d_node     -   destination node id of the link
neighbors  -   link ids of the neighbors of the link
distance   -   pythogoras distance between the origin and destination node coordinates 
which can be found from the nodes table.
```

### Nodes

There are 214 nodes to represent the 208 links. There are 5 variables in the table for the node description of the network.
```
id              -   unique node id number
coordinates     -   [latitude, longitude] - the geographical position of the given node
neighbors       -   node ids of the nodes thats neighbour to this node
link_neighbors  -   link ids of the links attached to the node
neighbor_length -   number of link neighbours
```

### Speeds
This is the processed speed data which gives the speed per link for consecutive time slices for a given day. There are data for 35 days and each day have speed data for 8 hours from 7 am to 3pm with 10 min aggregation. You can easily reconstruct the 35 3D maps using this table along with the links and nodes table.
```
date    -   [dd-mm-yyyy] - date of the day that the speed data is represented 
speed   -   this is a vector (list of numbers) representing the traffic speed in m/s for 
the whole day. The dimension of the speed vector is (number of links * number of time 
slices). In our case, this is (208 * 48). 
```