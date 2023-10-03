# MAP Holon Descriptors  


## HolonDescriptors

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/c7de0e72-bebd-49d6-afcf-068d920bb858)

HolonDescriptors include a [TypeHeader](https://github.com/evomimic/map-descriptors2/wiki/MAP-Descriptor-Namespaces-and-TypeHeader) that stores fields that are common to all MAP Descriptors. They also include a PropertyDescriptorMap that specifies the set of properties provided by this Holon Type. See [PropertyDescriptorMap](https://github.com/evomimic/map-descriptors2/wiki/MAP-Property-Descriptors#property-descriptor-map-and-usages)


### Access Paths

An _access path_ is somewhat analogous to an index in a traditional database. It provides a means to optimize the performance of certain queries that require sorted, paginated, and/or filtered results.   
```
pub struct AccessPathMap {
    path_specs: BTreeMap<String, BTreeMap<String,AccessPathSpec>>, // the access_path_name is the Key for this map
    
}

pub struct AccessPathSpec {
    property_name_list: Vec<String>,
}

```  

Each access path is identified by a unique name. This name is used as the Key in the AccessPathMap for a role. The access_path_name must be unique within that role.

Each `AccessPathSpec` specifies a list of property_names defined on the to-holon-type that should be populated in the SmartLinks created for that access path. By including values for those properties in the SmartLink, the _MAP Query Engine_ can filter and sort SmartLinks without having to retrieve the "to-holon" for each link.



NOTE: we probably want to update the definition of HolonReference to include a HolonType property. This will allow (run-time) type-checking. For example, requests to add a Holon as the target for a HolonReference can check that the type of the Holon matches the intended target type specified in the HolonReference.

