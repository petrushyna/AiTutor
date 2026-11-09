# Rules of engagement for coding agents

## Definition of done, every ticket

The named files exist at the named paths; the stated tests pass; `pytest tests/unit`
runs offline, downloads nothing and finishes under 60 seconds; no new top-level
package; no new runtime dependency beyond the ones the ticket lists.

## Module layout

```
aitutor/
  contracts/        # EXT-01 — pure data types + JSON Schema, no I/O, no sibling imports
  registry/         # EXT-02, EXT-03, EXT-07 — loading, validating, versioning inventories
  mapping/          # EXT-04 — detector label -> RuleId, per domain, versioned
  detectors/        # EXT-05, EXT-06, EXT-08, EXT-09 — one module per implementation
  evaluation/       # EXT-10 .. EXT-13
  gates/            # EXT-14, EXT-15
domains/            # data, not code — one directory per tutor domain
  en-grammar/       competences.json  errors.json  map.json  profile.json  LICENCE.md
tests/
  unit/             # no network, no model downloads, deterministic
  integration/      # marked, skipped by default
```

## Test policy

Unit tests never touch the network, never download a model and never call an LLM.
Anything needing a running LanguageTool server or an NLP pipeline goes in
`tests/integration` behind a marker. Fixtures live beside the tests; a fixture
containing real pupil text is a privacy incident, so use synthetic sentences.

## Escalate rather than decide

Stop and report instead of doing any of these:

- changing a type in `aitutor/contracts/` (EXT-01's territory; it breaks every ticket in flight)
- inventing a `RuleId`, a competence, or a mapping entry not derivable from the source data
- adding a fallback that silently substitutes one rule for another, or a default confidence value
- widening `ComparisonKind` with an implementation
- committing any file whose licence is unknown

## Determinism

Same input, same inventory version, same output — including the ordering of
serialised collections. Sort before writing. A test that passes intermittently
is a failing test.

## No pupil-facing text

No ticket here writes an explanation shown to a learner. Explanations are
teacher-validated content and generating them is outside this workstream.

## Commit boundary

One ticket, one branch, one pull request. If a ticket cannot be completed without
touching another ticket's files, say so in the pull request rather than editing them.
