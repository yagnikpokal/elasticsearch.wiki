# Mapping of elastic search with relational database
Index    = Table

Mapping  = schema

Field    = Column

Document = Row

# Cluster
- Assume that i have started application on one machine and started application on another machine and both will give a combine output then it will be a cluster. Or we can do it on a same machine using virtual machine.

# Node
- Single instance of elastic search runs on VM or physical machine
- Multiple nodes creates cluster
- Nodes store and index data, and they can communicate with each other to distribute data and queries efficiently across the cluster.


# Index
- Collection of the documents
- Index have there namespace for the documents, setting, maps etc

# Document
- JSON Object

# Field
- Key value pair in document

# Mapping
- Mapping defines the structure and data type of the field

# Shard
- Shard is the basic unit of data storage and search
- When indexes created then we can define primary and secondary shard

## Primary shard
- Main copy of the data index
- When document is indexed then it is stored in primary shard

## Secondary shard
- Copy of primary shard