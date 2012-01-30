h2. Inserting data into Cassandra

Data is modified can be modified as a single column mutation or a batch of column mutations.

```java
keyspace.prepareColumnMutation(CF_STANDARD1, rowKey, "Column1")
    .putValue("1234", null)
    .execute();
```

```java
MutationBatch m = keyspace.prepareMutationBatch();

long rowKey = 1234;

// Setting columns in a standard column
m.withRow(CF_STANDARD1, rowKey)
    .putColumn("Column1", "X", null)
    .putColumn("Column2", "X", null);

m.withRow(CF_STANDARD1, rowKey2)
    .putColumn("Colum1", "Y", null);

try {
    OperationResult<Void> result = m.execute();
} catch (ConnectionException e) {
    LOG.error(e);
}
```

The last argument to putColumn is the TTL.  TTL is in seconds and is set on a per column basis. The cassandra cluster will automatically delete records after their TTL has expired without the need for any batch cleanup jobs.  Setting TTL to null means there is no TTL.

Note: It is not currently possible to set a TTL on counter columns.

h2. Deleting data from Cassandra

```java
MutationBatch m = keyspace.prepareMutationBatch();

// Deleting a standard column
m.withRow(CF_STANDARD1, rowKey)
    .deleteColum("Column1”);

// Deleting an entire row
m.withRow(CF_STANDARD1, rowKey2)
    .delete();

try {
    OperationResult<Void> result = m.execute();
} catch (ConnectionException e) {
      LOG.error(e);
}
```

h2. Query a single column

```java
Column<String> result = keyspace.prepareQuery(CF_STANDARD1)
    .getKey(rowKey)
    .getColumn("Column1")
    .execute().getResult();
String value = result.getStringValue();
```

h2. Query an entire row
```java
ColumnList<String> result = keyspace.prepareQuery(CF_STANDARD1)
    .getKey(rowKey)
    .execute().getResult();
if (!result.isEmpty()) {
   ...
}
```

h2. Retry policy

Astyanax distinguishes between failover and retry. &nbsp;Failover is invoked within the context of selecting a connection from the connection pool or failing over if the connection is terminated or times out. &nbsp;Retry operates on top of the connection pool failover and retries the entire operation with a new failover context. &nbsp;Retry is useful when you want to retry after all lower level connection pool failovers have been exhausted. &nbsp;Retry implements backoff whereas failover in the connection pool waits for connections to be available. &nbsp;Use a retry policy when you want your app to be more resilient when there are lots of timeouts from cassandra, the connection pool is overwhelmed with requests of if there is a temporary cassandra outage. A retry policy may be added to a query or a mutation immediately after preparing the query or mutation object by calling withRetryPolicy.  Astyanax provides the following retry policies: RunOnce (this is the default), RetryNTimes (no backoff), ConstantBackoff, ExponentialBackoff, BoundedExponentialBackoff.

```java
ColumnList<String> result = keyspace.prepareQuery(CF_STANDARD1)
    .withRetryPolicy(new ExponentialBackoff(250, 5))
    .getKey(rowKey)
    .execute().getResult();
if (!result.isEmpty()) {
   ...
}
```

h2. Paginate through all columns in a row

```java
ColumnList<String> columns;
int pageize = 10;
try {
	RowQuery<String, String> query = keyspace
		.prepareQuery(CF_STANDARD1)
		.getKey("A")
		.setIsPaginating()
		.withColumnRange(new RangeBuilder().setMaxSize(pageize).build());

	while (!(columns = query.execute().getResult()).isEmpty()) {
		for (Column<String> c : columns) {
		}
	}
} catch (ConnectionException e) {
}
```

h2. Counting number of columns in a response

Cassandra provides an API to count the number of columns in a reponse without returning the query data. &nbsp;This is not a constant time operation because Cassandra actually has to read the row and count the columns. &nbsp;This will be optimized in a future version.

```java
int count = keyspace.prepareQuery(CF_STANDARD1)
    .getKey(rowKey)
    .getCount()
    .execute().getResult();
```

h2. Column slice queries

Use a column slice to narrow down the range of columns returned in a query. &nbsp;A column slice can be added to any of the queries by calling setColumnSlice on the query object prior to calling execute(). &nbsp;  Columns slices come in two flavors, column slice and column range.  Use wtihColumnSlice to return a non-contiguous set of columns.  Use withColumnRange to return an ordered range of slices.

This is the general format of a column slice.
```java
ColumnList<String> result;
result = keyspace.prepareQuery(CF_STANDARD1)
   .getKey(rowKey)
   .withColumnRange(new RangeBuilder().setStart("firstColumn").setEnd("lastColumn").setMaxSize(100).build())
   .execute().getResult();
if (!result.isEmpty()) {
    ...
}
```

h3. Query columns with prefix

Let's assume you have data that looks like this,
```java
CF_STANDARD1 {
    "Prefixes" : {
        "Prefix1_a" = 1,
	"Prefix1_b" = 2, 
        "Prefix2_a" = 3,
    }
}
```

To get a slice of columns that start with "Prefix1", perform the following query

```java
OperationResult<ColumnList<String>> r = keyspace.prepareQuery(CF_STANDARD1)
    .getKey("Prefixes")
    .withColumnRange(new RangeBuilder().setStart("Prefix1_\u00000").setEnd("Prefix1_\uffff").setMaxSize(Integer.MAX_VALUE).build())
    .execute();
```

h3. Query for first 5 columns

```java
OperationResult<ColumnList<String>> r = keyspace.prepareQuery(CF_STANDARD1)
    .getKey(rowKey)
    .withColumnRange(new RangeBuilder().setMaxSize(5).build())
    .execute();
```

h3. Query for last N columns

```java
OperationResult<ColumnList<String>> r = keyspace.prepareQuery(CF_STANDARD1)
    .getKey(rowKey)
    .withColumnRange(new RangeBuilder().setReversed().setMaxSize(5).build())
    .execute();
```

h3. Query for specific column names

Use this type of column slice when you have fixed column names.

```java
OperationResult<ColumnList<String>> r = keyspace.prepareQuery(CF_STANDARD1)
    .getKey(rowKey)
    .withColumnSlice("First", "Last", "Age")
    .execute();
```

h2. Counter columns

```java
public static final ColumnFamily<Long, String> CF_COUNTER1 =
    new ColumnFamily<Long, String>(
        "CounterColumnFamily",
        LongSerializer.get(),
        StringSerializer.get());
```

h3. Incrementing counter columns

To increment using the single column mutator.
```java
keyspace.prepareColumnMutation(CF_COUNTER1, rowKey, "CounterColumn1")
    .incrementCounterColumn(1)
    .execute();
```
To increment using the batch mutator

```java
MutationBatch m = keyspace.prepareMutationBatch();
m.withRow(CF_COUNTER1, rowKey)
     .incrementCounterColumn("MyCounter", 100);
m.execute();
```

h3. Querying counter column values

Counter column values are retrieved using the same call as regular column except for that all calls except for getLongValue() will throw an exception.

```java
Column<String> result = keyspace.prepareQuery(CF_COUNTER1)
    .getKey(rowKey),
    .getColumn("Column1"),
    .execute().getResult();
Long counterValue = result.getLongValue();
```

h3. Clearing a counter

To clear a counter first read the value and then add the negative of that value.  Counter columns do not have TTL.

h2. Composite columns

The following example shows how a composite column is used to store session events for a user. &nbsp;The row key is the user id and the column name is a composite of a session id and a timestamp. &nbsp;Using the composite columns we can search for all events for a specific session id sorted by event timestamp.

```java
// Annotated composite class
public class SessionEvent{
  @Component(ordinal=0) String   sessiondId;
  @Component(ordinal=1) UUID timestamp;
  // Must have public default constructor
  public SessionEvent() {
  }
}

static AnnotatedCompositeSerializer<SessionEvent> eventSerializer
      = new AnnotatedCompositeSerializer<SessionEvent>(SessionEvent.class);
static ColumnFamily<String, SessionEvent> CF_SESSION_EVENTS
      = new ColumnFamily<String, SessionEvent>(”SessionEvents",
            StringSerializer.get(), eventSerializer);

// Querying cassandra for an entire row
OperationResult<ColumnList<SessionEvent>> result = keyspace.prepareQuery(CF_SESSION_EVENTS)
    .getKey(”UserId1")
    .withColumnRange(eventSerializer.buildRange()
        .withPrefix("SessionId1")
	.greaterThanEquals(TimeUUIDUtils.getMicrosTimeUUID(startTime))
	.lessThanEquals(TimeUUIDUtils.getMicrosTimeUUID(endTime)))
).execute();
```

h2. How to use the PrefixedSerializer (but you really should use Composite columns)

The PrefixedSerializer is useful when you want to store keys or column names from different data domains in the same column family but need to avoid collisions.

The following example shows how to store keys from different domains in the same column family. &nbsp;To do this you actually need to create a separate ColumnFamily definition for each prefix. &nbsp;Note that prefixes must all have the same data type but that the other serializer may be different. &nbsp;This is not the case with column names since column names are sorted. &nbsp;Using different c. &nbsp;For column names it is better to use the CompositeSerializer (coming soon to Astyanax).
```java
ColumnFamily<String, String> cfPrefix1 = new ColumnFamily<String, String>("Standard1", 
    new PrefixedSerializer<String, String>("Prefix1_", StringSerializer.get(), StringSerializer.get()),
    StringSerializer.get(),
    ColumnType.STANDARD);
ColumnFamily<String, String> cfPrefix2 = new ColumnFamily<String, String>("Standard1", 
    new PrefixedSerializer<String, String>("Prefix2_", StringSerializer.get(), StringSerializer.get()),
    StringSerializer.get(),
    ColumnType.STANDARD);
MutationBatch m = keyspace.prepareMutationBatch();
  m.withRow(cfPrefix1, "A")	// This key is actually "Prefix1_A"
    .putColumn("Column1", "Value1", null);
  m.withRow(cfPrefix2, "A")	// This key is actually "Prefix2_A"
    .putColumn("Column1", "Value2", null);
```

h2. How to store java objects as values

All data in Cassandra is stored as byte\[\]. &nbsp;Astyanax provides a 'raw' interface to store byte\[\] or ByteBuffer directly. &nbsp;To serialize a class you must directly call the appropriate serializer. &nbsp;Several serializers have been provided in the com.netflix.astyanax.serializers package.

```java
// Class being serialized
class UserInfo implements Serializable {
    private static final long serialVersionUID = 6366200973810770033L;
    private String firstName;
    private String lastName;
    public UserInfo() {
    }
    public void setFirstName(String firstName) {
         this.firstName = firstName;
    }
    public String getFirstName() {
         return this.firstName;
    }
    public void setLastName(String lastName) {
         this.lastName = lastName;
    }
    public String getLastName() {
         return this.lastName;
   }
}

// To store the data
ByteBuffer bb = ObjectSerializer.get().toByteBuffer(smo);
   keyspace.prepareColumnMutation(CF_STANDARD1, "Key_SerializeTest", "Column1")
     .putValue(bb, null)
     .execute();

// To read back the data
UserInfo smo2 = (UserInfo) keyspace.prepareQuery(CF_STANDARD1)
     .getKey("Key_SerializeTest")
     .getColumn("Column1")
     .execute().getResult().getValue(ObjectSerializer.get());
```

h2. Iterate all rows in a column family

The Rows object returned by the query transparently paginates through all rows in the column family.  Since queries to the keyspace are actually done through the iteration it is necessary to set an ExceptionCallback for your application to handle the exceptions.  Return true from the callback to retry or false to exit the iteration loop.

```java
Rows<String, String>> rows;
try {
    rows = keyspace.prepareQuery("ColumnFamilyName")
        .getAllRows()
        .setBlockSize(10)
        .withColumnRange(new RangeBuilder().setMaxSize(10).build())
        .setExceptionCallback(new ExceptionCallback() {
             @Override
             public boolean onException(ConnectionException e) {
                 try {
                     Thread.sleep(1000);
                 } catch (InterruptedException e1) {
                 }
                 return true;
             }})
        .execute().getResult();
} catch (ConnectionException e) {
}

// This will never throw an exception
for (Row<String, String> row : rows.getResult()) {
    LOG.info("ROW: " + row.getKey() + " " + row.getColumns().size());
}
```

If you just want to get the keys then simply add a column slice with size 0

```java
OperationResult<Rows<String, String> result = 
keyspace.prepareQuery(CF_STANDARD1)
  .getAllRows()
  .withColumnRange(new RangeBuilder().limit(0).build())  // RangeBuilder will be available in version 1.13
  .execute();
```

h2. Copy results of a query to another column family
```java
OperationResult<Void> result = 
keyspace.prepareQuery(CF_STANDARD1)
  .getKey(rowKey).copyTo(CF_STANDARD2, rowKey)
  .execute();
```

h2. Settings a different consistency level for each call
```java
OperationResult<Void> result =
keyspace.prepareQuery(CF_STANDARD1)
  .setConsistencyLevel(ConsistencyLevel.CL_ONE)
  .getKey("Key1").copyTo(CF_STANDARD2, "Key2")
  .execute();
```

h2. How to use an index query

To use secondary indexes you must first configure your column family with column metadata that tells cassandra for which columns to create to secondary index.  Cassandra currrently only supports KEYS index types which is essentially a hash lookup.

```java
create column family UserInfo with
  comparator = UTF8Type and
  column_metadata =
  [
    {column_name: first, validation_class: UTF8Type},
    {column_name: last, validation_class: UTF8Type},
    {column_name: age, validation_class: UTF8Type, index_type: KEYS}
  ];
```

```java
OperationResult<Rows<String, String>> result;
result = keyspace.prepareQuery(CF_STANDARD1)
    .searchWithIndex()
    .setLimit(100)   // Number of rows returned
    .addExpression()
        .whereColumn("age").equals().value(26)
    .execute();
```

In the event that you want to reuse an index expression then you can create a prepared index expression from the column family and then provide it to the index query by calling addPreparedExpressions.  Expressions in the list are anded (sorry there is no OR in Cassandra).

```java
PreparedIndexExpression<String, String> clause = CF_STANDARD1.newIndexClause().whereColumn("Index1").equals().value(26);
OperationResult<Rows<String, String>> result;
result = keyspace.prepareQuery(MockConstants.CF_STANDARD1)
	.searchWithIndex()
	.setStartKey("")
	.addPreparedExpressions(Arrays.asList(clause))
	.execute();
```

When using an index query to query large result sets it is best to paginate through the result otherwise you are likely to get timeout exceptions from cassandra.

```java
IndexQuery<String, String> query = keyspace.prepareQuery(CF_STANDARD1)
	.searchWithIndex()
		.setLimit(10)  // This is the page size
		.setIsPaginating()
		.addExpression()
			.whereColumn("Index2").equals().value(42);

	while (!(result = query.execute()).getResult().isEmpty()) {
		pageCount++;
		rowCount += result.getResult().size();
		for (Row<String, String> row : result.getResult()) {
		}
	}
```

h1. Use cases and common data model patterns

h2. Check that a key is globally unique

TODO

h2. Transaction

TODO

h2. Time series

TODO

h2. Get all rows modified since

h3. Option 1:  Reverse index

h3. Option 2:  Iterate through all rows

h3. Option 3:  Option 2 in with lastModified in a separate column family


h1. Mapping

h2. Basics

A simple method for mapping between a Java bean and a Column Family is available. You need to create a Java bean that maps to columns in a Column Family. Annotations are used to denote persistent columns and the key. E.g.

```java
public class MyBean {
    @Id("ID")
    private int     myKey;

    @Column("NAME")
    private String  myName;

    @Column("TIME")
    private Date    myDate;

    ... getters/setters go here ...
}
```

Once you have an annotated bean, use the {{Mapping}} class to manage the mapping:

```java
Mapping<MyBean>    mapper = Mapping.make(MyBean.class);
    ...
// reading into a bean
ColumnList<String>  result = keyspace.prepareQuery(columnFamily).getKey(id).execute().getResult();
MyBean              bean = mapper.newInstance(result);

// writing a bean
MutationBatch              mutationBatch = keyspace.prepareMutationBatch();
ColumnListMutation<String> columnListMutation = mutationBatch.withRow(columnFamily, id);
mapping.fillMutation(myBean, columnListMutation);
mutationBatch.execute();
```

Because there is overhead to creating a Mapping instance, you should use the {{MappingCache}} to access Mapping instances. So, the modified code would be:

```java
MappingCache       cache = ... // usually a static or a field in a class
Mapping<MyBean>    mapper = cache.getMapping(MyBean.class);
    ...
```

h2. MappingUtil

A high level abstraction for mapping is provided by the {{MappingUtil}} class. It has methods that function like a HashMap except that values are stored/read from Cassandra. E.g.

```java
MappingUtil    mapper = new MappingUtil(keyspace, new MappingCache());
    ...
mapper.put(columnFamily, myBean);
    ...
MyBean         bean = mapper.get(columnFamily, id, MyBean.class);
   ...
List<MyBean>   allBeans = mapper.getAll(columnFamily, MyBean.class);
   ...
mapper.remove(columnFamily, myBean);
```

h1. CQL

CQL is the Cassandra equivalent to SQL but only supports a small subset of the SQL syntax.

Query for row data from cassandra.  Notice that this query always returns a list of Rows even if the query is for a specific column.

```java
try {
	OperationResult<CqlResult<String, String>> result
		= keyspace.prepareQuery(CF_STANDARD1)
			.withCql("SELECT * FROM Standard1;")
			.execute();
	for (Row<String, String> row : result.getResult()) {
	}
} catch (ConnectionException e) {
}
```

Query for count of columns

```java
try {
	OperationResult<CqlResult<String, String>> result
		= keyspace.prepareQuery(CF_STANDARD1)
			.withCql("SELECT count(*) FROM Standard1 where KEY='A';")
			.execute();

	System.out.println("CQL Count: " + result.getResult().getNumber());
} catch (ConnectionException e) {
}
```

h1. Recipes


h2. Reverse index search

One of the pain points of using cassandra is the inability to do an efficient range search.  For example, SELECT * FROM CF_USERS WHERE AGE >= 10 AND AGE <= 40.  To do this with secondary indexes you need to throw in an equality clause and then have cassandra read all rows matching the equality and evaluate the range linearly.  This can be very inefficient.  An alternative is to read all rows and execute the range filter in java but that is even more inefficient.

This can be solved with custom reverse indexes.  These indexes have to be built manually but can be very powerful.  The idea behind a secondary index is to create a separate column family where the key name is the index (usually sharded over multiple keys) and the columns are a composite of the value + foreign key (Yes, foreign key\!\!\!).  The benefit here is that each index shard is sorted by a value (the value from the data column family).  So for the above example the data and index column families would be

```java
CF_USERS
  RowKey:  username (UTF8Type)
  ComparatorType: UTF8Type

Example:
  "elandau" : {
      "FIRST" : "Eran",
      "LAST" : "Landau",
      "AGE" : 34,
  }
```

```java
CF_INDEX
  RowKey:  AGE_[0..10]  (11 shards here)
  CompartorType:  CompositeType(LongType, UTF8Type)

Example:
   "AGE_0" : {
        5:"ariellelandau" : null,
        34:"elandau" : null,
        60:"lindalandau" : null
   }

   "AGE_1" : {
        12:"amitlandau":null
        33:"nettalandau":null
   }
```

Notice that the first part of the composite has type equal to the value type and the second part has type equal to the row key (in the other column family)

To use the reverse index you need to first search CF_INDEX by reading all rows in the shard and applying a column range from 10 to 40.  Once you have all the index entries you extract the foreign key from the column names and do a get from the CF_USERS column family.  The complexity here is how to construct the query to be most efficient.  To do so you may need to break up the index shard query into small key slices that can be executed in parallel.  Once you start reading each shard you may need to paginate through it if it holds a lot of columns.

Astyanax provides a recipe to do all of this in one call.

```java
ReverseIndexQuery.newQuery(keyspace, CF_USERS, INDEX_CF_NAME, LongSerializer.get())
	.withIndexShards(new Shards.StringShardBuilder().setPrefix("AGE_").setShardCount(11).build())
	.fromIndexValue(10L)
	.toIndexValue(40L)
	.withColumnSlice(Arrays.asList("FIRST", "LAST", "AGE"))
	.forEach(new Callback<Row<String, String>>() {
		@Override
		public void handle(Row<String, String> row) {
 			// Process your data rows here:  The row should have columns "FIRST", "LAST", "AGE"
		})
	.execute();
```

What's missing?  You currently need to build the custom index on your own when you update your data.  In the future Astyanax will have a simple DAO that will do this transparently.  Also, a future version of cassandra will provide trigger functionality which could be used by cassandra to built the reverse index for you.

h2. Uniqueness constraints

Cassandra does not provide built in uniqueness constraint on row keys.  Astyanax provides a recipe which follows a write/read sequence that guarantees uniqueness constraint.  This is a suboptimal use case for cassandra and should be used sparingly where guaranteeing uniqueness cannot be avoided.

The following example shows how to set up a uniqueness constraint on a column family that has long key type and String columns name type.  The assumption here is that the same CF is used to store data as well as the columns used to guarantee uniqueness.

```java
UniquenessConstraintWithPrefix<Long> unique = new UniquenessConstraintWithPrefix<Long>(keyspace, CF_DATA)
	.setPrefix("unique_") // This is optional and can be used to distinguish between the unique column name and real columns
	.setTtl(60);  // This is optional

 try {
	String column = unique.isUnique(someRowKey);
	if (column == null) {
		// Not unique
	}
	else {
		// Is unique.
		// Make sure to store the returned column with your data otherwise it will TTL and uniquess will be lost
	}
} catch (ConnectionException e) {
}
```

QUORUM consistency level is used by default but can be changed by calling .setConsistencyLevel(ConsistencyLevel.CL_QUORUM_EACH)

h1. Misc