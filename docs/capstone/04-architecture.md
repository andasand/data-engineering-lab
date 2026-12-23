# Architecture and system design

[Back to capstone dossier](README.md)

The following is a conceptual evidence map for the project, not a claim of deployment. Components and transitions must be confirmed against the existing artifacts or marked as planned/historical.

```mermaid
flowchart TD
    N0["Raw CSV"] --> N1["Ingest and normalize"]
    N1["Ingest and normalize"] --> N2["Staging"]
    N2["Staging"] --> N3["Transactional load"]
    N3["Transactional load"] --> N4["Serving data and batch audit"]
    N4["Serving data and batch audit"]
```

**Design decision:** prefer explicit boundaries and traceable inputs/outputs over introducing unnecessary new components; review alternatives against the research question, requirements, effort and risk.
