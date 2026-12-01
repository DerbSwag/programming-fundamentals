# Infrastructure Audit Toolkit

Status **NOT_STARTED**. Proposed Phase 7 capstone. Begin after G06 passes.

| Component | Potential capabilities |
| --- | --- |
| Python Audit Engine | Validate configuration, process synthetic infrastructure data and produce JSON reports. |
| Go Health Check CLI | Check local HTTP endpoints with explicit timeouts and report status in JSON. |

Both components should handle errors, log useful context without exposing data, validate inputs securely and include unit tests. Deliver a requirements summary, pseudocode, independent source references, test results and design explanations for technical and non-technical audiences. Apply [G07](../ASSESSMENT_CRITERIA.md#gates).

## G07 evidence

- **CORE — Unfamiliar source code analysis.** Within the final assessment, trace inputs and control flow in an unfamiliar snippet. Record one finding and how you checked it.
- **CORE — Architecture explanation.** Explain component boundaries, data flow, failure handling and one design trade-off. Summarize the same design for a non-technical audience.

Go security report parsing is an **OPTIONAL** Phase 6 extension under the [objective mapping](../LEARNING_ROADMAP.md#objective-mapping). It is outside the required G07 deliverables.
