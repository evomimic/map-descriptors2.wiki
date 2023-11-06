## MAP Holon Descriptors  

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/9de79736-29d3-4188-a698-50b76ffdbcaf)


HolonDescriptors include a [TypeHeader](https://github.com/evomimic/map-descriptors2/wiki/MAP-Descriptor-Namespaces-and-TypeHeader) that stores fields that are common to all MAP Descriptors. They also include a `property_descriptor_map` that specifies the set of properties provided by this Holon Type. See [PropertyDescriptorMap](https://github.com/evomimic/map-descriptors2/wiki/MAP-Property-Descriptors#property-descriptor-map-and-usages). 

Currently open enhancement requests will be adding _**Constraints**_ and _**Access Paths**_ (described below). In the future, an AffordanceMap will be added to specify the set of Affordances offered by this Holon type. 

### Constraints
Within a DHT, Holons are uniquely identified by their ActionHash. However, sometimes it is also useful to specify a property or properties whose value(s) uniquely identify holon instances. Defining such constraints allows the MAP Holons component to enforce those uniqueness constraints. They also offer optimized access paths for queries on collections of Holons. Each constraint specifies the (ordered) list of properties whose concatenated values comprise a unique key for this Holon type. 

### Access Paths

An _access path_ is somewhat analogous to an index in a traditional database. It provides a means to optimize the performance of certain queries that require sorted, paginated, and/or filtered results.   

Each offered access path is identified by a name and references a PropertyNameList. The PropertyNameList specifies a list of property_names defined for this HolonType that should be populated in the SmartLinks created for that access path. By including values for those properties in the SmartLink, the _MAP Query Engine_ can filter and sort SmartLinks without having to retrieve the "Holon" for each link.



