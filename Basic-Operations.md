## Write

API
```
message PutRequest {
	bytes key = 1;
	bytes value = 2;
	uint64 ExpiresAt = 3; //TTL
	uint64 partid = 4;
}

message PutResponse {
	bytes key = 1;
}
```

```autumn-client``` example

```
autumn-client put <OID> <FILENAME>
```

## Read
API
```
message GetRequest {
	bytes key = 1;
	uint64 partid = 2;
}

message GetResponse {
	bytes key = 1;
	bytes value = 2;
}
```

```autumn-client``` example

```
autumn-client get <OID>
```


## Delete

API
```
message DeleteRequest {
	bytes key = 1;
	uint64 partid = 2;

}

message DeleteResponse {
	bytes key = 1;
}
```

```autumn-client``` example

```
autumn-client del <OID>
```

## Range

API
```
message RangeRequest{
	bytes prefix = 1;
	bytes start = 2;
	uint32 limit = 3;
	uint64 partid = 4;
}

message RangeResponse {
	uint32 truncated = 1;
	repeated bytes keys = 2;
}
```

```autumn-client``` example

```
autumn-client ls //list all OIDs
```

```
autumn-client ls --start <START> //list all OIDs from <START>
```

```
autumn-client ls --start <START> --prefix <PREFIX> //list all OIDS which has prefix <PREFIX> from <START> 
```

```
autumn-client ls --limit <NUM> //list all OSDs whose number is less than <NUM>
```

## Version