Table of contents

[Writing Data](https://github.com/Netflix/astyanax/wiki/Writing-data)
[Reading Data](https://github.com/Netflix/astyanax/wiki/Reading-data)
[Counter Columns](https://github.com/Netflix/astyanax/wiki/Working-with-counter-columns)
[Using secondary indexes](https://github.com/Netflix/astyanax/wiki/Using-secondary-indexes)
[Entity mapping](https://github.com/Netflix/astyanax/wiki/Entity-Mapping)
[Composite columns](https://github.com/Netflix/astyanax/wiki/Composite-Columns)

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

h2. Copy results of a query to another column family
```java
OperationResult<Void> result =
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
mapper.fillMutation(myBean, columnListMutation);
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

