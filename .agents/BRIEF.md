# Brief: garmin-connector

Garmin watch <-> Linux over USB (MTP): CLI plus a local web dashboard for device status, file browsing, file
changes and course upload. Spec-driven: `specs/` is the single source of truth. `main` holds specs only, no code yet.

## Map
```text
garmin-connector/
├── specs/README.md          working agreement and reading order; start here
├── specs/constitution.md    purpose, capabilities, scope, architecture; changes rarely
├── specs/tech-stack.md      the only place for technology choices (Go, no third-party deps)
├── specs/core/              device discovery, status, filesystem specs
├── specs/cli/               command specs
├── specs/gui/               web dashboard specs
├── specs/adrs/              decision records
├── specs/workflows/         regeneration and fact-change cascade procedures
├── specs/templates/         spec-template.md for every new spec
└── .agents/skills/garmin-connector-specs   repo skill: reading order and commands
```

## Check
None on `main` yet (no code). Once code lands under `cmd/` and `internal/`: `go test ./...`.

## Do not edit
1. `cmd/`, `internal/` (when present): generated from `specs/`; change the spec first.

## Rules
1. A change request is an edit to `specs/` and stops there for review; implement later in one pass.
2. Specs stay tech-stack agnostic; a changed fact triggers `specs/workflows/fact-change-cascade.md`.
3. MTP writes go through GIO (`gio`); writing through FUSE fails with Errno 95.
