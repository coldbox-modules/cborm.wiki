A core plugin exists called ORMService that extends the base service class and offers a nice integration to this service layer as a plugin that can be retrieved from any handler, interceptor or plugin via getPlugin() calls or the plugin injection DSL.

```javascript
// A handler with an injected plugin
component{
  property name="ORMService" inject="coldbox:plugin:ORMService";

  function saveUser(event){
      // retrieve and popualte a new user object
      var user = populateModel( ORMService.new("User") );

      // save the entity using hibernate transactions
      ORMService.save( user );
     
      setNextEvent("user.list");
  }

  function list(event){
    var rc = event.getCollection();

    //get a listing of all users with paging
    rc.users = ORMService.list(entityName="User",sortOrder="fname",offset=event.getValue("startrow",1),max=20);

    event.setView("user/list");
  }
}

// Calling the plugin directly
function index(event,rc,prc){
    prc.data = getPlugin("ORMService").list("Permission");
}
```
As you can see from the code above I can either use the WireBox injection DSL to inject the plugin:

```javascript
property name="ORMService" inject="coldbox:plugin:ORMService";
```
or use it directly via getPlugin() calls. 

```javascript
    getPlugin("ORMService").list("Permission");
```

Once you have a reference to the base ORM service then you can just any of its methods to interact with ORM entities and so forth. The drawback about the plugin usage is that you can not add custom functions to it or tell it to work on a specific entity for all operations. It is a very simple API, but if you need more control then we can start using other approaches shown below.


