## MAP Holon Descriptors  

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/cfbe5641-03d6-4b2c-bd02-6d1f98925907)

HolonDescriptors include a [TypeHeader](https://github.com/evomimic/map-descriptors2/wiki/MAP-Descriptor-Namespaces-and-TypeHeader) that stores fields that are common to all MAP Descriptors. They also include a PropertyDescriptorMap that specifies the set of properties provided by this Holon Type. See [PropertyDescriptorMap](https://github.com/evomimic/map-descriptors2/wiki/MAP-Property-Descriptors#property-descriptor-map-and-usages)


### Access Paths

An _access path_ is somewhat analogous to an index in a traditional database. It provides a means to optimize the performance of certain queries that require sorted, paginated, and/or filtered results.   


Each offered access path is identified by a name and references a PropertyNameList. The PropertyNameList specifies a list of property_names defined for this HolonType that should be populated in the SmartLinks created for that access path. By including values for those properties in the SmartLink, the _MAP Query Engine_ can filter and sort SmartLinks without having to retrieve the "Holon" for each link.



