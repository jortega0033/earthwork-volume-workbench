# Earthwork Volume Workbench

Construction earthwork volume comparison. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8836/ in Chrome.

    python -m earthwork_volume_workbench serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline cut-and-fill volume engine from overlapping surface triangles and exact integration through larger meshes, traced breaks and reproducible quantity revisions. Write the surface comparison and fixture reference locally.

**Score.** Count incorrect rational cut and fill totals, invalid surface decisions and triangulation-invariance failures. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Compute exact cut and fill over two triangulated surfaces. Match exact cut and fill on 240 reference scenes, including the half-cubic-metre cut and fill fixture. Retriangulating either planar surface leaves totals unchanged. | 78 | [#1](https://github.com/jortega0033/earthwork-volume-workbench/issues/1) |
| 2 | Larger indexed overlays. Sixty larger meshes agree with a full pair scan. | 85 | [#9](https://github.com/jortega0033/earthwork-volume-workbench/issues/9) |
| 3 | Variable footprint boundaries. Fifty clipped boundary plans conserve reference area. | 87 | [#10](https://github.com/jortega0033/earthwork-volume-workbench/issues/10) |
| 4 | Declared grade breaks. Sixty break-line fixtures reproduce exact side volumes. | 88 | [#11](https://github.com/jortega0033/earthwork-volume-workbench/issues/11) |
| 5 | Revision comparison. One hundred changed surfaces account for each cell delta. | 89 | [#12](https://github.com/jortega0033/earthwork-volume-workbench/issues/12) |
| 6 | Field quantity bundles. Thirty multi-surface reports reproduce every exported total from pinned inputs. | 90 | [#13](https://github.com/jortega0033/earthwork-volume-workbench/issues/13) |

Phase 1 is estimated at 78 engineer hours. The full program is estimated at 517 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/earthwork-volume-workbench/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
