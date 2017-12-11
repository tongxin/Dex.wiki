# Introduction

The Collaborative Analytics Protocol is an application-level protocol for orchestrating data and computation inter-operations across data systems and services. The protocol defines a unified communication interface with which an extension module or a federation service of data analytics can be built over a group of heterogeneous data systems. The protocol is designed to be stateless and the implemented service should reflect immutability, the primary principle behind functional programming. 

# Service model

OA advocates an active data service model as a basis for building federated data analytics systems. Messages may contain actions to be invoked on the data sets addressed along the messages. With active messages a better data-computation co-location can be achieved for reduced data movement over the network. In addition to being active, another design benefit for using OA messages is the easy composition of complex functions out of completing a group of simple messages each requests a unit of work or a continuous service related to a data stream. For instance, a message to complete function F over D could be decomposed into two phases if F applies D equals F1 applies D followed by application of F2. In other cases, if data set D is partitioned into D1 and D2, then a data parallel function F can be turned into duplicated messages over data partitions D1 and D2. A third type of service composition which is also widely used in building ETL like data pipeline is a network of stream based services connected with message pipes. In OA, message pipes are implemented as data sets with special properties such as timestamps and usage count. Streams are also subject to policy controlled automatic memory management.  
Like RESTful services, OA services should conform to the following constraints: 
 - service takes the form of request and response. In general the request syntax determines the type of requested service which can be data, data summary, and computation.
 - protocol supports three categories of data computation: built-in methods, inline scripts and server functions. Built-in methods are a small set of basic analytics functions defined in the protocol, e.g., data summary. In-line scripts are short programs embedded in the requests to be executed by the service provider. A server function is site-specific function offered by a particular server and is identified as distinct resource within the server namespace. 
 - stateless, meaning no application context is maintained between requests on the server. References to the required resources must be included in the request.
 - unified identification of resources. General purpose resources named by URIs include data, streams and server functions

# Data model

An extensible data model is built in with OA to facilitate both application logic composition and performance tuning. The core of the OA data model is the representation of data in data sets, each being a group of named vectors of the same size. Following the naming convention commonly adopted by popular data platforms, we also call this kind of data sets data frames. 

# Control channel and data channel

Constituent nodes(agents) communicate over two types of channels, the control channels and the data channels. Individual data agents and the service controller exchange commands and responses over dedicated control channels whereas across data agents data channels are set up for communicating bulk data blocks. 

# Protocol

The OA protocol defines the format of command messages exchanged between OA agents. 

# API

The API defines the set of functionalities that OA services expose to the users. The API draws a clear line of abstraction between the internal and external domains of Dex. 

# Controller and controlling context

Controlling context, or Dex context, maintains the global state and the name-to-resource mapping throughout the entire OA session. 

# Resource life time management

 

