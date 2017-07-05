## Data Format

We have provided the network data of Amsterdam that has been used for 3D partitioning study and processed speed data in three different formats
* CSV - https://en.wikipedia.org/wiki/Comma-separated_values
* JSON - https://en.wikipedia.org/wiki/JSON
* MAT - MATLAB data (binary file for storing variables)

All the format contains the same tables with the same variable names and values which is explained in the next section.

## Tables

There are three tables provided. 2 tables are for the network description - links and nodes, and 1 table is for the speed data.

### Links 
There are 208 links in the Amsterdam network. In the links table, there are 5 variables
```
id  
o_node
d_node
neighbors
distance
```

### Nodes
```
id  
coordinates
neighbors
link_neighbors
neighbor_length
```

### Speeds
```
date
speed
```
