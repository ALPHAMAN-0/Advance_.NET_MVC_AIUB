# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the date this record was written.

## Context

The repository holds seven ASP.NET Core applications. Their structure and technical choices are visible only in the code. A future reader cannot tell why a choice was made without a written record. Decisions also change over time, and the reasons should stay with them.

## Decision

We record architecture decisions as Architecture Decision Records in `docs/adr/`, using the Nygard format. Each ADR is one short Markdown file with a number, a status and a date. An accepted ADR is never rewritten. A later decision supersedes it.

## Alternatives Considered

### Alternative 1: No written decisions, only code and comments
- **Pros**: No extra files to keep up to date.
- **Cons**: Reasons are lost. Readers must guess from the code.
- **Why not**: The repository is a teaching set, and the reasons for each choice are part of what it teaches (inferred).

### Alternative 2: One long architecture document
- **Pros**: All decisions in one place.
- **Cons**: Hard to link to and hard to change one decision without editing the rest.
- **Why not**: Each decision needs its own status and history. (inferred)

## Consequences

### Positive
- Reasons for the main choices are written down next to the code.
- Each decision can be linked from the arc42 documents and the requirements matrix.

### Negative
- Someone must write a new ADR for each new decision.

### Risks
- ADRs can go stale if no one updates them. The docs rules in `docs/README.md` say a new decision gets a new ADR, and the reviewer checks that rule.
