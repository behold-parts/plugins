---
name: version-control
description: Save, compare, undo, restore and fork versions of a Behold project. Use when the person says undo, go back, what changed or keep this one, and whenever a finished change is saved as a version.
---

# Behold versions

A version is a saved point in a project, numbered for the person ("version 3"). `commit` makes one; so do a restore, and an approval of files not saved yet. A local Git commit doesn't. This skill comes with the plugin `behold`, as `behold:version-control`.

## A token, an id and a number

- **`revision`** names the files as they are now (`source_read`, `files_list`, the reply of your last write). A write takes it as `expected_revision`. Every write gives a new one and keeps the old: `files_read {path, revision}` reads any earlier one.
- **A version's id** names a saved version (`revisions_list`, `commit`'s `revision_id`). `revision_get`, `revision_diff`, `revision_restore` and `project_fork` take it. The newest version's is `head_revision_id`, which `commit`, `deploy` and `revision_restore` take as `expected_head` (null before the first). `files_read` doesn't take it: give it that version's `source_revision`.
- **The number** is what the person sees. Say that, never an id or a hash.

`commit` saves history. `deploy` approves a version for printing (the `review-loop` skill, 8).

On `revision_conflict`, read again and reconcile the other change; do not merely substitute the new token into the old write.

## Save a version

1. Build, check and look first (the `review-loop` skill).
2. Compare before you save: `diff` the last version's build with the new one, for parameters, sizes, findings and the picture. A first version has nothing to compare with; say so.
3. `commit {slug, build, message, expected_revision, expected_head}` when a change is finished or the person asks for it, not at every step. Add a `request_id` when you may have to repeat the call: the same id with the same arguments returns the first result.
4. A version may keep check errors. Name them, and don't offer it for approval.
5. It saves the files as they are, with what others wrote since the last version. `parts_changed` in `revisions_list` shows it. When somebody else's change goes in with yours, tell the person whose and what.

The message starts with a verb and names the change, and the reason when it helps: `Enlarge mounting bore to 8 mm for clearance`, `Move cable exit away from mounting screws`. Under 80 characters reads best; 200 is the most. No passwords, invite links or private details.

When the files have changed since the last version (`dirty`), somebody's work is unfinished: never silently discard it. Build and check it, and offer to save it as a version, or try your own idea in a quick test.

## Undo, and go back

- **"Undo that":** put back only what you changed. Read those files as they were before it: `files_read {path, revision}`, with the revision before your write in `files_history`, or the `source_revision` of the version before the one that has your change (`revisions_list`). Write those lines back with `files_write`, leave what others changed, then build, check and commit.
- **"Go back to version 3":** `revision_restore` puts the whole project back and takes everybody's changes since with it. So look first: `revision_diff` that version with the newest, and `files_history` for what nobody has saved yet. If somebody else's change would go, name it and ask. Then restore with a message, `Restore version 3: <reason>`. It adds a new version with the old one's exact files, and the versions between stay. A version saved without a README leaves the project's current one (`readme_kept`). Its build and check are history: build again with the parameters and profile the reply gives, check it and look before it is approved.
- **An earlier try of one module of an assembly:** the `assemblies` skill, "One module at a time".

## Try another approach

Make a quick test with a copy of the source (the `projects` skill). `project_fork` is for a copy the person wants to keep as a project of its own, or of a project shared with them: from a version's id into a new slug, with `expected_absent: true` and a message, `Try <alternative> from version 3`. A fork carries the files and where they came from, not the comments, the people it is shared with or an approval. Changing it doesn't change the original, and nothing merges back. Say which of the two you are working in.

## Say what changed

`revisions_list` gives each version's number, author, time, message and changed parts; `revision_get` one version with its check; `revision_diff` the exact source, parameters, sizes and findings of two (`visual: true` adds the picture). Give changed sizes in mm and volumes in mm³. What an old version has no record of is "unavailable", not a clean check. When the engine or the print profile changed too, keep that apart from the design's own change.
