![class BaseORMService](https://github.com/ColdBox/cbox-cborm/wiki/BaseORMService.jpg)

 The *BaseORMService* is a core model CFC of the module that will provide you with a tremendous gammut of API methods to interact with ColdFusion ORM Entities. 

## Concept 
The idea behind this support class is to provide a very good base or parent service layer that can interact with ColdFusion ORM via hibernate and entities inspired by [Spring's Hibernate Template](http://static.springsource.org/spring/docs/3.0.x/spring-framework-reference/html/classic-spring.html#classic-spring-hibernate) support.  This means that you don't need to create a service layer CFC in order to work with ORM entities. 

It provides tons of methods for query executions, paging, transactions, session metadata, caching and much more. You can either use the class on its own or create more concrete service layers by inheriting from this class. 

## Virtual Services
We also have a [virtual service layer](https://github.com/ColdBox/cbox-cborm/wiki/Virtual-Entity-Service) that can be mapped to specific entities and create entity driven service layers virtually. Meaning you don't have to be passing any entity names to the API methods to save you precious typing time.

## WireBox DSL
The module also registers a new WireBox DSL called `entityservice` which can produce virtual or base orm entity services that you can use to inject into your own event handlers or models.

* `entityservice` - Inject a global ORM service
* `entityservice:{entityName}` - Inject a Virtual entity service according to `entityName`

> **Important** Please check out the latest API Docs for the latest methods and functionality. 