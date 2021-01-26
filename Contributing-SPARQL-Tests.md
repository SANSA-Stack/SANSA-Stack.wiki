## Contributing SPARQL Tests

Testing SPARQL query evaluation is an important aspect in SANSA's query layer.
In order to ensure the best performance of running SPARQL query evaluation tests it is important to write test cases in a uniform way.

SPARQL test cases essentially comprise three pieces of information:

* The dataset to run on. This is an RDF file containing triples and/or quads.
* The SPARQL query to execute. May used any of the standard query forms namely SELECT, CONSTRUCT, ASK and DESCRIBE.
* The expected result. Depending on the query form this is a serialized result set or RDF graph / dataset.

It is common for having multiple queries against the same dataset. Hence, our SPARQL test case runner groups query executions by dataset in order to minimize the time spent on construction and tear down of the corresponding data stores (spark tables).

Following the *Don't repeat yourself (DRY)* principle, test cases should follow the same structure as employed by the [SPARQL 1.1 conformance test suite](https://www.w3.org/2009/sparql/docs/tests/README.html) ([Download Page](https://www.w3.org/2009/sparql/docs/tests/)).



```turtle```
# /src/test/resources/custom-sparql-ts/manifest.ttl

@prefix rdfs:	<http://www.w3.org/2000/01/rdf-schema#> .
@prefix mf:     <http://www.w3.org/2001/sw/DataAccess/tests/test-manifest#> .

<> a mf:Manifest ;
	rdfs:label "SANSA Custom SPARQL Test Suite" ;
	mf:include (
		<bsbm/manifest.ttl>
		<issues/manifest.ttl>
	) .
```

A snippet showing the concrete manifest for test cases is as follows:
```turtle```
# /src/test/resources/custom-sparql-ts/issues/manifest.ttl

<>  rdf:type mf:Manifest ;
    rdfs:label "Issue-driven Regression Tests" ;
    rdfs:comment "Issue-driven Regression Tests" ;
    mf:entries
    (
      :issue15-q1
      :issue34-q1
      #...
    ) .

:issue15-q1 rdf:type mf:QueryEvaluationTest ;
    dawgt:approval dawgt:Approved ;
    mf:action
         [ qt:query  <issue-15-q1.rq> ;
           qt:data   <issue43.nt> ] ;
    mf:result  <issue15-q1.srx> ;
    .

# ...
```


### Programmatic
For convenience we could have a programmatic fluent-style builder to construct test definitions which can then be fed to the usual query runner. This could look something like below (with support for inline data and queries).
We don't have it yet, but a contribution is welcome :)

```scala
SparqlTestCaseBuilder
  .newTestCase
  .data("<urn:s> <urn:p> <urn:o>", Lang.NTRIPLES)
  .query("CONSTRUCT WHERE { ?s ?p ?o }")
  .expectedGraph("<urn:s> <urn:p> <urn:o>", Lang.NTRIPLES)
  .build()
```



