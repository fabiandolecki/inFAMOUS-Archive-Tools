# inFAMOUS · Archive Tools

Inspect archives and identify resources for BCUS98119. Start with [xpp_tool.py](tools/xpp_tool.py) and the [map research log](https://github.com/fabiandolecki/inFAMOUS-Map-Progress).

## Scope

This snapshot preserves the original tools and tests layout. Shared Python imports are copied into tools. Some scripts depend on local project settings, staged files, Blender or capture data excluded from Git. Review paths before running scripts that write files.

## Primary tools

- [archive_read_correlator.py](tools/archive_read_correlator.py)
- [compare_disc_archives.py](tools/compare_disc_archives.py)
- [inspect_disc.py](tools/inspect_disc.py)
- [inspect_game.py](tools/inspect_game.py)
- [inspect_mission_samples.py](tools/inspect_mission_samples.py)
- [probe_resources.py](tools/probe_resources.py)
- [resource_identification.py](tools/resource_identification.py)
- [trace_archive_requests.py](tools/trace_archive_requests.py)
- [xpp_tool.py](tools/xpp_tool.py)

## Local setup

Open PowerShell in the repository root. Create a Python environment with `python -m venv .venv` and activate it with `.\.venv\Scripts\Activate.ps1`. Check the imports of the selected script for optional libraries. Blender scripts require Blender’s Python environment. Keep local inputs in the relative staging layout expected by each script. Generated reports, exports and game data stay outside Git.
