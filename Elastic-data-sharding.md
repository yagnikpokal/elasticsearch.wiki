# Sharding 
- Sharding is used to horizontally partition the data across multiple nodes to enable scalability and improved performance. Here are some key points about sharding in Elasticsearch:

### Shard Types:
- Elasticsearch supports two types of sharding: index sharding and document sharding.
- Index sharding divides an index into smaller pieces, while document sharding divides individual documents within an index.

### Primary and Replica Shards:
- Each shard, whether it's an index or document shard, can have one primary shard and zero or more replica shards.
The primary shard is responsible for all read and write operations, while replica shards serve as backups to provide high availability and load balancing.

### Scalability:
- Sharding is the primary method to scale an Elasticsearch cluster horizontally. As the data volume grows, you can add more nodes to the cluster and distribute shards across these nodes.

### Performance:
- Sharding can improve search performance because queries can be parallelized across multiple shards, allowing Elasticsearch to handle larger query loads.

### Data Distribution:
- Sharding ensures even distribution of data across nodes, preventing hotspots and enabling efficient resource utilization.