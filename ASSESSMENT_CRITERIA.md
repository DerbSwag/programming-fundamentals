# Assessment Criteria

## Baseline domains

1. Programming Fundamentals
2. Logical Thinking and Problem Solving
3. Python Independent Coding
4. Golang Fundamentals
5. Source Code Reading
6. Debugging and Error Handling
7. Testing and Secure Coding
8. Technical Communication

Use one prompt at a time and adapt the next prompt to the evidence. Include conceptual reasoning, independent implementation, code reading, debugging, tests, security reasoning and explanations. Document the evidence and limitations instead of assigning a level where assessment is incomplete. See the [baseline procedure](assessments/baseline/README.md).

## Provisional gate rubric

| Criteria | Weight |
| --- | ---: |
| Problem Understanding and Logic | 20% |
| Code Correctness | 25% |
| Independent Implementation | 20% |
| Debugging and Error Handling | 10% |
| Testing | 10% |
| Readability and Maintainability | 5% |
| Secure Coding | 5% |
| Technical Explanation | 5% |

Specify observable tasks and scoring expectations before the attempt. Calculate the weighted score as the sum of each criterion score multiplied by its fractional weight. PASS requires overall score ≥ 80%, code correctness ≥ 80%, independent implementation ≥ 80%, all mandatory tasks completed, an independent explanation and zero unresolved critical correctness or security findings. Adapt mandatory tasks to the phase.

## Gates

Phase briefs describe exercises. The following table specifies the mandatory evidence and observed behavior for each gate. Record the assistance level and reviewer decision for every attempt. Use A0 work to establish independent implementation.

| Gate and phase brief | Mandatory evidence | Observable learner behavior |
| --- | --- | --- |
| G01 — [Python Fundamentals](python/01-fundamentals/README.md) | Learner-authored Python source, pseudocode or documented approach, execution results for normal and boundary inputs, and recorded independent assessment outcome. | Explain the roles of variables, types, control flow, data structures and functions in the submitted program. |
| G02 — [Python Problem Solving](python/02-problem-solving/README.md) | Requirements decomposition, learner-authored pseudocode, independent source implementation, and results for normal, boundary and invalid inputs, including error handling. | Trace an unfamiliar snippet, justify algorithm and data structure choices, and explain how the implementation handles invalid input. |
| G03 — [Python Automation](python/03-automation/README.md) | Learner-authored CLI, example invocations using synthetic configuration and arguments, output records for normal and timeout cases, and observed exit codes for success and failure. | Demonstrate configuration and argument handling and explain dependency choices and failure behavior. |
| G04 — [Python Security and Testing](python/04-security-testing/README.md) | Independent Python implementation, learner-authored tests with observed results, debugging notes and security review findings. | Reproduce and diagnose a fault in the local learning task, verify the correction, and explain the relevant security risks and mitigations. |
| G05 — [Golang Fundamentals](golang/01-fundamentals/README.md) | Learner-authored Go source and successful build or execution results. | Explain implementation choices involving types, structs, slices, maps, pointers and explicit error handling. |
| G06 — [Golang CLI and Cloud-native Tooling](golang/02-cli-tooling/README.md) | Learner-authored Go CLI, HTTP success and timeout results from local endpoints, test results and race detector results where supported. Record any environment limitation. | Explain how concurrency, cancellation and timeout handling affect the CLI, and trace the result of a timed-out request. |
| G07 — [Independent Engineering Assessment](capstone/README.md) | Requirements analysis, independent Python and Go source references, debugging and reproducible test evidence, a source-reading note, security review findings, recorded assistance levels and final assessment decision. | Analyze unfamiliar source code, explain architecture and implementation choices, and communicate the result to technical and non-technical audiences. |

An approved baseline report is the prerequisite for G01 preparation and is tracked separately from G01–G07. Use HOLD for insufficient evidence and BLOCKED for impediments such as an unavailable environment. Use REMEDIATION after an unsuccessful gate, assign focused practice and reassess on a fresh comparable task before advancing.

Capture an attempt with the [assessment template](templates/assessment-template.md) and link reviewed [evidence](evidence/README.md). Assessment status and proficiency require the work, its explanation and an approved decision.
