# Entities

The entities defined in the model are those identified as the key objects of interest to users and is an abstract class of conceptual objects. There are many instances of each entity which are described in bibliographic, holdings or authority data. 

An entity may be declared a superclass of other entities. Any instance of a subclass entity is also an instance of the superclass. This forms part of the structure of enhanced entity-relationship models and can be expressed as **"is a"** (or **isA**), as demonstrated in Figure 1. 

A subclass will inhert all relationships and attributes that applies to the superclass, without needing to be explicitly declared for the entity subclass. The reverse direction does not hold; relationships or attributes explicitly defined for subclass entities do not apply to the whole superclass. 

![Example ER Diagram](/assets/images/ifla_lrm/examples/superclass_subclass.svg)  
*Figure 1 – A superclass entity in relation to its subclass entities*

Constraints may operate between different entities. In general, other than those entities related by isA hierarchies, the entities declared in the model are **disjoint**. Disjoint entities can have no instance that is simultaneously an instance of more than one of these entities. A specific entity's disjointed associations are defined later in this page. 

## The Entity Hierarchy

All other entities in LRM are subclasses of **Res**, either directly or indirectly. Its eight direct subclasses are [**Work**](../entities/work.md), [**Expression**](../entities/expression.md), [**Manifestation**](../entities/manifestation.md), [**Item**](../entities/item.md), [**Agent**](../entities/agent.md), [**Nomen**](../entities/nomen.md), [**Place**](../entities/place.md), and [**Time-span**](../entities/time-span.md). Agent has two subclasses of its own: [**Person**](../entities/person.md) and [**Collective Agent**](../entities/collective_agent.md). See Figure 2 for how the entities relate. 

Since all entities fall under *Res*, the superclass provides a common starting point for describing and relating any object or concept within the bibliographic universe, regardless of its type. *Res* is considered "Top Level", while its subclasses are called "Second Level", and *Agent's* subclasses are "Third Level".

![The Res superclass](/assets/images/ifla_lrm/relationships/class_hierarchy.svg)  
*Figure 2 – The Res superclass and its subclasses*
