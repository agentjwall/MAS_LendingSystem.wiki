## Choice of the network generation model:

We will lay out the consumer/banker network using the Watts Beta Small World model, also known as the Watts-Strogatz model. It produces graphs with high clustering, short average path lengths, and few hubs. This will enable us to see neighborhood effects within the clusters, but consumers will also be able to communicate with agents outside their own cluster. The Watts network model has been used to simulate networks such as power grids and the famous "six degrees of separation" seen among Hollywood actors. Power grids which underlie real-world neighborhoods are a good approximation of the arrangement of houses and businesses.

Citation: 
> The European Physical Journal B - Condensed Matter and Complex Systems, 2000, Volume 13, Number 3, Page 547
A. Barrat, M. Weigt

> [Link](http://link.springer.com/article/10.1007%2Fs100510050067?LI=true#)

[Watts Beta Small World Generator](http://repast.sourceforge.net/docs/api/repast_simphony/repast/simphony/context/space/graph/WattsBetaSmallWorldGenerator.html) 

## Implementation Helpers
```java
NetworkFactory.createNetwork(java.lang.String netName, Context<T> context, boolean isDirected, 
EdgeCreator<? extends RepastEdge<T>,T> edgeCreator)
```