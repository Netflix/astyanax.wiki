Astyanax provides a basic Entity Store layer.

## The Basics

A simple method for mapping between a Java bean and a Column Family is available. You need to create a Java bean that maps to columns in a Column Family. A subset of standard JPA annotations are used to denote persistent columns and the key. E.g.

```java
@Entity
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

Once you have an annotated bean, use the EntityManager to store and retrieve beans of that type:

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

## Supporting Custom Field types

You can use the @Column annotation to mark-up any of the standard Java types such as Strings, UUIDs, ints, longs and booleans. If you want to map one of your applications "custom" objects, you can do it by creating a custom serializer. For example, if you have your own Id type that you'd like to use instead of String or UUID, you would mark-up your class like this:

```java
import myapp.Id;

@Entity
public class MyBean {
    @Id("ID") @Serializer(IdSerializer.class)
    private Id     myKey;

    @Column("NAME")
    private String  myName;

    @Column("TIME")
    private Date    myDate;

    ... getters/setters go here ...
}
```

And the you would have to provide an IdSerializer class like so:

```java
import myapp.Id;

// serializer for custom "Id" type
public class IdSerializer extends AbstractSerializer<Id> {
   private static final String UTF_8 = "UTF-8";
   private static final Charset charset = Charset.forName(UTF_8);
   private static final IdSerializer instance = new IdSerializer();

   @Override
   public ByteBuffer toByteBuffer(Id obj) {
      if (obj == null) {
         return null;
      }
      return ByteBuffer.wrap(obj.toString().getBytes(charset));
   }

   @Override  
   public Id fromByteBuffer(ByteBuffer byteBuffer) {
      if (byteBuffer == null) {
         return null;
      }
      return IdUtils.toId(charset.decode(byteBuffer).toString());
   }

   @Override
   public ComparatorType getComparatorType() {
      return ComparatorType.UTF8TYPE;
   }

   @Override
   public ByteBuffer fromString(String str) {
      return UTF8Type.instance.fromString(str);
   }

   @Override
   public String getString(ByteBuffer byteBuffer) {
      return UTF8Type.instance.getString(byteBuffer);
   }

   public static IdSerializer get() {
      return instance;
   }
}
```

