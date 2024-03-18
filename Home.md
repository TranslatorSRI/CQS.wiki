Welcome to the CQS wiki!

The Curated Query Service is a Rust based RESTful web application.  There are 2 primary endpoints for submitting TRAPI queries:

* /query
* /asyncquery

These endpoints expect to receive a TRAPI [Query](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L253) that contain both an [Edge](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L911) with a "biolink:treats" predicate & a "knowledge_type" of "inferred".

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

In the above example, the "n1" [Node](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L861) contains an array of CURIE identifiers related to a Disease.  Remember that the relevant question being asked here is "What drugs treat disease X?"

If an TRAPI [Query](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L253) input does NOT meet the 2 conditions, then the CQS will return the input as is, with no further action undertaken.  However, if the TRAPI [Query](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L253) input DOES meet the criteria for further processing, then the following will occur:
1. The "disease" identifiers will be extracted & used to populate more elaborate, curated TRAPI [Query](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L253) templates.
2. Each curated TRAPI [Query](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L253) template will be sent to the Workflow Runner asynchronously.
3. Each received [Response](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L442) from the Workflow Runner undergoes a number of further transformations.  These include:
    1. Transform the [Results](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L599) such that a new [Result](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L599) is added where CQS is the Primary Knowledge Source and [Auxiliary (Support) Graphs](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L773) are added, preserving the [Results](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L599) from each curated TRAPI [Query](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L253) template [Response](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L442) from the Workflow Runner.
    2. Then merge the [Responses](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L442).
    3. Then the [Results](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L599) are grouped using like [NodeBinding](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L635) identifiers.
    4. Then [Analysis](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L680) scores within each [Result](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L599) are sorted (descending order).
    5. Finally, each [Result](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L599) is sorted by the max [Analysis](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L680) score (descending order).
4. Finally, the transformed [Response](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L442) is returned.