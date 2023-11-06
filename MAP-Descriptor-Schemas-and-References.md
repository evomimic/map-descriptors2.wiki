
This page defines the Schema EntryType as well as common ways to reference descriptors and schemas. 

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/3d41f03a-b772-4344-bd23-90f99bc3fdce)

## Schema

Schema as EntryType and as a container and namespace for MAP Descriptors will be added to the prototype. Initial goal is for the prototype to include just one schema in just one HolonSpace. However, this HolonSpace will be distinct from the HolonSpace used to store instances of these descriptors. In other words, we will have a Metaspace and a HolonSpace as two distinct apps (with different DHT's). Thus, the reference a holon has to its descriptor will be an external reference. This is sufficient to prove many aspects of HolonSpaces and external references.

Once the initial milestone has been reached, we can explore multiple schemas in one metaspace and multiple imetaspaces.

The set of descriptors in a Schema is represented as a BTreeMap, with the type_name of the TypeDescriptor as the key. This allows quick lookup by name.

## DescriptorReference

This is a rename from HolonReference and to bring it into closer alignment with the MAP Holons design, but not conflicting with its naming. Initially, only LocalDescriptorReferences will be implemented, but the design is easily extensible for external references once HolonSpaces have been implemented in the Holons Zome. In addition to the id (DescriptorId is a type alias for Actionhash), the LocalDescriptorReference allows the referenced TypeDescriptor to be cached. This offers somewhat comparable behavior to what we had initially implemented for Dedicated descriptors, but without the added complexity.

NOTE: Only "shared" ValueDescriptors will be supported in the proposed design.

## SchemaReference

The Schema EntryType has a multi-valued link from Schema to TypeDescriptor




