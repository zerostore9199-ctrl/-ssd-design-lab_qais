# ADR-0001: Store UML Diagrams as Editable Source and PNG

- **Status:** Accepted
- **Date:** 2026-12-21

## Context
The diagrams must be easy to view in GitHub and remain editable for later changes.

## Decision
Store each UML diagram as a diagrams.net `.drawio` source file and a PNG export.

## Consequences
- PNG exports allow quick viewing in GitHub.
- The source files preserve editable diagram structure.
- Both formats should be updated together when a diagram changes.
