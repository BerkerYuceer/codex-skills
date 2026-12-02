---
name: zbrush-desktop
description: Plan and verify ZBrush desktop sculpting, SubTool management, retopology, and mesh export. Use for ZBrush 2021 ZScript or ZBrush 2026 Python automation and Blender or game engine handoffs.
---
# ZBrush desktop

- Confirm the running ZBrush version and the active project, Tool, and SubTool before giving version-specific steps or automating the UI.
- Preserve a high-resolution source copy. Split major parts into named SubTools, block out at low resolution, and raise subdivision as silhouette and forms settle. Use DynaMesh for exploratory topology changes on a copy and ZRemesher when a cleaner base mesh is needed. For detail transfer, subdivide the new mesh and project from the source in stages. Inspect thin surfaces, seams, and overlapping parts after projection.
- Agree on the downstream format, scale, axes, and expected SubTools before export. Export to a separate directory. Reimport one exported mesh in the destination and inspect orientation, bounds, normals, UVs when required, and detail transfer before batch export.
- In 2021 use ZScript for native automation. Record the relevant action in that version or verify control paths against its local ZScript help. Guard UI operations against missing controls and unexpected selection.
- In 2026.2.1 use Maxon's in-app Python runtime where its SDK covers the operation, or use ZScript for existing macros. Check the app's SDK examples and test on a disposable copy before running against working assets. Use full output paths and verify each expected output file.

[Maxon Python SDK](https://developers.maxon.net/docs/zbrush/py/2026_1_0/) · [ZBrush release history](https://help.maxon.net/zbr/en-us/Content/html/features/whats-new-in-zbrush/zbrush-whats-new.html)
