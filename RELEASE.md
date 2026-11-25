# 0.1.7

- No archive folder (NUU Flint Task 1362). `folders:` has no `Mesh/Archive/` entry. The README names only the folder `Mesh/Memories/`. A memory moves to `log` with its `state` field and stays in its folder.
- The shard installs no dashboard (NUU Flint Task 1375). `install:` has no entry for `Mesh/(Dashboard) Memories.md`, and the payload `install/inst-mem-memories_dashboard.md` is deleted. An install of this version deletes an installed `(Dashboard) Memories.md` that has no change. A changed copy stays, and the lock record stops listing it. No init, skill, workflow, template, or knowledge file names the dashboard now.

# 0.1.5

- One workflow for each mode (NUU Orbh Task 748). `wkfl-mem-consolidate` has `> [!headless]` callouts in its stages, and `init-mem` has a `# Headless` section. `hwkfl-mem-consolidate` and `hinit-mem` are deleted. A headless session loads the shard with `flint shard start mem`.

# 0.1.4

- The dependency on the Flint shard accepts any version (`"@nuucognition/flint": ""`), so the shard works with Flint 0.3.x and with Flint 0.4.0 (NUU Flint Task 1129).

# 0.1.3

- `otmp-mem-memory.md` (the note template) uses Templater syntax: `<% crypto.randomUUID() %>` for the id and `<% tp.date.now("YYYY-MM-DD") %>` for the dates. Before, it held `{{uuid}}` and `{{date}}`. Templater does not resolve them, and an older CLI stamped one fixed id and one fixed date into the installed copy. So every memory made from that copy had the same id.
- The note template points to the current agent template `tmp-mem-memory-v0.1` and holds no fixed id or date.
- It installs with `mode: force`. A CLI of NUU Flint Task 1055 replaces an unchanged copy, and keeps a changed copy with the next command `flint shard reinstall <alias> --replace-note-templates`.

---

# 0.1.0

- Initial shard scaffold
