Welcome to the CQS wiki!

The Curated Query Service (CQS) is a Rust-based RESTful web application. There are two primary endpoints for submitting TRAPI queries:

* /query
* /asyncquery

These endpoints expect to receive a TRAPI [Query](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L253) that meets two conditions for MVP1: the query has an [Edge](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L911) with a "biolink:treats" predicate and a "knowledge_type" of "inferred". Note that the CQS will never respond to queries for "lookup" "knowledge_type", but it may be expanded to support additional MVP inferred queries as use cases arise.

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

In the above example, the "n1" [Node](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L861) contains an array of CURIE identifiers related to a biolink:Disease. Remember that the relevant question being asked here is "What drugs may treat disease X?"

If a TRAPI [Query](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L253) input does NOT meet the two requisite conditions, then the CQS will return the input as is, with no further action undertaken.  However, if the TRAPI [Query](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L253) input DOES meet the criteria for further processing, then the following will occur:

1. The "Disease" identifiers will be extracted and used to populate more elaborate, curated TRAPI [Query](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L253) templates.

2. Each curated TRAPI [Query](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L253) template will be sent to the [Workflow Runner](https://github.com/NCATSTranslator/workflow-runner) asynchronously.

3. Each received [Response](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L442) from the Workflow Runner undergoes a number of further transformations. These include:

    a. Transform the [KnowledgeGraph Edges](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L1112) such that a new CQS ("infores:cqs") [Edge](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L1112) is added.  The new CQS Edge can be configured to be a infores:primary-knowledge-source or infores:aggregator-knowledge-source per template.  Also, the new CQS Edge is the top level Edge used to map [Auxiliary (Support) Graphs](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L773) from each [Result](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L599). (See table [here](https://docs.google.com/spreadsheets/d/1A5rYda3z26zaw8T64pU-F9O8qMRwo30eI14gW4ny310/edit#gid=1996781039) for examples of when the CQS serves as a primary or aggregator knowledge source.)

    b. Then, the CQS will merge all [Responses](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L442).

    c. Then, [Results](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L599) are grouped using [NodeBinding](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L635) identifiers.

    d. Then, [Analysis](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L680) scores within each [Result](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L599) are sorted (descending order).

    e. Finally, each [Result](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L599) is sorted by the max [Analysis](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L680) score (descending order).

4. The transformed [Response](https://github.com/NCATSTranslator/ReasonerAPI/blob/e99de3f6afcfe65d8474336767fd23b744b6bd55/TranslatorReasonerAPI.yaml#L442) is returned to the ARS.

An example CQS query can be found here: https://github.com/TranslatorSRI/CQS/tree/main/templates/example-cqs-mvp-template. CQS DEV endpoint: https://cqs-dev.apps.renci.org/docs/index.html. Workflow Runner DEV endpoint: https://translator-workflow-runner.renci.org/docs#/.