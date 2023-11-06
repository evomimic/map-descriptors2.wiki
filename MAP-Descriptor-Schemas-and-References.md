
This page defines the Schema EntryType as well as common ways to reference descriptors and schemas. 

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/3d41f03a-b772-4344-bd23-90f99bc3fdce)

## Schema

Schema as EntryType and as a container and namespace for MAP Descriptors will be added to the prototype. Initial goal is for the prototype to include just one schema in just one HolonSpace. However, this HolonSpace will be distinct from the HolonSpace used to store instances of these descriptors. In other words, we will have a Metaspace and a HolonSpace as two distinct apps (with different DHT's). Thus, the reference a holon has to its descriptor will be an external reference. This is sufficient to prove many aspects of HolonSpaces and external references.

Once the initial milestone has been reached, we can explore multiple schemas in one metaspace and multiple imetaspaces.

## DescriptorReference

## SchemaReference


## TypeHeader

All MAP Descriptors include a `TypeHeader`.  
* name -- specifies the type name of this descriptor. This field comprises the PrimaryKey for MAP Descriptors (within a Schema).
* label -- specifies the human-readable name for this type. 
* base_type -- the base_type determines how values for this descriptor will be stored
* description -- provides a human-readable description of the type
* version -- specifies the SemanticVersion of this instance of the MAP Descriptor
* is_dependent -- specifies whether instances of this type can be independently identified and stored


