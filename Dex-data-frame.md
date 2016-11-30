## Data model

At the center of the Dex interoperation protocol is the Dex data model which defines a data frame's representation and accessing methods. A data frame is defined as a list of equal sized columns, each given a name and a data type. 

## Construction

Construction of a data frame requires as input the column names and column types. 

## Iteration

Data frames can be operated as individual operands through data frame operators, such as join and union, or be queried using its column and row iterators. Complex select queries are not part of the data model; they are left to the extensions. 

