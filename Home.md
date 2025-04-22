Welcome to the hadoop wiki!

Hadoop originates from Yahoo


# Deprecated
> In the early days of Hadoop, big data was by definition a monolithic and centralized approach. But today’s data producers and data consumers rarely run on the same infrastructure. Systems of record (aka: sources of truth) are themselves often running on a distributed Service Mesh architecture. Data "hubs" are often just a single node among many other decentralized data repositories. Data Lakehouses rarely serve the needs of an entire enterprise, and instead there are many data lakes with metaphorical data streams and rivers connecting them.

> Early on our research showed that all the interesting action around big data was happening in the cloud and none of the early vendors had a compelling cloud strategy


Hadoop Java libraries：**alive**
- Hell, you can't run Spark without them. These are used in various big data technologies.

Hadoop MapReduce: **Deprecated**
- Use a more recent execution engine like Spark/Trino instead. 
- Its associated technologies like Yarn goes deprecated as well.

Hadoop Distributed File System: **Deprecated**
- It is typically preferred to use object storage to separate your storage and compute costs.