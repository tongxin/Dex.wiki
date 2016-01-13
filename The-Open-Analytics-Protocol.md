# Introduction

The Open Analytics (OA) Protocol is an application-level protocol for orchestrating data and computation inter-operations across data platforms. The protocol defines a unified communication interface with which an extension or a confederation of analytics services can be built over a group of heterogeneous data platforms. The protocol is designed to be stateless and the implemented service should reflect immutability, the primary principle behind functional programming. 

# Architecture

OA is designed with an orientation towards building a REST like analytics service architecture. Like RESTful services, OA services should conform to the following constraints: 
 - service takes the form of request and response 
 - stateless, meaning no application context is maintained between requests on the server
 - unified identification of resources
 