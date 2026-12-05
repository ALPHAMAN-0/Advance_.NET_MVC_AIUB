---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this repository were not written down, so the reasons behind the current design are hard to recover. The seven applications are small, but their structure and technical choices are visible only in the code. How should decisions be recorded so they stay next to the code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed in the same commit (or pull request) as the code change, and has a known structure that records the options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new readers can see why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change that alters the architecture includes a new ADR in the same commit (or pull request), and the [ADR index](README.md) lists every record.

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. It was written on 2026-12-05, the date of the commit that first added the `docs/` folder (`8082cfe`). It was converted to MADR on 2026-12-06. Decisions made before this record were backfilled from the code on 2026-12-05. See the [ADR index](README.md). MADR: https://adr.github.io/madr/
