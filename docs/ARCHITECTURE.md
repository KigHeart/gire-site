# GIRE site — prototype architecture

## Purpose

Communicate the engineering substance of GIRE through a distinctive terminal-inspired web experience. This repository is a presentation prototype, not the grid-engineering runtime.

## Current frontend

- `index.html`: self-contained static application (HTML, CSS and JavaScript).
- No runtime dependencies or bundler.
- Google Fonts are progressively enhanced; system fallbacks remain available.
- Interactions are local-only: network node selection, explorer tabs, synthetic scenario switcher and command console.

## Information architecture

1. Hero: GIRE identity and synthetic feeder diagram.
2. Network explorer: topology, equipment, evidence and data-quality concepts.
3. Engineering systems: capabilities and crate responsibilities.
4. Analysis lab: scenario comparison using explicitly synthetic values.
5. Architecture: Rust workspace layers and typed-domain principles.
6. Console: local help/status/topology/evidence/authority/crates commands.

## Trust and safety constraints

- Never label demo data as live data.
- Never imply a connection to a utility or operational control network.
- Never offer switching, protection or SCADA write operations.
- Preserve explicit unknown states rather than converting missing information into an assumed open/closed state.
- Mark numerical examples as illustrative unless produced by a validated solver from traceable inputs.

## Next engineering steps

1. Replace hardcoded sample network with a versioned, documented JSON fixture.
2. Add an explicit schema and provenance metadata for each fixture element.
3. Build a read-only API adapter only after the domain contract is stable.
4. Render solver results with convergence diagnostics and input revision identifiers.
5. Add accessible keyboard navigation, reduced-motion mode and automated browser tests.
6. Keep the authority boundary outside the frontend and enforce it in the backend/runtime.
