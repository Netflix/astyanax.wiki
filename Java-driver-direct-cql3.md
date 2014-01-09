Astyanax allows users to use CQL3 directly. Here's an example. Consider the following simple schema. 

Basic Setup
```java
ColumnFamily<Integer, String> CF_EMPLOYEES = 
	new ColumnFamily<Integer, String>("EmployeeInfo", 
 			                  IntegerSerializer.get(), 
					  StringSerializer.get());
```