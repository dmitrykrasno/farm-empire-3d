# Farm Empire 3D — Project instructions

## Resume work
Read this file, README.md, CHANGELOG.md and ROADMAP.md before making changes. Inspect index.html and the latest versioned archive; verify their version and resolve discrepancies before editing. Do not assume chat history is available. Treat the user's current instructions as authoritative.

## Product
Develop a simple browser-based farming and automation game: collect crops, earn money, hire workers, build and expand production. Prioritize iPad touch controls, desktop controls, performance and clear visuals. Baseline v0.4 is a standalone HTML game with browser autosave and JSON import/export. Planned v0.5 introduces Three.js; do not treat planned features as implemented.

## Development and releases
- Preserve working mechanics unless the user requests changes. Keep code maintainable and separate game state, rendering and input where practical.
- Use incremental versions (v0.5, v0.6, etc.; patch versions for fixes). Keep the version visible in the game and documentation.
- Maintain backward compatibility with v0.4 saves where practical; use explicit save schema versions and migrations. Never silently erase progress. Confirm destructive resets.
- Check JavaScript syntax and test gameplay, controls, saving/loading, import/export and regression behavior. Test iPad/Safari when available; explicitly report untested platforms and limitations. Do not claim tests were run when they were not.
- Before release, preserve the previous versioned archive. Create a new complete FarmEmpire-vX.Y.zip containing source and documentation, including these instructions. Keep index.html as the latest release entry point; update README.md, CHANGELOG.md and ROADMAP.md. Never delete prior archives without explicit approval.
- Store release artifacts in Google Drive / ChatGPT Project / Farm Empire 3D. Verify successful uploads. If in-place editing is unavailable, use a clearly versioned new file and document which is current; do not silently overwrite or create ambiguous duplicates. Report any upload failure.
- Keep game progress separate from source code; use browser storage and portable JSON backups. Google Drive is source storage, not a game hosting service.
- At handoff, report version, changes, tests, known issues, saved files and next steps. Record decisions affecting future work in documentation. Ask before major architectural changes or destructive operations.
