
### Setup 

#### Start autumn with 1 stream_manager, 1 partition server and 1 node

```
cd contrib/docker/
docker-compose up
```

It will open port 2379 for etcd connection and 9955 for partition server..

#### Configure a DNS.

MacOS:

Since [docker network does not support internal IP](https://docs.docker.com/desktop/mac/networking/#i-cannot-ping-my-containers
). after the cluster is setup, edit /etc/hosts add a new entry:
```
127.0.0.1 partition-server
```

Linux:

Start a [DNS-proxy server](https://github.com/mageddo/dns-proxy-server)

```
sh linuxhost_run_dns.sh
```


#### Bootstrap: create the very first region which has 1 replics

build the client binariy
```
cd cmd/autumn-client
make
./autumn-client bootstrap --replication 1
```
And you can see logs from ```partition-server``` which is like this:
```
...
replayed log number:0, mit size is 106, time taken 2ms, read size 0
```

#### Usage

Please check [[Basic Operations]]


