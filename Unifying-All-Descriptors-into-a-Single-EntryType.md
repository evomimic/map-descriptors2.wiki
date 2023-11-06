The current MAP Descriptors design includes separate EntryTypes for HolonDescriptors and ValueDescriptors. Continuing this trajectory would require scaffolding new EntryTypes for PropertyDescriptor, RelationshipDescriptor and DanceDescriptor. This is extra effort and extra code bulk. This seems the opportune time to re-consider unifying all descriptors into single EntryType. This document sketches some options and challenges.

# UML Diagrams for Unified EntryType Design

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/99adcfc9-7099-428a-9d78-b3e120f1d8c4)

In this approach, the _TypeDescriptor_ is represented via an enum, with variants for each type of descriptor. One of those variants is the ValueTypeDescriptor which, itself, is an enum. By including the `header` in each descriptor type, they can each stand on their own, independently. This allows references to these descriptors to be specifically typed to take advantage of Rust type checking.  

## Schema and References

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/40045616-72e0-45f3-90d5-c3ed7f4ede90)





## Discarded Design Option

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/3794f9c2-6340-4096-afb9-218bb38d1b3c)
