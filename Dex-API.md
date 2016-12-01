# Dex API 


## Start and stop Dex session

```
dex_session_begin (server, ... )
dex_session_end ()
```

Or, 
```
with dex_session (server, ... )

   ...
```

## create Dex data frame; link data frame to db table

```
dex_dataframe (name, type, partition)
dex_dataframe_from (name, type, partition, table)
dex_dataframe_link (name, table)
```

When a new data frame is created, the construction info is pushed down to the backend agent which creates a new RDD correspondingly.  

Note, a data frame is immutable similar to RDD whereas a table is mutable. 

When a data frame is linked to a db table, it's not materialize. Later, materializing the data frame will sync with the linked table automatically. 

## apply functions to a data frame. 

```
dex_apply (df, function, ... )
dex_group_apply (df, function, groupby)
dex_row_apply (df, function)
dex_filter (df, predicate)
```

## transform data frames

```
dex_join (df, df1, ...)
dex_union (df, df1, ...)
dex_duplicate (df, df1)
dex_project (df, cols, ...)
dex_repartition (df, df1, partition)
```
...

## iterators

```
dex_row_iterator (df, partition)

```
