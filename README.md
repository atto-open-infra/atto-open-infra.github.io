# Atto Open Infra documentation

Public documentation and component catalog. Part of [Atto Open Infra](https://github.com/atto-open-infra), an initiative to make reusable distributed infrastructure independently adoptable and self-hostable.

## Responsibilities

Publish architecture guides, component boundaries, dependency maps, self-hosting examples, compatibility matrices and verified release information. Use accessible static pages and versioned documentation; never expose private repository contents.

## Architecture and principles

Actor-native durable execution, explicit ownership, bounded resources, location-transparent messaging, pluggable persistence and fault-aware distributed coordination are design targets. No mandatory proprietary control plane, hosted service or private Atto Infra dependency. Distinguish planned, implemented and qualified capabilities.

## Related projects

- [Specifications](https://github.com/atto-open-infra/atto-open-infra-spec)
- [Conformance](https://github.com/atto-open-infra/atto-open-infra-conformance)
- [Formal verification](https://github.com/atto-open-infra/atto-open-infra-verification)
- [Examples](https://github.com/atto-open-infra/atto-open-infra-examples)

## Language policy

Most executable infrastructure will initially be written in Rust. Progressively adopt Atto as compiler/runtime support matures. Atto execution must be full AOT and zero-GC capable, with deterministic reclamation and single/multithread parity where applicable. Documentation may use Markdown, HTML, CSS and appropriate declarative formats.

**Python is blacklisted.** No Python source, scripts, tests, benchmarks, notebooks, generators, build tooling, CI automation or Python runtime/package dependencies. Use Rust, Atto, shell or declarative tooling.

## Governance and qualification

Use pull requests, identify AI model/flavor in commits and PR metadata, preserve repository access boundaries and require review before merging. Verify licensing before redistribution. Publish reproducible evidence and distinguish failed, unsupported and unexecuted tests. Do not claim production readiness without evidence.

## Roadmap

1. Establish the repository catalog and normative architecture.
2. Document Rust reference implementations as they become available.
3. Publish conformance and formal verification evidence.
4. Expand Atto-native implementations and examples.
5. Maintain versioned documentation and compatibility information.
