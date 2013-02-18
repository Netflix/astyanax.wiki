Astyanax provides a basic entity store layer.

## Basics

A simple method for mapping between a Java bean and a Column Family is available. You need to create a Java bean that maps to columns in a Column Family. A subset of standard JPA annotations are used to denote persistent columns and the key. E.g.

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
EntityManager<V, String> em = new DefaultEntityManager.Builder<MyBean, String>()
   .withEntityType(MyBean.class)
   .withKeyspace(keyspace)
   .withColumnFamily(columnFamily)
   .build();
    ...
// reading into a bean
MyBean entity = em.get(id);

// writing a bean
em.put(entity);
```

