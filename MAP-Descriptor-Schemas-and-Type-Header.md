
This page defines types that are common to multiple MAP Descriptor types: `TypeHeaders` and `HolonReferences` 

![image](https://github.com/evomimic/map-descriptors2/assets/17620758/c3f68825-edd5-4ee8-a4d7-4144f36175d2)

## Schemas

Schema as EntryType and as a container and namespace for MAP Descriptors will be added to the prototype. Initial goal is for prototype to include just one schema in just one HolonSpace. However, this HolonSpace will be distinct from the HolonSpace used to store instances of these descriptors. In other words, we will have a Metaspace and a HolonSpace as two distinct apps (with different DHT's). Thus, the reference a holon has to its descriptor will be an external reference. So this is sufficient to prove many aspects of HolonSpaces and external references.

Once the initial milestone has been reached, we can explore multiple schemas in one metaspace and multiple imetaspaces.

## TypeHeader

All MAP Descriptors include a `TypeHeader`.  
* name -- specifies the type name of this descriptor. This field comprises the PrimaryKey for MAP Descriptors (within a Schema).
* label -- specifies the human-readable name for this type. 
* base_type -- the base_type determines how values for this descriptor will be stored
* description -- provides a human-readable description of the type
* version -- specifies the SemanticVersion of this instance of the MAP Descriptor
* is_dependent -- specifies whether instances of this type can be independently identified and stored

## Holon References
The need to express references to another object arises in multiple guises within the MAP. For example, in Holon Relationships whose "to- cardinality" is [0..1] or [1], we just want to store the reference to the related holon. Another frequent example is each holon's reference to its `HolonDescriptor`. 

_**How should we represent such references?**_

### Requirements
1. _**Support local references**_ -- i.e., to holons that reside in the SAME DHT as the referring holon.
1. _**Support external references**_ -- to holons that reside in a DIFFERENT DHT as the referring holon. Note that the different DHT does NOT necessarily imply different DNA. 
1. _**Support direct relationship targets**_ -- in these cases the Holon Reference is stored within the Holon's Entry (not in a Link)
1. _**Support SmartLink relationship targets**_ (i.e., SmartLinks) -- in these cases the Holon Reference is stored within a SmartLink.
1. _**Support typed references**_ -- allow the expected type of the referenced holon to be specified to support (at least, run-time) type checking
1. _**Support OpenAPI-style type references**_ -- allow `AnyOf`, `OneOf` variants on expected types. For example, a PropertyDescriptor can be a `property_of` _AnyOf_(_HolonDescriptor_, _Composite ValueDescriptor_).
1. _**Support versioned references**_ -- where holons support semantic versioning, support the ability to update to new versions of holons per a _version_update_ policy.
1. _**Support foreign references**_ (FUTURE) -- to objects that reside in a different systems (i.e., outside the MAP). Note that the method for identifying such objects is specific to the foreign system being referenced. 


## Design Considerations

#### Use ActionHash for Local References
EntryHashes are not guaranteed to be unique.

#### hrl's 
In a [DM with Guillem](https://discord.com/channels/@me/1022595018239778947/1158723310515933204), he discussed the use of _Holon Resource Locators_ (hrl) to refer to objects in external DHT's. This concept was added to the [We app](https://github.com/lightningrodlabs/we/blob/1c7cdbd1bfcbe9d61949cff67d6d0f3d3a8d7a9d/ui/libs/we-applet/src/types.ts). Hrl's use a syntax similar to URL's: `hrl://DNAHASH/ANYDHTHASH`. In this design, ANYDHTHASH is the ActionHash or EntryHash of the external object and DNAHASH is the unique identifier for the DHT within which ANYDHTHASH can be resolved. In this design, hrl's are resolved on the client side via a [TypeScript service](https://github.com/lightningrodlabs/we/blob/1c7cdbd1bfcbe9d61949cff67d6d0f3d3a8d7a9d/ui/app/src/processes/hrl/locate-hrl.ts#L23). This assumes the client-side is maintaining a table of bindings to known DHT's -- i.e., the client-side is assuming the same responsibility for resolving hrl's that DNS plays when resolving URL's.

In the MAP, HolonReferences need to be resolvable on the server-side. Thus, the DNS-like service needs to be maintained in the server (i.e., in a Rust Coordinator Zome). Thus, _We-like_ hrl's are not directly applicable to the MAP.

#### Typed References

Since all independent objects are stored as holons in the MAP, the generic HolonReference type defined above can suffice to refer to _any_ type of object. This is very simple and flexible, but could lead to various kinds of errors. For example, when referring to a shared PropertyDescriptor via HolonReference, what if the type of the referenced holon is not PropertyDescriptor. These problems are similar to the issues encountered with dynamically typed vs. statically type programming languages. The advantage of statically types languages is that they can detect errors of this type at compile time vs. run-time. However, given the dynamic nature of the MAP, compile-time checking is not really an option. Run-time type checking for HolonReferences is the best we can do, but it seems desirable. 

This means we need access to the intended HolonType for a HolonReference whenever values are assigned to that reference. A naive approach would be to have each HolonReference be self-describing by including an indication of its intended type. However, this is problematic:
* it means every HolonReference, itself, needs to include a reference to the HolonDescriptor for its target type. This begs the question of how to represent the descriptor reference so as not to get caught in an infinite regress.
* it costs storage by requiring space for the descriptor-reference in EVERY instance of HolonReference. 

We avoid descriptor storage costs for ValueTypes by capturing the intended type of a property in its PropertyDescriptor -- i.e., at the descriptor-level instead of the instance-level. And it is important to note that HolonReferences always exist in some larger context, for example, as a _property_ of a Holon or as a way of representing a single-valued HolonRelationship. In the both cases, we have descriptors that could specify the intended type of the HolonReference. 


We_could_ define typed references and then check for type compatibility upon assignment by retrieving the referenced object and comparing its type, but this adds complexity and overhead to the updating transaction. A better option may be to defer such checking to validation functions. This approach favors the optimistic assumption that most of the time, the correct assignment happens.

Regardless of the timing and method of the type checking, the real question is whether the HolonReference should, itself, include a reference to the HolonDescriptor that describes the type of Holon being referenced. Doing so will give us freedom to experiment with different type-checking implementation strategies. Thus... for now, we will adopt the approach of referencing (via a HolonReference) the HolonDescriptor of the type expected by that reference.

#### Versioned References

`ActionHash` is the identity that corresponds to a specific version of an entry. What if new versions have been created? Might we want to update the reference to refer to a new version of this entry? Must this decision always be mediated by human intervention, or are there circumstances where we might want to automatically update the reference to a new version. This could specified via a version update policy. Note, however, that the version update policy shouldn't vary on an instance level, so repeatedly storing the policy doesn't make sense.

It may make sense to store the `OriginalActionHash` as part of the `HolonReference`, but (I believe) the `OriginalActionHash` can always be determined from the Record the ActionHash references, so no need to store that in the reference either.

Policies for governing version updates should be defined at the descriptor-level, not the instance-level. are likely to be a background task (their design is still pending), so there doesn't seem to be any requirement related to versioning that affects the current structure of HolonReferences.




## Proposed Solution

#### Use HolonProxy for External References

A `HolonProxy` is a local Holon (i.e., local to a DHT) that serves as a proxy for an external holon (i.e., a holon in a different DHT) or even a foreign object (FUTURE). This allows the details of how to identify the external holon and/or foreign object to be abstracted into different `HolonProxy` types. 
This allows all HolonReferences to be represented as a single ActionHash. For local holons, this is the `ActionHash` of the local holon itself. For external holons, this is the `ActionHash` of the `HolonProxy`. 

TODO: determine how to deal with HolonProxies in SmartLinks. Link addresses for source and target can only be simple ActionHashes. The ActionHash of the HolonProxy could be used, but this means an additional retrieval on each de-reference. 

The dht_id is used to identify the specific DHT within which the `ActionHash` can be resolved. TBD: Is `DnaHash` a valid way of identifying the DHT? This depends upon DnaHash being different for each DHT, even if they are clones. 
Adopt the _Holochain Resource Locator_ (hrl) style of expressing foreign references: `hrl://DNAHASH/ANYDHTHASH`
where,
     `DNAHASH` is the identifier for the DHT within which ANYDHTHASH can be resolved,
     `ANYDHTHASH` is the ActionHash within that DHT for the desired object.

```


pub type HolonId: ActionHash;
pub type DescriptorId: HolonReference; // where type of Holon referenced must be a MAP Descriptor

pub enum HolonReference {
     Local(LocalReference),
     Proxy(HolonProxy),    
}

pub struct LocalHolonReference {
     id: HolonId,
     descriptor: DescriptorId, // specifying the type of Holon being referenced
}

pub struct HolonProxy {
     space_id: HolonSpaceId, // local identifier for an external HolonSpace     
     id : HolonId, // unique identifier for the Holon within that HolonSpace
     descriptor: DescriptorId, // identifier
}

pub struct HolonProxy {
     
}
```

To resolve external references, the Holons zome will maintain a mapping service (analogous to DNS for URL's) that resolves 

```
pub struct HolonSpace {
     local_id: HolonId, 
     
}


```

## Namespaces
Eventually, MAP will support the concept of both internal (to the MAP) and external Namespaces as a way of supporting open-ended schema definition.

The type_names must be unique within a Namespace.

MAP Descriptors will be organized into _Namespaces_ (a.k.a., Schemas) and _Metaspaces_. A Metaspace is an Agent Space that consists of 1 or more Schemas and includes 1..n agents as collaborators within that Agent Space. Support for Agent Spaces (and therefore Metaspaces) will be delivered in a future release.
