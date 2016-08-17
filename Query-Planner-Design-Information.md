Query Planner:

**Difference between the DataStore and SecondaryIndexDataStore**

Notional idea:

- I query the secondary index when I decide that it's more efficient to query the secondary index.  I need to apply additional constraints using the CQL Filter when the results are coming back.  I can do this as an iterator or client side. Most likely will do this as an iterator.
- I query the primary index when I decide that it's more efficient to query the primary index.  I need to apply additional constraints using the CQL Filter when the results are coming back.  I can do this as an iterator or client side. Most likely will do this as an iterator.

The above two statements require that queries that are optimized via query planner will always use the CQL Filter.  This means that:

- In order to keep with convention that Rich has created of converting CQL Filter queries into SpatialQuery, etc, when possible, I need to have some intelligence that decides not to send the CQL Filter when possible, and instead just adds a Spatial Query Filter to the results, in addition to the Secondary Index filter.

- Is there a SecondaryIndex Filter, like there's a CQL Filter Iterator and Spatial Query Filter Iterator?

- We need to abstract the CQL Filter concept into datastore somehow, or do a better mapping somehow, instead of it being in adapter-vector.  The query planner project might be a better place for this.

- We might need to move some of the code in adapter-vector related to selecting the best method (like BestMatch, etc, as well as code that converts CQL Filter to SpatialQuery) to the query planner project.

Details to work out:

* dataStore.query is going to be agnostic to the query planner. Thus, I need to be able to do the following things:
* Tell the query function what index to query
* Be able to handle straight query plan, where all results are returned
* Be able to handle a join query plan, where only record ids are returned, and an additional query is made to the DB
* TBD

**Additional Notes**
- I am concerned about the separation between SecondaryIndexDataStore and DataStore.  Likewise, I am concerned that there is a separation between all these types of stores anyway.  I mean, I know the reasoning is because the DataStatisticsDataStore and IndexDataStore are more for key/value retrieval, but I feel as though those concepts can be captured in a query plan concept now.  The query planner tells the data store how it's supposed to look for the data, whether that's via a scan, whether that's a random access, and whether it's a exact key/pair, and what to do with the data after it's done.  I feel as though there is a HUGE opportunity here to get rid of all these extra data store types, and instead make data store a bit more agnostic and to take a query plan as well as a result handler that tells it what to do with the results (in which case it might be to just re-query with additional records)...