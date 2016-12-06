## dex.DexEnv

The run time environment that maintains all the required management facilities for a single Dex instance, a Dex server or a Dex agent.

```
DexEnv {
    _rpcService: RpcService
    _streamService: StreamService
    _dexLookupSerivce: DexLookupService
    _lowerDexAddress: RpcAddress 
    _upperDexAddress: RpcAddress
}

```

## dex.Dex

Defines the state of a Dex instance, the concrete data collection created and visible within a Dex session. 

```
Dex {
    _id: int
    _env: DexEnv
    _dfs: [DFrame]
    
}
```

## dex.DFrame

Internal representation of data frames.

```
DFrame { 
    _name: String
    _schema: [DataType, String]  // a list of column names and types
    _partitionInfo: PartitionInfo
    _materialized: Boolean
    _iterator: Iterator

}

PartitionInfo {
    
}

```

