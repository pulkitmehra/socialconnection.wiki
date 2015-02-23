# Design Overview

***

Its a web application broken into sub-modules. Below are the modules available

1. socialconnection-core
1. socialconnection-data
1. socialconnection-services
1. socialconnection-web
1. socialconnection-webapp

**For Testing**

There are test cases folder

1. Functional Test(FT)
1. User Acceptance Test (UAT)

Here are the details of each

## Socialconnection-core

It contain only the domain of the application. Its powerful because it is light and does not depend on any other third part dependency (Domain Driven Design). It has interfaces for Repository and Services. Below is the class diagram

![Model-Core](http://s22.postimg.org/9fvtwmzi9/core_model.png)


## Socialconnection-data

There are two implementation of repositories

1. Neo4j Graph Database using Spring-Neo4j-data
1. Adjacency List Graph Implementation

Which Implemetation to be used is decided by Spring profile. Use `-Dsocial.connection.profile=Neo4j or Graph` for switching implementation at run-time. See `WebAppConfig `class

MOdel

### Neo4j Repository Implementation

Spring data is used for accessing Graph database. Spring provides `Neo4jTemplate` class which takes care of CRUD operations and transactions. It has SQL like Cypher languages for traversing graph. See `Neo4jPersonRepository `class.

Below is the sample cypher for accessing person nodes

`MATCH p = shortestPath((from:PERSON) - [:KNOWS*]- (to:PERSON) ) `
`WHERE from.name={fromName} AND to.name={toName} return p`

### Home grown Graph Implementation

A simple Graph implementation backed up by Adjacency list.For traversing graph Breadth First Search is used.

Note: Implementation does not support duplicate nodes.

Below is the model diagram.

DIAGRAM

### socialconnection-services

A service facade abstracting Repositories. This layer also manages transaction and do validation.

This layer is capable of throwing

* UnknownPersonException
* PersonServiceException




