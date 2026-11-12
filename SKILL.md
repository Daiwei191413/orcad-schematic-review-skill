---
name: orcad-schematic-review-skill
description: Review OrCAD Capture schematics with versioned evidence, native ERC and netlist results, device datasheets, and endpoint-level connectivity comparison. Use for schematic audits, ECO reviews, power/reset/clock/boot checks, connector and protection checks, or when a Capture design needs actionable findings without silently changing the source.
---

# OrCAD Schematic Review

Perform a read-only review unless the user explicitly authorizes edits. Preserve the original Capture project and work from a D-drive copy.

## Establish evidence

1. Record the DSN/project path, variant, page set, library paths, Capture version, and revision identifier.
2. Collect current ERC output and netlist-generation logs. Do not infer a clean ERC from a successful export.
3. Obtain exact manufacturer part numbers and authoritative datasheet revisions for critical devices.
4. Record unavailable sheets, hierarchical blocks, models, libraries, or documents as scope limitations.

## Review in passes

Follow `references/review-method.md`:

1. structural completeness and annotation;
2. endpoint-level connectivity and intentional no-connects;
3. power, ground, sequencing, reset, clock, and boot straps;
4. interface levels, pull states, protection, terminations, and connector pinout;
5. decoupling, current paths, component ratings, tolerances, and derating;
6. test, programming, debug, DNP, and assembly variants.

Use `scripts/netlist_diff.py` when two normalized connection exports are available. Treat its result as a connectivity delta, not an electrical verdict.

## Write findings

Use `assets/finding-template.md`. Every finding must name the page/device/pin/net location, observed evidence, applicable source, likely impact, confidence, recommendation, and owner. Mark uncertain statements as hypotheses and say what would confirm them.

Do not invent component limits, pin functions, register behavior, or absolute maximum ratings. When authoritative evidence is missing, report the review as incomplete.

