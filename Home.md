# MAP Descriptors

This component of the MAP defines the meta-schema for all of the information that is stored in the MAP. 

## MAP Prototype Architecture

The MAP Descriptors component is outlined in RED in the following diagram.
  
![image](https://github.com/evomimic/map-descriptors2/assets/17620758/a0ec6294-6660-431e-8c85-4a7a70d8df54)



MAP Descriptors provides the following descriptor types:  
* [MAP Namespaces and TypeHeader](#namespaces-and-typeheader)
* [MAP Holon Descriptors](https://github.com/evomimic/map-descriptors2/wiki/MAP-Holon-Descriptors)
* [MAP Property Descriptors](https://github.com/evomimic/map-descriptors2/wiki/MAP-Property-Descriptors)
* [MAP Relationship Descriptors](https://github.com/evomimic/map-descriptors2/wiki/MAP-Relationship-Descriptors)
* [MAP Affordance Descriptors](https://github.com/evomimic/map-descriptors2/wiki/MAP-Affordance-Descriptors)

## Namespaces and TypeHeader

All MAP Descriptors include a `TypeHeader`.

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/391a0a53-47df-441a-af3a-97cde45dd539)

The TypeHeader defines some common fields for all TypeDescriptors

Eventually, MAP will support the concept of both internal (to the MAP) and external Namespaces as a way of supporting open-ended schema definition.

The type_names must be unique within a Namespace.

MAP Descriptors will be organized into _Namespaces_ (a.k.a., Schemas) and _Metaspaces_. A Metaspace is an Agent Space that consists of 1 or more Schemas and includes 1..n agents as collaborators within that Agent Space. Support for Agent Spaces (and therefore Metaspaces) will be delivered in a future release.


