# Graph Report - lo-action-bar  (2026-11-18)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 16 nodes · 17 edges · 2 communities (1 shown, 1 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `132d4ab9`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1

## God Nodes (most connected - your core abstractions)
1. `FakeElement` - 6 edges
2. `buttonsUnder()` - 3 edges
3. `runtime()` - 2 edges
4. `DENIED_ACTION_IDS` - 1 edges
5. `HTML` - 1 edges
6. `MALFORMED_ACTION_IDS` - 1 edges
7. `SCRIPT` - 1 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Import Cycles
- None detected.

## Communities (2 total, 1 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.20
Nodes (5): buttonsUnder(), DENIED_ACTION_IDS, HTML, MALFORMED_ACTION_IDS, SCRIPT

## Knowledge Gaps
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `FakeElement` connect `Community 1` to `Community 0`?**
  _High betweenness centrality (0.476) - this node is a cross-community bridge._