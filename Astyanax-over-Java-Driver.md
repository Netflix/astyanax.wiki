Highly recommended readings

* [Astyanax blog post in Dec 2013](http://techblog.netflix.com/2013/12/astyanax-update.html) - This describes what the integration between Astyanax and Java-Driver is all about.
* [Schema in Cassandra 1.1](http://www.datastax.com/dev/blog/schema-in-cassandra-1-1) - decent intro to schema basics, dynamic columns, clustering keys etc
* [What's new in CQL3](http://www.datastax.com/dev/blog/whats-new-in-cql-3-0) - info on how CQL3 deals with composite keys
* [CQL3 for cassandra experts](http://www.datastax.com/dev/blog/cql3-for-cassandra-experts) - info on how rows are structured at the storage level and how rows and columns are transposed to CQL3 rows. 
* [Thrift to CQL3](http://www.datastax.com/dev/blog/thrift-to-cql3) - another guide on how to use dynamic columns


## Note - this is a BETA release only
_Java-Driver does some of the heavy lifting like load balancing and connection pooling and also provides some neat features such as cursor support and async requests. But note that thrift and CQL3 have several differences._
 
_Building and supporting a unified API that straddles both drivers (thrift and Java Driver) is challenging and sometimes not feasible. Hence please review your use case to see if it is supported by this driver._ 

_We have listed the caveats below along with several examples with the different types of schemas that are supported by the implementation._

## How to select the right lib release version. 
There are 2 main code branches and release versions for Astyanax. 

## Start with setting up your keyspace context

## Cache the column family definition with your ColumnFamily object

## Reads / Queries - how to use PreparedStatements for better performance

## Writes / Mutations - how to use PreparedStatements for better performance

## Examples

### Simple ColumnFamily definition

### ColumnFamily with composite columns 

### Regular flat table style ColumnFamily 