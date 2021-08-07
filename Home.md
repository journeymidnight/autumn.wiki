# Welcome to the Autumn wiki!

Autumn is a distributed key/value storage where keys and values could be arbitrary bytes system. the key should be less than 512 bytes and the value should be less than 64MB. The architecture is based on paper [Windows Azure Storage](https://www.sigops.org/s/conferences/sosp/2011/current/2011-Cascais/11-calder-online.pdf)

Check [Basic Operations]() and [Architecture]()


## Getting Started

### Build

```
make
```

will generate several binaries in the ```cmd``` directory.  
1. ```extent-node``` maintains the storage for a set of extent replicas assigned to it by the ```autumn-manager```. An EN has N disks attached, which it completely controls for storing extent replicas and their block. ```extent-node``` works in stream-layer.

2. ```autumn-manager``` keeps track of the stream namespace, what extents are in each stream, and the extent allocation across the Extent Nodes (EN) , while it is also responsible for keeping track of and splitting the massive Object Tables into RangePartitions and assigning each RangePartition to a Partition Server to serve access to the objects. ```autumn-manager``` is an embeded ```ETCD``` instance which also support 
 lock services. ```autumn-manager``` works in both stream-layer and partition-layer.

3. ```autumn-ps``` is responsible for serving requests to a set of RangePartitions assigned to it by the PM. The PS stores all the persistent state of the partitions into streams and maintains a memory cache of the partition state for efficiency

4. ```autumn-client``` is a command line tool to interact with ```autumn``` system which supports ```put object``` or ```get object```, etc

5. ```debug-tools``` and ```stream-client``` is for local testing.

### Run Autumn on a single node







