# GIRE — Grid Intelligence & Resilience Engine

A terminal-inspired engineering website for the GIRE project by Tilil Engineering Group.

**Live preview:** Enable GitHub Pages from the repository's `main` branch and root folder.

## Design

The interface borrows from terminal and BBS-era software while presenting modern engineering content:
- Dark graphite/forest palette, monospaced system labels and restrained lime/cyan accents.
- Synthetic distribution feeder visualisation with selectable network elements.
- Network explorer with topology, equipment, evidence and data-quality views.
- Scenario switcher for illustrative feeder segment loading.
- Rust architecture map and a local command-console interaction.

## Important scope boundary

This is a static, frontend-only design prototype. It has no backend, SCADA/OMS/GIS/AMI connection, live telemetry, engineering solver execution, or operational controls. Network diagrams and analysis values are illustrative synthetic data. GIRE's engineering posture is advisory-first; protection, interlocks, utility procedures and human authority remain outside agent control.

## Run locally

Open `index.html` in a browser, or serve the repository root with any static HTTP server.

No build step or package installation is required.

## Source engineering project

The production engineering workspace is maintained separately in [KigHeart/GIRE](https://github.com/KigHeart/GIRE).
