# Introduction

The Collaborative Analytics Protocol is an application-level protocol for orchestrating data and computation inter-operations across data systems and services. The protocol defines a unified communication interface with which an extension module or a federation service of data analytics can be built over a group of heterogeneous data systems. The protocol is designed to be stateless and the implemented service should reflect immutability, the primary principle behind functional programming. 

# Service model

Collaborative Analytics centers around a platform neutral abstraction of data and computation. The framework advocates an active service model for building federated data analytics systems. Active messages enclose functions to be invoked on the data sets addressed along the messages. Active messages provide effective means for data colocation for reduced data movement over the network. Moreover, we can compose a complex data analytics function using a series of simple active messages which are pipelined together through their input and output streams. For instance, a message to complete function F over D could be decomposed into two phases if F applies D equals F1 applies D followed by application of F2. In other cases, if data set D is partitioned into D1 and D2, then a data parallel function F can be turned into duplicated messages over data partitions D1 and D2. A third type of service composition which is also widely used in building ETL like data pipeline is a network of stream based services connected with message pipes. In OA, message pipes are implemented as data sets with special properties such as timestamps and usage count. Streams are also subject to policy controlled automatic memory management.  
Like RESTful services, collaborative analytics services should satisfy the following constraints: 
 - service takes the form of request and response. In general, the request syntax determines the type of requested service which can be data, data summary, and computation.
 - the protocol supports three categories of data computation: built-in methods, inline scripts and server functions. Built-in methods are a small set of basic analysis functions defined in the protocol, e.g., data summary. Inline scripts are short programs embedded in the requests to be executed by the service provider. A server function is site-specific function offered by a particular server and is identified as a unique resource within the server namespace. 
 - stateless, meaning no application context is maintained between requests on the server. References to the required resources must be included in the request.
 - unified identification of resources. General purpose resources named by URIs include data, streams and server functions

# Data model

An extensible data model is built in to facilitate both application logic composition and performance tuning. The central part of the data model are the logical representation and the global physical identification of data in data sets. We support two types of data sets, Dataframe and DataCube. A dataframe is a one dimensional list of data records with a fixed record type, which is the dataframe's schema. A datacube is multi-dimensional data array of a scalar type. Physically, dataframes and datacubes can be decomposed into a series of data partitions or data blocks, which form the target units of data query end points. Each data block is assigned a unique global id once it's created. 

# Embedded script

The active message encloses a script which programs the actions to be taken once the message is received. The language of the script is formally defined as a functional language over data vectors and data frames.


# Control channel and data channel

Constituent nodes(agents) communicate over two types of channels: the control channels and the data channels. Servers exchange commands and responses over dedicated control channels whereas data channels are set up for transferring bulk data blocks. 

# Protocol

The protocol defines the format of command messages exchanged between server agents. 

# API

The API defines the set of functionalities that OA services expose to the users. The API draws a clear line of abstraction between the internal and external domains of Dex. 

# Controller and controlling context

Controlling context, or Dex context, maintains the global state and the name-to-resource mapping throughout the entire OA session. 

# Resource life time management

 

