## Mapping RDD[Binding] to DataFrames

Conversion of an RDD[Binding] - such as the result of a  SPARQL SELECT query - to a dataframe (using default options) can be performed by
creating a *schema mapper* that produces a *schema mapping*. Application of the Schema mapping to the original RDD[Binding] produces the data frame.

> :wrench: `RddOfBindingToDataFrameMapper.configureSchemaMapper` scans all bindings in the RDD in order to collect statistics about datatypes and null values.

* The terms *column* and *variable* are used interchangably.
* If a source column has a unique type then the target column will be named after the source column
* If a source column mixes types, such as xsd:int and xsd:integer, then the for each type a new target column is created with the naming convention `sourceColumnName_localNameOfDatatypeIri`.
* By default type promotion is enabled, which means that weaker types (such as xsd:short) are promoted to mighter ones (such as xsd:int) when mixing with them.

The code is as follows:
```scala
val resultSet = qef.createQueryExecution("SELECT * { ?s ?p ?o }")
  .execSelectSpark()

val schemaMapper = RddOfBindingToDataFrameMapper.configureSchemaMapper(resultSet)

val schemaMapping = schemaMapper
   /* Optionally modify the configuration of the schema mapper */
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


## The Schema Mapping

The backbone of a schema mapping is a mapping of target schema column names to SPARQL-based decision trees.
The decision tree encodes conditional mappings which are effectively akin to (nested) switch-case statements - where the statement evaluates to the value of the matching case block.

In the simplest case this is used to only map RDF terms of a certain type (e.g. xsd:integer) to a specific target column:
```
?targetColumn := SWITCH (datatype(?sourceColumn)) {
  case xsd:integer: xsd:integer(?sourceColumn)
  // default: null
}
```

In more complex setups this mechanism is indented to allow use of discriminator columns:
```
?targetColumn := SWITCH (?discriminatorColumn) {
  case 1: STR(?sourceColumnFoo)
  case 2: STR(?sourceColumnBar * 2)
  // default: null
}
```

