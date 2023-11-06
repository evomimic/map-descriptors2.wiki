All type descriptors are unified in a single **_TypeDescriptor_** EntryType. This makes the overall design simpler and clearer, reduces code bulk and streamlines the implementation.

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/d387364e-e834-4a71-9235-f0a84509ed5a)

In this approach, the _TypeDescriptor_ is represented via an enum, with variants for each type of descriptor. One of those variants is the _ValueTypeDescriptor_ which, itself, is an enum. By including the `header` in each descriptor type, they can each stand on their own, independently. This allows references to these descriptors to be specifically typed to take advantage of Rust type checking. 

## TypeHeader

All MAP Descriptors include a `TypeHeader`.  
* schema -- a reference to the Schema that owns this TypeDescriptor
* type_name -- specifies the type name of this descriptor. This field comprises the PrimaryKey for MAP Descriptors (within a Schema).
* label -- specifies the human-readable name for this type. 
* base_type -- the base_type determines how values for this descriptor will be stored
* description -- provides a human-readable description of the type
* version -- specifies the SemanticVersion of this instance of the MAP Descriptor
* is_dependent -- specifies whether instances of this type can be independently identified and stored


 