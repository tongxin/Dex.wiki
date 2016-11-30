## Data model

At the center of the Dex interoperation protocol is the Dex data model which defines a data frame's representation and accessing methods. A data frame is defined as a list of equal sized columns, each given a name and a data type. 

## Construction

Construction of a data frame requires as input the column names and column types. A data frame is immutable; its data won't chance once it's materialized. 

## Partition

A data frame can be partitioned into row groups following certain rules at construction time. Partition is part of data frame property; changing it requires repartitioning an existing data frame into a new one. 

## Iteration

Data frames can be operated as individual operands through data frame operators, such as join and union, or be queried using its row iterators. Complex select queries are not part of the data model; they are left to the extensions. 

