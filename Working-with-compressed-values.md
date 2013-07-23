Astyanax provides a serializer that can be used to read and write Snappy compressed values to a column.

Writing compressed values
```java
MutationBatch m = keyspace.prepareMutationBatch();
m.withRow(CF_STANDARD1, "RowKey")
    .putColumn("Column1", "Value to be compressed", SnappyStringSerializer.get(), null);

try {
    OperationResult<Void> result = m.execute();
} catch (ConnectionException e) {
    LOG.error(e);
}
```

Reading compressed values
```java
ColumnList<String> result = keyspace.prepareQuery(CF_STANDARD1)
    .getKey("RowKey")
    .execute().getResult();
String value = result.getValue("Column1", SnappyStringSerializer.get(), null);
```

