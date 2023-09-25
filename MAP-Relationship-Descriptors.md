## Relationship Descriptors

_RelationshipDescriptors_ describe bi-directional relationships between a `source_holon_type` and a `target_holon_type`. In general, relationships can be navigated in either direction (_from-source-to-target_ or _from-target-to-source_). However, navigation can be disallowed in one or the other direction (but not both). Note that since navigation is typically possible in either direction,  the choice of which Holon Type is designated "source" and which is "target" is rather arbitrary.

```
pub struct RelationshipDescriptor {
     header: TypeHeader, // the type_name property within the header serves as the name for the relationship
     source_holon_type: HolonReference, // reference to the Source Holon Type
     target_holon_type: HolonReference, // reference to the Target Holon Type
     forward_direction: RelationshipRole, // from-source-to-target
     inverse_direction: RelationshipRole, // from-target-to-source
}

```

### RelationshipRoles

A `RelationshipRole` describes one direction for a relationship. 

```
pub struct RelationshipRole { // describes one direction of its parent relationship
     role_name, // the name for this direction of the relationship
     navigation_is_allowed: bool // if true, navigation via this role is allowed
     min_to_cardinality: Integer, //
     max_to_cardinality: Integer,
     deletion_semantic: DeletionSemantic,
     to_data_type: ToDataType,
     offered_access_paths: Option<BTreeMap<String,AccessPathMap>>, // 
     affinity: Integer, // how strong is the affinity of the from_holon to the to_holon (affects embedding)

}

```

Each RelationshipRole is identified by a `role_name`.  RelationshipRole uses the terms _from_ and _to_. In the _forward_direction, _from_ refers to the relationship's `source_holon_type` and _to_ refers to the `target_holon_type`. In the inverse_direction, _from_ refers to the `target_holon_type` and _to_ refers to the `source_holon_type`.

Cardinality constraints are defined from the perspective of a single _from-holon_.   
* `min_to_cardinality` specifies a constraint on the minimum number of instances of the "to-holon" that are allowed for a single _from-holon_.
* `max_to_cardinality` specifies a constraint on the maximum number of instances of the "to-holon" that are allowed for a single _from-holon_.


A role's `deletion_semantic` specifies how to handle requests to delete (more precisely, mark as deleted) a from-holon. 

```

pub enum DeletionSemantic {
     Allow, // deleting from_holon has no impact on the to_holon(s)
     Block, // prevent deletion of from_holon if any to_holons are related
     Propagate, // if from_holon is deleted, then also delete any related to_holons
}

```

Those familiar with UML may be accustomed to using the terms, _Composition_, _Aggregation_, or _Association_ to describe relationship semantics. To avoid ambiguity about the semantics implied by these options, the semantics are spelled out more precisely in terms of cardinalities and deletion_semantic: 

- Composite, `min_to_cardinality` >0, `deletion_semantic` = Propagate
- Aggregation, `min_to_cardinality` >=0, `deletion_semantic` = Propagate | Block
- Association, `min_to_cardinality` >=0, `deletion_semantic` = Allow


// The result of navigating a role whose `max_to_cardinality` is greater than 1, is a collection. The roles to_data_type specifies what collection type should be used.

```
//pub enum ToDataType {
//     DirectReference, // only applies to relationships whose to_cardinality = 0 or 1
//     Set, // un-ordered, duplicates allowed
//     Map, // a.k.a., Dictionary, <Key,Value> pairs.
//     List, // a.k.a., a Vector or array
//     
//}

```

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
