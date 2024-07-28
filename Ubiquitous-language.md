###  **Introduction**
This section wants to expose my motivation, intention, interpretation, and reflections on some implementation decisions of the concepts used in this project.  In short, an attempt to explain the construction philosophy to ensure the system's coherence.

### **DDD Concepts internal interpretation**

**Value Object**: Any immutable Object (Class or struct) whose identity depends on its status. So if you want to know if two instances are the same you need to compare every value of accessible property. So a Value Object has to implement the "IEquatable" interface where the Equatability compares every property

**Entity**: Any mutable object (Class) whose identity is delegated to a specific set of Value Objects (usually only one and of type "struct")- This concept has its contract "IEntity" and like The Value Object also has to implement the "IEquatable" interface but to compare only those value objects which have the mission to represent the identity. 

First consequences: 
Any Entity can be converted to a Value Object but not the opposite without adding an identification.
It is possible to make DDD without Entities but it is impossible to make DDD without Value Objects. You can check one example with the concept of the "camera" in the machine vision kernel example of this project where the camera is not an entity.

**Domain Event**: a good explanation of this is [here](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-events-design-implementation) but something that I want highlight is that in the context of software developing an "event," it is always something that happens in the past, but it is not necessary that has been ended, could be only that something has started.

