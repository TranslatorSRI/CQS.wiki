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

If an TRAPI Query input does not meet the 2 conditions, then the CQS will return the input as is, with no further action undertaken.  However, if the TRAPI Query input does meet the criteria for further processing, then the following will occur:
1. The "disease" identifiers will be used to populate more elaborate, curated TRAPI Queries (Paths). These path 