# Repository Intelligence Knowledge Base (RIKB)

This directory is the canonical repository intelligence store for this project.

It is maintained by AI-assisted repository intelligence workflows and contains both human-readable reports and machine-readable structured knowledge.

## Start Here

- [Executive Summary](reports/executive-summary.md)
- [Repository Intelligence](reports/repository-intelligence.md)
- [Engineering Dashboard](reports/engineering-dashboard.md)

## Core Structured Artifacts

- [Manifest](manifest.yaml)
- [Index](index.yaml)
- [Retrieval Policy](retrieval-policy.yaml)
- [Path Policy](path-policy.yaml)
- [Repository Entity](entities/repository.yaml)
- [Findings](findings/findings.yaml)
- [Next Actions](remediation/next-actions.yaml)

## Retrieval

Use task-proportional retrieval by default. Start with [Index](index.yaml), load [Path Policy](path-policy.yaml) only when path resolution or portability matters, and select a small number of relevant indexed artifacts before expanding. Full scans are reserved for refreshes, rebuilds, audits, schema or ontology changes, explicit full-analysis requests, or proven targeted-retrieval failure. See [Retrieval Policy](retrieval-policy.yaml).

## Path Portability

Active RIKB metadata uses runtime anchors and repo-relative paths. The repository root is represented as `${runtime:repo_root}` rather than a stored local absolute path. See [Path Policy](path-policy.yaml).

