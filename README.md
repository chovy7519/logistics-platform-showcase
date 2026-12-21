# Urban Logistics Calculation & Visualization Platform — Showcase

> [!NOTE]
> **Public Showcase & Live Demo.** The full source code is maintained in a **private repository**. You can try the live frontend directly in your browser below.

**Live Demo:** **[https://city-logistics-platform.app.workbuddy.host/](https://city-logistics-platform.app.workbuddy.host/)**

## Positioning

**「可编辑的现状信息底板 + 本地块规划模拟器」** — a pure frontend planning workflow platform designed for urban logistics studies: arrange baseline nodes/flows/road networks on a map, draw parks and functional zones, calculate transparent demand ledgers, compare planning scenarios, and export report-ready evidence. *(Works for any city; includes a sample municipal scenario.)*

## Core Modules

| Module | Capability |
| --- | --- |
| **Workspace & Gateways** | Define study area boundary and interactively place/drag boundary gateways (human-specified, not guessed). |
| **Logistics Nodes** | Hierarchical taxonomy (gateway / hub / tier-1 & tier-2 nodes / last-mile demand / external sources) with search, batch import & map drag. |
| **Parcels & Functional Zones** | Draw logistics park and functional-zone polygons directly on the map with automatic area and scale calculation. |
| **Freight Flows** | Cargo-type & mode-based flow entry, visibility diagnostics (*why hidden + how to fix*), and real-alignment rail mileage. |
| **Road Network Editor** | Load built-in OSM network or hand-draw segments with snapping; edits immediately propagate to all shortest-path calculations. |
| **Traffic Simulation** | Shortest-path & multi-modal routing reporting both highway and rail/waterway distances per segment. |
| **Scenario Comparison** | Switch & compare Existing / Under-Construction / Planned scenarios with scale checks, network validation & siting coverage. |
| **Display Panel** | Registry-driven map annotations (`Auto / Always / Hide`) plus one-click clean-map export mode. |
| **Deliverables Export** | Map snapshots, charts, and traceable parameter basis tables. |

## Three Calculation Principles

1. **Three Separate Ledgers (三本账)**: Gateway throughput (incl. transit) vs. through-transit vs. *local city demand* — only local city demand drives park & warehouse sizing.
2. **Cargo-Type Decomposition (分货类)**: Open configurable categories (container / dry bulk / cold chain / express parcel / other) with independent parameters.
3. **Traceable Parameters (参数可追溯)**: Every parameter carries its provenance (code clause / empirical value / measured data / user override) and exports into an auditable basis table.

## Architecture Overview

```mermaid
flowchart TD
    Base["Baseline Layer (底板层)<br/>Nodes · Freight Flows · Editable OSM Road Graph"]
    Site["Site Layer (地块层)<br/>Park Polygons · Functional Zones · Sizing Formulas"]
    Eval["Evaluation Layer (论证层)<br/>Multi-modal Routing · Coverage · Scenario Comparison · Basis Tables"]
    Persist["Local Persistence<br/>localStorage 3-slot (Current · Prev Backup · Pre-Op Snapshot)"]
    Map["Leaflet 1.9 Map Canvas (Tianditu key stored locally, never committed)"]

    Base --> Site --> Eval --> Map
    Base --> Persist
    Eval --> Persist
```

## Tech Stack

- `React 18` · `TypeScript` · `Vite 5` · `Leaflet 1.9` · `zustand` + `zundo` (undo/redo history)
- **Pure Frontend / Local-First**: No backend required; user API keys (e.g., Tianditu) remain strictly in browser local storage.

## Feedback & Inquiries

Try the [Live Demo](https://city-logistics-platform.app.workbuddy.host/), or open an Issue here for workflow questions and portfolio walkthroughs.
