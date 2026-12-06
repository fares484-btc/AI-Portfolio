# NexAura

**Governed agent and workflow execution**

NexAura is the execution layer of the portfolio. It receives a work request and coordinates bounded workflow steps, producing results and associated evidence.

## Documented capabilities

- Typed execution contracts.
- governed workflow lifecycle.
- approval boundaries.
- cancellation handling.
- budget-reservation controls.

## Engineering evidence

A merged baseline recorded 323/323 passing checks on 5 December 2026, with successful post-merge CI.

## Status and limitations

Engineering closure continues. Reference handling, canonical persistence and operational verification remain open. The verified cancellation behavior has bounded process-local assumptions. No production-readiness or comprehensive security claim is made.

## Responsibility boundary

Execution, not policy authority, canonical memory, or independent certification.

See the [portfolio overview](../README.md) and [evidence methodology](../benchmarks/README.md). Private implementation details and source code are not included.
