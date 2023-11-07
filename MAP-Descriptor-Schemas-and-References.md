
This page defines the Schema EntryType as well as common ways to reference descriptors and schemas. 

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/d3603ab9-307c-4708-9e41-a5d001e238af)

## Schema

Schema as an EntryType, as a container and namespace for _MAP Descriptors_ will be added to the prototype. Our initial goal is for the prototype to include just one schema in one HolonSpace. This HolonSpace will be distinct from the HolonSpace used to store instances of these descriptors. In other words, we will have a Metaspace and a HolonSpace as two distinct apps (with different DHT's). Thus, the reference a holon has to its descriptor will be an external reference. This is sufficient to prove many aspects of HolonSpaces and external references.

Once the initial milestone has been reached, we can explore multiple _schemas_ in one _metaspace_ and multiple _metaspaces_.

The set of descriptors in a _Schema_ is represented as a BTreeMap, with the _type_name_ of the TypeDescriptor as the key. This allows quick lookup by name.

## DescriptorReference

This is a rename from HolonReference aimed to bring MAP Descriptors into closer alignment with the MAP Holons design, but not conflicting with its naming. Initially, only _LocalDescriptorReferences_ will be implemented, but the design is easily extensible to include external references once HolonSpaces have been implemented in the Holons Zome. In addition to the `id` (`DescriptorId` is a type alias for `ActionHash`), the _LocalDescriptorReference_ allows the referenced TypeDescriptor to be cached. This offers somewhat comparable behavior to what we had initially implemented for _dedicated descriptors_, but without the added complexity.

NOTE: Only "shared" ValueDescriptors will be supported in the proposed design.

## SchemaReference

The Schema EntryType has a multi-valued link from _Schema_ to _TypeDescriptor_ to represent the `descriptors` relationship and from _TypeDescriptor to Schema_ for the `schema` relationship.




