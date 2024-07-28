###  **Introduction**
The objective of this section is not a simple vocabulary, this section wants to explain the motivation of some decisions and the intention of every concept used in this project and in some cases focus on aspects that are not very evident.

### **DDD Concepts internal interpretation**

**Value Object**: Any immutable Object (Class or struct) whose identity depends on its status. So if you want to know if two instances are the same you need to compare every value of accessible property. So a Value Object has to implement the "IEquatable" interface where the Equatability compares every property

**Entity**: Any mutable object (Class) whose identity is delegated to a specific set of Value Objects (usually only one and of type "struct")- This concept has its contract "IEntity" and like The Value Object also has to implement the "IEquatable" interface but to compare only those value objects which have the mission to represent the identity. 

First consequences: 
Any Entity can be converted to a Value Object but not the opposite without adding an identification.
It is possible to make DDD without Entities but it is impossible to make DDD without Value Objects. You can check one example with the concept of the "camera" in the machine vision kernel example of this project where the camera is not an entity.



