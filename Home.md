Welcome to the CQS wiki!

The Curated Query Service is a Rust based RESTful web application.  There are 2 primary endpoints for submitting TRAPI queries:

* /query
* /asyncquery

These endpoints expect to receive a TRAPI Query that contain both an Edge with a "biolink:treats" predicate & a "knowledge_type" of "inferred".

```
{
  "message": {
    "query_graph": {
      "nodes": {
        "n0": {"categories": ["biolink:ChemicalEntity"]},
        "n1": {"ids": ["MONDO:0009061"]}
      },
      "edges": {
        "e0": {"subject": "n0", "object": "n1", "predicates": ["biolink:treats"], "knowledge_type": "inferred"}
      }
    }
  }
}
```

In the above example, the "n1" node contains an array of CURIE identifiers related to a Disease.  Remember that the relevant question being asked here is "What drugs treat disease X?"  