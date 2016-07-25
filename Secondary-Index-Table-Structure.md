# Supported Query Predicates

GeoWave will provide the ability to configure secondary indices at the attribute level to support the following types of CQL query predicates:
* **exact match** of text, numeric, or date/time attributes
* **comparison operations** for numeric attributes (`>`,`<`,`>=`,`<=`)
* **comparison operations** for temporal attributes (`before`,`after`)
* **range operations** for numeric (`between`) and temporal (`during`) attributes

# Supported Secondary Index Types

GeoWave will support three secondary index types (each configurable per indexed attribute):
* **Join** - an inverted index that requires a secondary lookup against the primary index
* **Partial** - stores a user-defined subset of attribute values to avoid a secondary lookup against the primary index when those are the only attributes being requested
* **Full** - stores all attributes for a feature to avoid the need for a secondary lookup against the primary index

# Tradeoffs

There are various tradeoffs to consider when deciding which type of secondary index to use.  For example, a **Join** index requires the least space and will also have less impact on ingest performance, however queries are not optimized to the fullest extent due to the required secondary lookup.  A **Full** index requires the most space and will also have the largest impact on ingest performance, however queries that choose a full index (via the QueryPlanner) will be fully optimized due to the avoidance of a secondary lookup.  A **Partial** index can provide an attractive middle ground when a subset of attributes is known in advance for all queries.

# Proposed Table Structure

Separate tables will exist for text, numeric, and temporal attributes.  Below is the proposed secondary index structure for each index type.  `+` denotes a composite value containing each of the listed elements.  The example below assumes a feature type with 5 total attributes, and the partial index assumes 3 of those 5 have been marked for indexing (`field1`, `field2`, `field3`)

## Join

| **Row ID** | **Column Family** | **Column Qualifier** | **Visibility** | **Value** |
|-------------------|-----------------------------|-----------------------------------|----------------------|-----------------------|
| indexed attribute | adapter ID + indexed attribute field ID | primary index id + primary row ID | indexed attribute visibility | (empty) |

## Partial

| **Row ID** | **Column Family** | **Column Qualifier** | **Visibility** | **Value** |
|-------------------|-----------------------------|-----------------------------------|----------------------|-----------------------|
| indexed attribute | adapter ID + indexed attribute field ID | field1 ID + data ID | attribute visibility | field1 value |
| indexed attribute | adapter ID + indexed attribute field ID | field2 ID + data ID | attribute visibility | field2 value |
| indexed attribute | adapter ID + indexed attribute field ID | field3 ID + data ID | attribute visibility | field3 value |

## Full

| **Row ID** | **Column Family** | **Column Qualifier** | **Visibility** | **Value** |
|-------------------|-----------------------------|-----------------------------------|----------------------|-----------------------|
| indexed attribute | adapter ID + indexed attribute field ID | field1 ID + data ID | attribute visibility | field1 value |
| indexed attribute | adapter ID + indexed attribute field ID | field2 ID + data ID | attribute visibility | field2 value |
| indexed attribute | adapter ID + indexed attribute field ID | field3 ID + data ID | attribute visibility | field3 value |
| indexed attribute | adapter ID + indexed attribute field ID | field4 ID + data ID | attribute visibility | field5 value |
| indexed attribute | adapter ID + indexed attribute field ID | field5 ID + data ID | attribute visibility | field4 value |

# Justification

This structure should allow a client to:

1. determine which table to scan based on the attribute type (text, numeric, temporal)
2. build the scan range(s) from the query predicates
3. filter the fetched columns by the particular attribute specified in the query predicate  

The combination of ID+CF+CQ+VIS will be unique (a flaw in the [previous design](https://github.com/dcy2003/geowave/wiki/Secondary-Indexing)?) which should support updates via the versioning iterator.