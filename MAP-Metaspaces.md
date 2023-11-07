The open ended nature of the MAP means that different groups can have different conceptions of how to define and structure MAP information. Eventually (post-L1), a MAP _Metaspace_ will be an _**AgentSpace**_ that is devoted to managing _MAP Descriptors_. 

In the L0 prototype, each MAP _**Metaspace**_ will be represented as a [HolonSpace](https://github.com/evomimic/map-holons/wiki/Map-Holon-Spaces). It is a distinct DHT that offers a _set of Schemas_ each containing _MAP Descriptors_.

Initially, the prototype will just include a single _Metaspace_.

A stretch goal for the prototype is to allow the elements of a Metaspace (e.g., its HolonDescriptors, RelationshipDescriptors, PropertyDescriptors, etc.) to reference Schema elements (e.g., ValueTypes, HolonTypes) defined in a different Metaspace. In other words, a MAP schema element can contain references to other _local_ or _external_ schema elements.