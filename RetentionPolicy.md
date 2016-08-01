## KB Data Retention Policy ##

### Overview ###
The purpose of the KB retention policy is to remove old data from the database that is considered to be of low importance/value. A STIX object's importance depends on: 
1. the number of other objects that reference it, referred to as __*back-links*__
2. the number of occurrences of objects that contain that same data (or rather, have the same computed hash), referred to as the __*sightings count*__

Only STIX objects that originate from external namespaces are considered candidates for deletion.

### Configurable Parameters ###
The purge algorithm can be tuned as follows:
* __*Maximum age:*__ Measured in months, STIX objects that are older than this may be considered for deletion.
    * Minimum value: 1
    * Default value: 36
* __*Minimum sightings:*__ STIX objects with less than this number of sightings may be considered for deletion. Note that the very existence of a STIX object means its sightings count is at least 1. Subtracting 1 from an object's sightings count yields the number of additional sightings, hence why the minimum sightings count is 2.
    * Minimum value: 2
    * Default value: 2
* __*Minimum back-links:*__ For a given STIX object, this parameter equates to the number of other unique objects that have a direct parent relationship. 
    * Minimum value: 1
    * Default value: 1
* __*Time:*__ The time at which the daily purge will run
    * Default value: 00:00
* __*Retention Policy:*__ Configure whether the automatic daily purge is enabled.
    * Default value: Disabled

### Technical Details ###
The deletion of an item depends on its age, its sightings count and its number of back-links. An item will be __*deleted*__ if it violates __*all*__ of the following criteria:
* Namespace is external
* Age > Maximum age
* Sightings &lt; Minimum sightings
* Back-links &lt; Minimum back-links

Interpreted from the perspective of items that will be kept, the following statement is also equivalent:
Items will be __*kept*__ if they satisfy __*any*__ of the following:
* Namespace is internal
* Age is &lt; Maximum age
* Sightings >= Minimum sightings
* Back-links >= Minimum back-links

#### External objects ####
Edge stores the namespace for a STIX object in the ``stix`` collection, in the ``data.idns`` sub-key. The local namespace value for the Edge installation can be obtained programmatically from the ``edge`` python module, in the variable ``LOCAL_NAMESPACE``.

#### Calculating age ####
All STIX objects in the MongoDB ``stix`` collection have a ``created_on`` field, however this does not reflect any updates that may have occurred since. Edge stores data for subsequent revisions in sub-documents named ``data_<epoch>``, and maintains an array of version epochs (``data.versions``) and also the latest revision epoch (``cv``). 
Initially the ``stix`` collection is queried on its ``created_on`` field, which is indexed, followed by the ``cv`` field to ensure that recently updated objects are not culled.

#### Calculating sightings count ####
For every STIX object stored in the ``stix`` collection, Edge calculates a ``data.hash`` sub-key, which stores a hash of the values of interest for the object. Furthermore, some objects may also contain a ``data.api.sighting_count`` value (Edge does not populate this for internally created data, it is normally found on external data). From this, the sightings count for a given ``stix_object`` is calculated as follows:
```python
_hash = stix_object['data']['hash']
total_sightings = 0
for obj in stix.find({'data.hash': _hash}):
    # Default to 1 if no 'sighting_count' value
    total_sightings += obj['data']['api'].get('sighting_count', 1)
```

#### Calculating back-links ####
For each STIX object stored in the ``stix`` collection, Edge populates a ``data.edges`` sub-document which lists the IDs of immediate child objects. A ``celery`` job (``cache_backlinks``) is scheduled by Edge to run every 15 seconds and maintain a second collection, ``stix_backlinks``, which maintains the reverse of this relationship i.e. for each STIX object a sub-document (``value``) of parent IDs and object types.
The number of back-links for a particular object can be calculated by computing the length of the ``value`` sub-document in the ``stix_backlinks`` collection, with the added caveat that back-links that are STIX Packages are not counted. Packages are simply containers for transporting other STIX objects and hold no value. 

### Important Considerations ###

#### Proper removal of STIX objects ####
In order to delete an object from Edge, it must be removed from the ``stix`` collection, and also the ``stix_backlinks`` collection. Furthermore, each of the object's immediate children (``data.edges``) must be inspected to see if they have a record in ``stix_backlinks``. If so, ``value[<deleted id>]`` must be deleted for each child object in ``stix_backlinks``. Note that removing records from the ``value`` sub-document could render it empty afterwards, in which case, the removal process will delete the entire record from ``stix_backlinks`` (the before/after images below probably describe this much better!)
This retrospective modification of ``stix_backlinks`` is required because the ``cache_backlinks`` celery task only processes newly created STIX objects. If expired back-links are not pruned, there is a risk that some items are never deleted because they will always identify (incorrectly) as having back-links.

```javascript
// ID to be deleted: 'delete:me-12345'
// 1. Get children (edges) of 'delete:me-12345'
```
```json
{
    "_id": "delete:me-12345",
    "data": {
        "edges": [
            "child:one-123",
            "child:two-xyz"
        ]
    }
}
```
```javascript
// 2. Remove 'delete:me-12345' from the 'stix' and 'stix_backlinks' collections

// 3. For each child object identified earlier, remove any references to 'delete:me-12345' 
//    from 'stix_backlinks'
//    Before:
```
```json
{
    "_id": "child:one-123",
    "value": {
        "edge:Package-abc": "pkg",
        "some:Indicator-123": "ind",
        "delete:me-12345": "ind"
    }
},
{
    "_id": "child:two-xyz",
    "value": {
        "delete:me-12345": "ind"
    }
}
```
```javascript
//    After:
```
```json
{
    "_id": "child:one-123",
    "value": {
        "edge:Package-abc": "pkg",
        "some:Indicator-123": "ind"
    }
},
{
    "_id": "child:two-xyz",
    "value": {
    }
}
```
```javascript
// 4. If any objects in 'stix_backlinks' have an empty 'value' sub-document, delete the record
// In this case, we delete {'_id': 'child:two-xyz'} from 'stix_backlinks'
```

#### Observable Compositions ####
It is convenient to think of a STIX Indicator's associated Observables to be its immediate children, in fact this is not the case. The Observables are immediate children of an Observable Composition, which itself is an immediate child of the Indicator. Deletion of an Observable Composition removes the relationship between an Indicator and its Observables which is undesirable, especially if the Indicator and its Observables are not candidates for deletion, and may inadvertently orphan the Indicator's Observables. Observable Compositions are created only as a container for an Indicator's Observables, thus they have at most 1 back-link. This could be misleading if one or more of an Indicator's Observables had more than one back-link; it is reasonable to assume that in this case the relationship between Indicator and Observable would remain intact.

For the purposes of the purge algorithm, Observable Compositions are not subject to the conditions on minimum sightings/back-links (in effect, this treats Observables as if they are immediate children of Indicators). After the initial purge of items that satisfy the sightings/back-links criteria, any __*orphaned*__ Observable Compositions that remain in the database are deleted.

#### STIX Packages ####
STIX Packages are merely containers for STIX objects that are transported via TAXII, and hold no useful information. Although unlikely, there is the possibility that Packages with an internal namespace, that contain external objects, are ingested into the KnowledgeBase. As a result, the external objects would maintain a back-link to the internal Package and hence would never be candidates for deletion. To overcome this, all Packages that are older than the maximum age become candidates for deletion (namespace/sightings/back-links are ignored in this case).