# MAP Value and Property Descriptors 

MAP Value Descriptors allow descriptions to be defined for various types of values. Values cannot exist independently of some containing Holon. The proof of concept starts with a modest set of value types, but adding new value types should be fairly straightforward. 

## Data Model

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/af87f7db-7ee4-4770-b7b4-031a1d52ef8c)


### Property Descriptor Map and Usages

While `ValueDescriptors` define the characteristics of a value type, PropertyDescriptors define usages of those value types by holon types. As an example, imagine a ValueDescriptor that defines an _**Age**_ value type whose BaseType is Integer, with min_value of 0 and max_value of 120, say. A Person holon may have _current_age_ and _retirement_age_ properties. Each of those properties references _Age_ as its value_type. The PropertyDescriptor's header specifies the name, label and description for that property type. The value_type relationship specifies the ValueType for instances of that Property. 

### Dedicated vs. Shared Value Types
Earlier in the prototype (see [Shared or Dedicated Property Descriptors](https://github.com/evomimic/map-proto1/wiki/Shared-or-Dedicated-Property-Descriptors) we explored the concept of dedicated value types (which, at that time were rather confusingly called PropertyTypes). At that time, we implemented support for both. However, support for Dedicated PropertyTypes is being dropped for now until we understand the requirements better. Suppose we wanted to restrict retirement_age to  minimum value of, say, 30. This could be done by defining a new value type: _RetirementAge_ OR by allowing a property to override the min/max values of its value type. 






