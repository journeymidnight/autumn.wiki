
### Setup 

#### Start autumn with 1 stream_manager, 1 partition server and 1 node

```
cd contrib/docker/
docker-compose up
```

It will open port 2379 for etcd connection and 9955 for partition server.

or 
```
docker-compose up --scale extent-node=3
```
to start 3 nodes.


#### Bootstrap: create the very first region which has 1 replicas

build the client binary
```
cd cmd/autumn-client
make
./autumn-client bootstrap --replication 1
```
And you can see logs from ```partition-server``` which is like this:
```
...
replayed log number:0, mt size is 106, time taken 2ms, read size 0
```

#### Usage

Please check [[Basic Operations]]


