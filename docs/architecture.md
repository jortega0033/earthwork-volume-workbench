# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `earthwork_volume_workbench/server.py` | EV-01 | Loopback entry point and static resource allowlist. |
| `earthwork_volume_workbench/surfaces.py` | EV-01 | Define exact surface and triangle inputs. |
| `earthwork_volume_workbench/overlay.py` | EV-02 | Build the exact triangle overlay. |
| `earthwork_volume_workbench/volume.py` | EV-03 | Integrate separate cut and fill. |
| `earthwork_volume_workbench/oracle.py` | EV-04 | Compare independent volume fixtures. |
| `earthwork_volume_workbench/browser.py` | EV-05 | Build surface and quantity inspection. |
| `earthwork_volume_workbench/verification.py` | EV-06 | Verify offline restart and export. |

The input module freezes data shapes used by the engine. The reference code in tests reads those shapes and computes expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
