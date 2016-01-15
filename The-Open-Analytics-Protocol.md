# Introduction

The Open Analytics (OA) Protocol is an application-level protocol for orchestrating data and computation inter-operations across data platforms. The protocol defines a unified communication interface with which an extension or a confederation of analytics services can be built over a group of heterogeneous data platforms. The protocol is designed to be stateless and the implemented service should reflect immutability, the primary principle behind functional programming. 

# Service model

OA is designed with an orientation towards building a REST like analytics service architecture. Like RESTful services, OA services should conform to the following constraints: 
 - service takes the form of request and response. In general the request syntax determines the type of requested service which can be data, data summary, and computation.
 - protocol supports three categories of data computation: built-in methods, inline scripts and server functions. Built-in methods are a small set of basic analytics functions defined in the protocol, e.g., data summary. In-line scripts are short programs embedded in the requests to be executed by the service provider. A server function is site-specific function offered by a particular server and is identified as distinct resource within the server namespace. 
 - stateless, meaning no application context is maintained between requests on the server. References to the required resources must be included in the request.
 - unified identification of resources. General purpose resources named by URIs include data, streams and server functions

# Data model

An extensible data model is built in with OA to facilitate both application logic composition and performance tuning. The core of the OA data model is the representation of data in data sets, each being a group of named vectors of the same size. Following the naming convention commonly adopted by popular data platforms, we also call this kind of data sets data frames. 

# Resource life time management

 

