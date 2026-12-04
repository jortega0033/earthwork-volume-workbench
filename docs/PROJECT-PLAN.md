# Earthwork Volume Workbench

Phase 1 of [the program](https://github.com/jortega0033/earthwork-volume-workbench/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Compare grades with different triangle grids | Overlay both surfaces exactly | Flipping a diagonal leaves volume unchanged |
| See mixed cut and fill | Split overlap cells at zero height difference | The tilted example has one half cubic metre in each |
| Keep a quantity record | Store both revision keys and exact cut and fill | Reopened results match the download |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and computed runs. A reopened result keeps the input revision and exact output.

Phase 1 accepts two rational 2.5D surfaces over the same rectangular footprint and at most 400 triangles per surface. Each surface has one height per horizontal coordinate. Use entered geometry and reference fixtures.

### Core method

1. Validate rational input triangles with positive plan area, non-overlapping interiors and complete coverage of the footprint. A shared mesh edge must agree in height at both ends. Retain source IDs when inputs fail.
2. Intersect pairs of triangles in plan coordinates with exact half-plane clipping. Interpolate both affine heights on each overlap polygon. Clip the overlap by the line where proposed minus existing height is zero, keeping positive and negative pieces separate.
3. Triangulate each convex overlap piece. Integrate affine height difference as area times the mean of its values at the three corners. Add positive values to fill and absolute negative values to cut. Independently check total overlay area and signed fill minus cut against a separate integral of each input surface.

### Data contracts

- A surface revision holds a rational footprint and triangles with three x, y, z rational pairs and stable IDs.
- A volume run stores exact cut and fill, signed net, source pair and overlay cells with their source triangle IDs.

### Local workflow and failure boundaries

Open the tilted fixture, inspect where the regions change sign and export the two half-cubic-metre volumes. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. A 3 m by 2 m footprint with proposed surface 1 m above existing has six cubic metres fill and zero cut.
2. Over x from zero to two and y from zero to one, difference x minus one gives exactly one half cubic metre cut and one half fill. Splitting along the other diagonal gives the same answer.
3. Two triangles sharing an edge but giving different heights at a shared endpoint reject both source IDs.

Match exact cut and fill on 240 reference scenes, including the half-cubic-metre cut and fill fixture. Retriangulating either planar surface leaves totals unchanged.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/earthwork-volume-workbench/issues/1) lists the finish line. Estimated effort is 78 engineer hours.

1. Match exact cut and fill on 240 reference scenes, including the half-cubic-metre cut and fill fixture. Retriangulating either planar surface leaves totals unchanged.
2. Verify complete overlay coverage and signed volume balance. Reject gaps, overlapping triangles and height jumps with the source IDs.
3. In offline Chrome, inspect the zero-height cut line, save the two-surface revision, restart and export the same rational totals.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 EV-01 Define exact surface and triangle inputs | The current scaffold | 13 |
| 2 | #3 EV-02 Build the exact triangle overlay | #2 EV-01 | 13 |
| 3 | #4 EV-03 Integrate separate cut and fill | #3 EV-02 | 13 |
| 4 | #5 EV-04 Compare independent volume fixtures | #2 EV-01 | 13 |
| 5 | #6 EV-05 Build surface and quantity inspection | #4 EV-03 | 13 |
| 6 | #7 EV-06 Verify offline restart and export | #5 EV-04, #6 EV-05 | 13 |

Freeze the input format in EV-01. The engine follows EV-02 and EV-03. The reference work in EV-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
