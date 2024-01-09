[Dynamo: Amazon’s Highly Available Key-value Store](https://github.com/papers-we-love/papers-we-love/blob/main/datastores/dynamo-amazons-highly-available-key-value-store.pdf)  
[The Akamai Network: A Platform for High-Performance
Internet Applications](https://www.akamai.com/site/en/documents/research-paper/the-akamai-network-a-platform-for-high-performance-internet-applications-technical-publication.pdf)



### Challenges
- random position assignment of each node on the ring leads to non-uniform data and load distribution.  
- the basic algorithm is oblivious to the heterogeneity in the performance of nodes
- if loads are not distributed uniformly, and one node gets hot, can result in **Cascading Failure** of the nodes.

### Solutions
Instead of mapping a node to a single point in the circle, each node gets
assigned to multiple points in the ring. Dynamo uses the concept of “virtual nodes”. A virtual node looks like a single 
node in the system, but each node can be responsible for more than one virtual node. Effectively, when a new node is added to
the system, it is assigned multiple positions (henceforth, “tokens”) in the ring.  The virtual nodes improve the load balancing of the system and prevent hotspots.
  
Using virtual nodes has the following advantages:  
1. If node becomes unavailable, the load handled by this node is evenly dispersed across the remaining available nodes
2. When a node becomes available again, or a new node is added to the system, the newly available node accepts a roughly equivalent amount of load from each of the other available nodes. 
3. The number of virtual nodes that a node is responsible can decided based on its capacity, accounting for heterogeneity in the physical infrastructure.


## Ensuring Uniform Load Distribution
1. T random tokens per node, partition by token value.
2. T random tokens per node, equal sized partitions.
3. Q/S tokens per node, equal-sized partitions


## Alternate options
- Linear hashing [^](https://en.wikipedia.org/wiki/Linear_hashing)
- Rendezvous hashing[^](https://en.wikipedia.org/wiki/Rendezvous_hashing)


# Implementation
