# MAP Value and Property Descriptors 

MAP Value Descriptors allow descriptions to be defined for various types of values.Values cannot exist independently of some containing Holon. The proof of concept starts with a modest set of value types, but adding new value types should be fairly straightforward. 

## Value Descriptors Data Model

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/1298f2de-dca3-4c82-a805-cdb908044a6b)


`ValueDescriptors` have the standard `TypeHeaders` shared by all MAP Descriptors. The `ValueType` enum specifies the subset of BaseTypes that are considered ValueTypes.

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/92cd5a21-c28c-4dd3-934c-0cef39ade108)

The `ValueDescriptorDetails` enum allows different metadata to be defined for each value type. For example, String `ValueDescriptors` can have a minimum and maximum length. Integers can have minimum and maximum values.  The variants in ValueDescriptorDetails should match the variants defined in the ValueType enum.  

### Property Descriptor Map and Usages

While `ValueDescriptors` define the characteristics of a value type, PropertyDescriptors define properties (of HolonTypes or Composites) that reference those value types. rMap` allows a set of named properties based on those value types to be defined. The PropertyDescriptorMap maps _property names_ to `PropertyDescriptorUsages`. The PropertyDescriptorUsage allows additional characteristics of the property to be defined. This is best explained by an example. Imagine a PropertyDescriptor defined an _**Age**_ property type. A Person may have _current_age_ and _retirement_age_ properties. Each of those properties constitutes a _usage_ of the _Age_ property type. The PropertyDescriptorUsage allows additional characteristics to be defined for a property. This could include, for example, a description of what _current_age_ means and what _retirement_age_ means. The PropertyDescriptorUsage could also define a human-readable label for that property that could be displayed as part of the human experience.


The UML diagram shown above depicts two two capabilities introduced in a recent cycle in our Proof of Concept prototyping efforts:
1. _Composite_ value types and 
1. the ability to support BOTH _Shared_ and _Dedicated_ _PropertyTypes_.

Each is described below.

### Composite PropertyDescriptors

Composite PropertyDescriptors can, themselves, have properties. Thus, Composite PropertyDescriptors allow nested structures to be defined. 

### Shared or Dedicated Property Descriptors
It makes sense for at least some, but certainly not all, property type descriptors to be shared across holon types. Independent descriptors need to be independently identifiable and stored. However, to avoid the need for client to make multiple requests to build a complete set of `descriptors` for a HolonDescriptor, the server should always return complete descriptors. The current prototype supports both _**dedicated**_ (i.e., owned by a single HolonDescriptor) and **_shared_** (i.e., separately stored and referenced from multiple HolonDescriptor properties). The HolonDescriptor returned to the client (i.e., the HolonDescriptor DTO) should always contain fully populated property type descriptors -- even if some are shared (and therefore stored independently). 

This means that retrieval of shared property type descriptors needs to be performed on the server side. There is design freedom with respect to when this retrieval happens. Since retrieval of property type descriptors is expected to be far more frequent than updates, it makes sense to cache shared descriptors in the HolonDescriptors that reference them. Propagation of updates can then happen as a background process when/if descriptors are changed. However, this adds substantial complexity -- much of which can be abstracted into a shared publish/subscribe infrastructure. But we don't have that infrastructure currently.

For now, the prototype does not support updates to new versions of shared PropertyDescriptors. However, it should be transparent whether a property_descriptor is shared or dedicated. 

## Upcoming Simplifications  
The design of Composite PropertyTypes and (partial) support for both Shared and Dedicated PropertyDescriptors were introduced prior to the design of MAP RelationshipDescriptors and the MAP Holons components. The learnings from having implemented Composite PropertyDescriptors, and shared and dedicated PropertyDescriptors, coupled with some insights gained during the design of MAP RelationshipDescriptors and the MAP Holons component offer promising avenues for simplification. A re-factored design of MAP Descriptors is planned to take advantage of these opportunities. 
