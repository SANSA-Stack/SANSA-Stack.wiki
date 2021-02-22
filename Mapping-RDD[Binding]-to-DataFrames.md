This is a stub.


Conversion of a SELECT query result to a dataframe (using default options) is shown below:
```scala
val resultSet = qef.createQueryExecution("SELECT * { ?s ?p ?o }")
  .execSelectSpark()

val schemaMapper = RddOfBindingToDataFrameMapper
  .configureSchemaMapper(resultSet)

val schemaMapping = schemaMapper
   /* If desired change state of the schema Mapper */
  .createSchemaMapping()

val dataFrame = RddOfBindingToDataFrameMapper.applySchemaMapping(
                    resultSet.getBindings(), schemaMapping)
					
dataFrame.show(20)
```

Example output:
```
+--------------------+--------------------+---------+--------------------+----------------+
|                   s|                   p|o_integer|               o_iri|        o_string|
+--------------------+--------------------+---------+--------------------+----------------+
|    http://someOnt/1|http://someOnt/18...|     null|http://someOnt/27...|            null|
|http://dbpedia.or...|http://dbpedia.or...|     null|http://dbpedia.or...|            null|
|http://dbpedia.or...|http://dbpedia.or...|     null|http://dbpedia.or...|            null|
|http://snomedct-2...|http://www.w3.org...|     null|                null|20170731T150000Z|
|http://someOnt/18...|http://www.w3.org...|     null|http://www.w3.org...|            null|
|http://dbpedia.or...|http://example.or...|       20|                null|            null|
|http://dbpedia.or...|http://example.or...|       30|                null|            null|
|http://dbpedia.or...|http://xmlns.com/...|     null|                null|          Guy De|
|http://dbpedia.or...|http://xmlns.com/...|     null|                null|         Charles|
|http://dbpedia.or...|http://dbpedia.or...|     null|http://dbpedia.or...|            null|
|http://dbpedia.or...|http://dbpedia.or...|     null|http://dbpedia.or...|            null|
+--------------------+--------------------+---------+--------------------+----------------+
```
