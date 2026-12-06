# Architecture — conceptual responsibility map

![Conceptual responsibility map](responsibility-map.svg)

The portfolio separates five responsibilities to reduce the risk of a single AI component controlling its own permissions, execution, memory and verification.

| System | Owns | Does not own |
| --- | --- | --- |
| VARKON | Human interaction and command intelligence | Policy authority or independent assurance |
| FED | Policy, authority and approval decisions | Workflow execution |
| NexAura | Governed execution and evidence production | Final permission or assurance authority |
| MemoryOS | Canonical knowledge and governed context | Execution authorization |
| ProofGate | Evidence verification and assurance | Workflow execution |

The visual is intentionally abstract. It omits internal APIs, service topology, deployment details, data schemas and trust-boundary implementation. It is not evidence that all components are operationally connected.

[Back to portfolio](../README.md)
