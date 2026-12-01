# Master Learning Roadmap v0.1

Status **PROPOSED — BASELINE_ASSESSMENT_PENDING**. Phase 0 is underway. The schedule below is the **PROVISIONAL v1.0 planning draft**. Finalize v1.0 only after the owner supplies an approved Baseline Assessment Report.

## v0.1 curriculum outline

The initial outline groups the material below. Use the provisional schedule that follows for phase directory and gate references.

| v0.1 phase | Focus |
| --- | --- |
| 0 | Baseline Assessment |
| 1 | Python Fundamentals |
| 2 | Python Engineering & Automation |
| 3 | Python DevSecOps Automation |
| 4 | Golang Fundamentals |
| 5 | Golang Engineering & DevSecOps |
| 6 | Independent Engineering Assessment |

## Provisional v1.0 phases and milestones

| Phase | Topic | Planned days | Planned hours | Prerequisite | Milestone |
| --- | --- | --- | ---: | --- | --- |
| 0 | [Baseline Assessment](assessments/baseline/README.md) | Before Day 1 | Separate | None | Approved baseline report |
| 1 | [Python Fundamentals](python/01-fundamentals/README.md) | 1–21 | 31.5 | Approved baseline report | G01 passes |
| 2 | [Python Problem Solving](python/02-problem-solving/README.md) | 22–35 | 21 | G01 passes | G02 passes |
| 3 | [Python IT and DevOps Automation](python/03-automation/README.md) | 36–49 | 21 | G02 passes | G03 passes |
| 4 | [Python Security and Testing](python/04-security-testing/README.md) | 50–63 | 21 | G03 passes | G04 passes |
| 5 | [Golang Fundamentals](golang/01-fundamentals/README.md) | 64–77 | 21 | G04 passes | G05 passes |
| 6 | [Golang CLI and Cloud-native Tooling](golang/02-cli-tooling/README.md) | 78–84 | 10.5 | G05 passes | G06 passes |
| 7 | [Independent Engineering Assessment](capstone/README.md) | 85–90 | 9 | G06 passes | G07 passes |

The planning horizon is 90 learning days and 135 hours after Phase 0. Adjust the starting point and pace using evidence. Planned days guide scheduling and phase advancement requires the associated gate.

## Weekly plan

| Week | Objectives | Hands-on work |
| --- | --- | --- |
| 1 | Variables, types, operators, input/output | Disk Usage Calculator |
| 2 | Conditions, loops and strings | Server Status Classifier |
| 3 | Collections, functions, scope and introductory modules | IT Asset Inventory and G01 |
| 4 | Pseudocode, decomposition, searching and sorting | Log Analyzer |
| 5 | Files, JSON, CSV and exceptions | Configuration Validator and G02 |
| 6 | Filesystem operations, regex, CLI flags and subprocess basics | System health CLI practice |
| 7 | HTTP, REST, environment variables, logging and dependencies | Infrastructure Health Check CLI and G03 |
| 8 | Unit tests, assertions, fixtures and mocking | Add tests to the lab health checker |
| 9 | Input validation, defensive quality gates and integrity | Secure Configuration Auditor, File Integrity Checker and G04 |
| 10 | Go types, control flow and functions | Resource Calculator |
| 11 | Go collections, structs, pointers, interfaces and errors | Infrastructure Inventory and G05 |
| 12 | Go CLI, JSON, HTTP, concurrency, context and testing | Endpoint Checker CLI, Concurrent Endpoint Checker and G06 |
| 13, days 85–90 | Independent design, implementation, debugging, testing and explanation | Infrastructure Audit Toolkit and G07 |

## Daily routine

- Recall and review — 10 minutes
- Concept learning — 20 minutes
- Independent coding — 35 minutes
- Debugging and testing — 15 minutes
- Technical explanation — 10 minutes

Every seventh learning day prioritizes review, assessment or remediation. The original v0.1 daily suggestion allocated 20 minutes to theory, 45 to coding, 15 to debugging and testing, and 10 to explanation. The schedule above reserves the first 10 minutes for recall.

## Evidence and remediation

Use the [assessment framework](ASSESSMENT_CRITERIA.md) and each phase README to choose deliverables. Capture a source reference, validation results and learner explanation in the [evidence template](evidence/EVIDENCE_TEMPLATE.md). During independent assessment, official documentation and local tooling are allowed where the brief permits. Record AI help separately and use A0 attempts for direct independent evidence.

When a gate is missed, record the specific gaps, practice them and reassess with an equivalent fresh task. Hold progression while evidence or prerequisites are missing. Optional follow-up topics include defensive security report and CVE data processing, local CI quality checks, HTTP servers and Kubernetes configuration parsing.

## Objective mapping

| Learning objective | Proposed phase | Assessment gate | Expected evidence | Scope |
| --- | --- | --- | --- | --- |
| Parse a synthetic security report in Go. | Phase 6 — Go CLI and Cloud-native Tooling | G06, optional extension | Learner-authored parser, tests for valid and malformed fixtures, and an explanation of error handling. | OPTIONAL |
| Analyze unfamiliar source code. | Phase 2 — Python Problem Solving and Phase 7 — Independent Engineering Assessment | G02 and G07 | Trace an unfamiliar snippet, explain its inputs and control flow, and in the final assessment document a finding and how it was checked. | CORE |
| Explain the architecture and design choices. | Phase 7 — Independent Engineering Assessment | G07 | Explain component boundaries, data flow, failure handling and a trade-off, then summarize the design for a non-technical audience. | CORE |

Use the existing practice and assessment time for CORE objectives. Offer the optional Go parsing task only after core work is on track and it fits the planned time. It is outside the required G06 and G07 evidence.

## References

- [Mikelopster Python roadmap](https://mikelopster.dev/roadmap/python) and [Go roadmap](https://mikelopster.dev/roadmap/go)
- [Python documentation](https://docs.python.org/3/), [Python tutorial](https://docs.python.org/3/tutorial/), [Python standard library](https://docs.python.org/3/library/) and [PEP 8](https://peps.python.org/pep-0008/)
- [Go documentation](https://go.dev/doc/), [A Tour of Go](https://go.dev/tour/), [Effective Go](https://go.dev/doc/effective_go) and [Go standard library](https://pkg.go.dev/std)
- [pytest documentation](https://docs.pytest.org/) and [Git documentation](https://git-scm.com/doc)
