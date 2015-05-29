The WireBox injection DSL has an injection namespace called entityService that can be used to wire in a BaseORMService or any [Virtual Entity Service](https://github.com/ColdBox/cbox-cborm/wiki/Virtual-Entity-Service.md). The question is, which base or virtual entity service? Well, they are completely virtual! You don't have to write these service layers, we provide them for you and it pretty much takes you about 80-85% off the way in needed functionality.

| Inject Content | Description |
| --- | --- |
| entityService | Inject a BaseORMService object for usage as a generic service layer, pretty much the same as using the plugin approach. |
| entityService:{entity}  | Inject a VirtualEntityService object for usage as a service layer based off the name of the entity passed in. |

```javascript
component{
    // Generic ORM service layer
    property name="genericService" inject="entityService";
    // Virtual service layer based on the User entity
    property name="userService" inject="entityService:User";
}
```

> **INFO** The example above showcases property or field injection, but you can easily also use it for constructor or setter injection. You can also encapsulate them in your WireBox binder and inject by Identifiers.