# MAP Descriptor Namespaces and TypeHeader

All MAP Descriptors include a `TypeHeader`.

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/391a0a53-47df-441a-af3a-97cde45dd539)

The TypeHeader defines the fields that are common to all TypeDescriptors.

Eventually, MAP will support the concept of both internal (to the MAP) and external Namespaces as a way of supporting open-ended schema definition.

The type_names must be unique within a Namespace.

MAP Descriptors will be organized into _Namespaces_ (a.k.a., Schemas) and _Metaspaces_. A Metaspace is an Agent Space that consists of 1 or more Schemas and includes 1..n agents as collaborators within that Agent Space. Support for Agent Spaces (and therefore Metaspaces) will be delivered in a future release.
