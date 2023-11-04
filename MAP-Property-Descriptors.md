# MAP Value and Property Descriptors 

MAP Value Descriptors allow descriptions to be defined for various types of values.Values cannot exist independently of some containing Holon. The proof of concept starts with a modest set of value types, but adding new value types should be fairly straightforward. 

## Data Model

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/1ed6b6e8-21ae-4986-bbee-c21c05c13882)

`ValueDescriptors` have the standard `TypeHeaders` shared by all MAP Descriptors. The `ValueType` enum specifies the subset of BaseTypes that are considered ValueTypes.

The `ValueDescriptorDetails` enum allows different metadata to be defined for each value type. For example, String `ValueDescriptors` can have a minimum and maximum length. Integers can have minimum and maximum values.  The variants in `ValueDescriptorDetails` should match the variants defined in the `ValueType` enum. 

_**Composite**_ ValueDescriptors can, themselves, have properties. Thus, Composite ValueDescriptors allow nested structures to be defined. 


The _**EnumDescriptor**_ is used to specify the metadata for MAP Enum value types. The variant list contains the list of variants for this Enum. Each variant has a name, a human-readable label, a human-readable description and, optionally, a variant_value. The value of an instance of an Enum depends upon which EnumVariant is selected. If the selected variant's variant_value is defined (i.e., it has Some ValueType), then the actual value for that variant is an instance of that ValueType. Otherwise, the actual value of the variant its variant_name String. 

### Property Descriptor Map and Usages

While `ValueDescriptors` define the characteristics of a value type, PropertyDescriptors define usages of those value types by holon types. As an example, imagine a ValueDescriptor that defines an _**Age**_ value type whose BaseType is Integer, with min_value of 0 and max_value of 120, say. A Person holon may have _current_age_ and _retirement_age_ properties. Each of those properties references _Age_ as its value_type. The PropertyDescriptor's header specifies the name, label and description for that property type. The value_type relationship specifies the ValueType for instances of that Property. 

### Dedicated vs. Shared Value Types
Earlier in the prototype (see [Shared or Dedicated Property Descriptors](https://github.com/evomimic/map-proto1/wiki/Shared-or-Dedicated-Property-Descriptors) we explored the concept of dedicated value types (which, at that time were rather confusingly called PropertyTypes). At that time, we implemented support for both. However, support for Dedicated PropertyTypes is being dropped for now until we understand the requirements better. Suppose we wanted to restrict retirement_age to  minimum value of, say, 30. This could be done by defining a new value type: _RetirementAge_ OR by allowing a property to override the min/max values of its value type. 






