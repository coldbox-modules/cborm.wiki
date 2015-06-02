> **Covers up to version 3.7.0**

 
![class BaseORMService](https://github.com/ColdBox/cbox-cborm/wiki/BaseORMService.jpg)

 The *BaseORMService* is an amazing service layer tool that can be used in any project. The idea behind this support class is to provide a very good base service layer that can interact with ColdFusion ORM via hibernate and entities inspired by [Spring's Hibernate Template](http://static.springsource.org/spring/docs/3.0.x/spring-framework-reference/html/classic-spring.html#classic-spring-hibernate) support. It provides tons of methods for query executions, paging, transactions, session metadata, caching and much more. You can either use the class on its own or create more concrete service layers by inheriting from this class. We also have a [virtual service layer](https://github.com/ColdBox/cbox-cborm/wiki/Virtual-Entity-Service) that can be mapped to specific entities and create entity driven service layers virtually. ColdBox also offers several integrations to this class via plugins and the [WireBox](http://wiki.coldbox.org/wiki/WireBox.cfm) injection DSL. 

> **Important** Please check out the latest API Docs for the latest methods and functionality. 