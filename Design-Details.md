# Design Overview

***

Its a Java 8 based web application. This application is broken into sub modules for better maintainability. Following are the modules:

1. socialconnection-core
1. socialconnection-data
1. socialconnection-services
1. socialconnection-web
1. socialconnection-webapp

**For Testing**

Application has following testing strategies

1. Unit Test
1. Functional Test(FT)
1. User Acceptance Test (UAT)

Lets see each module to understand the design

## Socialconnection-core

It contain only the domain of the application. Its powerful, because it is light and does not depend on any other third part dependency (Domain Driven Design). Apart from models, it has interfaces for Repository and Services also. Below is the class diagram

![Model-Core](http://s22.postimg.org/9fvtwmzi9/core_model.png)


## Socialconnection-data

Repositories encapsulates data storage logic i.e. CRUD.There are two implementation of repositories

1. Neo4j, Graph Database
1. Graph, Using Adjacency List Graph Implementation

Implementation to be used is decided by Spring profile. Use `-Dsocial.connection.profile=Neo4j or Graph` for switching between the implementation during server start-up. See `WebAppConfig `class

MOdel

**Neo4j Repository Implementation**

Neo4j is open source big data technology, catering to highly linked data scenarios.We have used Neo4j Spring data abstraction. Spring has clean way of accessing Neo4j database. Spring provides `Neo4jTemplate` class which takes care of CRUD operations and transactions. Neo4j has SQL like Cypher languages for traversing graph. See `Neo4jPersonRepository `class. Also see, `PersonRepositoryConfig `class which initialize and binds file based Neo4j DB

Below is the sample cypher for finding path between two given persons

`MATCH p = shortestPath((from:PERSON) - [:KNOWS*]- (to:PERSON) ) `
`WHERE from.name={fromName} AND to.name={toName} return p`

**Home grown Graph Implementation**

Its a simple Graph implementation backed by Adjacency list .For traversing and searching graph, Breadth First Search is used.

Note: Implementation does not support duplicate nodes.

Below are the classes to see
* Graph, encapsulates Adjacency list
* BFSTraversal, For BFS searching
* GraphUtil, like Collections class in JAVA

Below is the model diagram.

DIAGRAM

### socialconnection-services

A service facade abstracting Repositories. This layer also manages transaction and validation.All the business logic reside in this layer. See `PersonServiceImpl`

This layer is capable of throwing following exceptions to the caller

* UnknownPersonException, if give name does not exist in the system
* PersonServiceException, wraps underlying layer exception

### socialconnection-web

This is an Adapter layer which exposes business logic as REST API. Spring MVC is used as REST framework. All view transfer object resides in this modules.

For exception handling, spring's `@ControllerAdvice` is used, which coverts Exception class into REST error Response(JSON/XML). Adapter are capable of returning XML and JSON response as per `ACCEPT `header This module also initialize small data set after context initialization, see class `PostContextDataInitializer`. This module also fuses Application-Context and Web-Application-Context.

### socialconnection-webapp

This modules collect all the jars and form a deploy-able WAR achieve. Its based on Servlet 3.0 and has class based deployment descriptor. See `WebAppConfig`.

## Testing

Automated testing is one of the main factor which decides whether application is maintainable or not. Continuous and fast Regression turn around time help in fast DEV cycles and stable releases. TDD and BDD are the gold standards in software development.For faster feedback and regression cycles Continuous deployment using tools like Jenkins and Dev-ops (Chef, Ansible etc) are used. Generally a good testing strategy results in building continuous testing and deployment pipelines.

There are different level of TEST strategy. Following are the strategies used by Social-Connection web application

### Unit Testing

For quicker feedback and testing unit of code in isolation, `JUnits `are used. Junits feedback cycles are done using Maven. Below are the JUnits strategies used per module

soc

* socialconnection-core, core does not have any logic and has simple models and interfaces,So no unit testing is done
* socialconnection-data, Embedded Graph database is used for running test in isolation.
* socialconnection-services, Mockito is used for isolating service with underlying layers
* socialconnection-web, Spring-test and Mockito is used for testing controllers.
* socialconnection-webapp, Not required as module prepares WAR only.


### Functional Testing

Unit testing is for faster feed back cycles and for testing unit of code in isolation. It does not give a feed back as a collection of classes, working together as functionality. Functional test cases are written to describe the functional scenario and test collection of code producing a working software.

Social-Connection application used [Spock](https://code.google.com/p/spock/)for writing functional test cases.It describes test scenario in a more descriptive way. Functional test call on `PersonService `facade to test business logic.It uses Given, When , Then terminology for writing functional test case. Social-Connection uses Gradle for running Functional Test cases.Here is the code snippet, 

 ` def "Get all person in social connection"(){`
        `List<Person> persons`

        `given:`
        `"Persons are already added to the social connection graph"`
        `persons = dataBuilder.addPersonsToDB()`

        `when:`
        `"Caller request list of all the persons in the graph"`
        `persons = personService.getPersons()`

        `then:`
        `"Caller should get the list of persons"`
        `assert persons == old(persons)`
  `}`



### UAT Testing

Functional test cases is used on the API level. For testing application through Adapters interfaces like REST UAT test cases are used. Social-Connection application use BDD style UAT test cases. As per Domain driven design, the complexity always reside in domain and domain scenario should be transform into working Acceptance test.

Social-Connection uses Cucumber for writing BDD style test cases. Cucumber defines test cases in simple English.These test case use Spring's RestTemplate to invoke Social-Connection REST service. UAT test cases runs on actual environment and has a dependency of running and deploying application before running test cases. For achieving the same Dev-Ops tools like Vagrant and Ansible is used. Social-Connection uses Gradle build tool for running UAT test case Following is the snippet of feature file

`#`
`# Positive UAT Feature scenarion of Social connection.`
`#`
`Feature: Social Connection UAT positive cases`

  `Scenario: Fetching list of persons from social connection`
    `Given I have a REST Client and base url`
    `When I send a GET all person request to URL "/api/social/1.0/person" with accept header "application/json"`
    `Then I should get list of Persons as JSON response with status 200`
    `And The List size should be 7`


## Read deployment details, Deployment-Wiki
