# LOG — Hold Still A Minute!

Newest entry first.

## 2026-11-27 23:50 — TASK.md owners
- Did: [Rangga] Reassigned Phase 0 owners: T-007, T-008, T-010 to T-014 → Rangga; T-009 (itch.io upload) → Asher.
- Decisions: [Rangga] Owners confirmed by the team lead; removed the "owner mapping assumed" question from TASK.md.
- Problems / fixes: [Rangga] None.
- Next: [Rangga] T-007, confirm Godot 4.7.2.stable on every team machine.

## 2026-11-27 23:45 — T-006 CREDITS.md
- Did: [Rangga] Added an empty CREDITS.md (title only) in the repo root.
- Decisions: [Rangga] Entries get added as each asset comes in (PRD section 6); it feeds the in-game credits and the itch.io page.
- Problems / fixes: [Rangga] None.
- Next: [Rangga] Today's setup tasks are done. Remaining Phase 0: T-007 to T-013 (team), then T-014 done-checks (Larry).

## 2026-11-27 23:40 — T-004 / T-005 Web export
- Did: [Rangga] Set the project renderer to Compatibility, added an empty main scene (levels/boot.tscn: one Label), added a "Web" export preset (export_presets.cfg → build/web/index.html), exported headless with Godot 4.7.2 (`--headless --export-release "Web"`, exit 0), served build/web on a local server and opened it in a browser.
- Decisions: [Rangga] **Renderer = Compatibility** (`rendering/renderer/rendering_method="gl_compatibility"`) for the whole project, not only web. Source: Godot 4.7 docs "Exporting for the Web": web targets WebGL 2.0 only, via Compatibility; Forward+/Mobile are not supported on web. Developing in Compatibility from day 1 so effects don't break late (PRD section 7).
- Decisions: [Rangga] Web preset uses single-threaded export (`variant/thread_support=false`), the docs' default and preferred option; works on itch.io without cross-origin isolation headers.
- Decisions: [Rangga] Added .claude/launch.json ("web-build": python http.server on port 8060 serving build/web) for local web testing.
- Result: [Rangga] Build loads; browser console: "OpenGL ES 3.0 (WebGL 2.0) - Compatibility", "single-threaded", no errors. Label renders.
- Problems / fixes: [Rangga] Export templates were not installed and the editor was open; Rangga installed templates 4.7.2 and closed the editor first.
- Next: [Rangga] T-006, CREDITS.md. itch.io upload is T-009 (Salman).

## 2026-11-27 23:06 — T-003 PLAN / TASK / LOG
- Did: [Rangga] Created PLAN.md (phases 0–5 from PRD section 8, Phase 0 CURRENT), TASK.md (Phase 0 tasks with owners) and LOG.md.
- Decisions: [Rangga] Pinned Godot 4.7.2.stable in PLAN.md (the installed version). Owner-to-role mapping in TASK.md is provisional until the team confirms.
- Problems / fixes: [Rangga] LOG.md did not exist during T-001 and T-002; their entries below were added now.
- Next: [Rangga] T-004, web export renderer and empty-scene HTML5 export.

## 2026-11-27 23:00 — T-002 .gitignore
- Did: [Rangga] Kept Godot's generated .gitignore (.godot/, /android/) and added *.translation, /build/ and OS files.
- Decisions: [Rangga] Ignore list follows the Godot 4.7 docs, "Version control systems": .godot/ and *.translation. export_presets.cfg stays committed (docs: 4.1+ keeps credentials out of it). Exports go to /build/, which is ignored.
- Problems / fixes: [Rangga] Folder is not a git repo yet, so ignore rules are untested (see T-008).
- Next: [Rangga] T-003.

## 2026-11-27 22:55 — T-001 Project and folders
- Did: [Rangga] Confirmed the Godot 4.7.2 project (project.godot) is valid via the Godot MCP. Created camera/, shaders/, scoring/, player/, game/, dialogue/, jobs/, chapters/, characters/, art/, ui/, levels/, audio/, data/dialogue/, each with a .gitkeep so git keeps empty folders.
- Decisions: [Rangga] Project currently uses Forward Plus; renderer to be decided in T-004 from the docs.
- Problems / fixes: [Rangga] project config/name is "holdstillaminute"; may rename to "Hold Still A Minute!".
- Next: [Rangga] T-002.
