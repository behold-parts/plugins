---
name: review-loop
description: The evidence that ends every Behold design change - build, check, the six-view sheet, measurements, a comparison with the last version, resolved comments and a saved version. Use after any change to a Behold part or assembly, when working on comments the person left in the app, when they want it printed or approved, name their printer, or ask whether it will hold.
---

# Behold review loop

A build that succeeds is not a design that is right. Every change ends with this loop, and the person hears what was checked, not just that it built.

## 1. Read before editing

- `project_get {slug}`: the README intent, last built parameters and print profile, last build and check, last deploy (the approved version), open note count, the guide of the latest build (steps, parts no step places, steps missing words), linked copies from other projects (`uses`, each with its status), and whether the project is protected.
- `pins_list {slug}` and look at the open notes. In the app these are comments: say comment to the person. A face pin carries its point, camera, author and the build it was left on; a pin-less note has no spatial anchor. A note the person left on a step of the guide carries `step` (its number in that build's guide) and `step_adds` (what that step adds): read the step with `guide_read {slug, build}` or look at it with `guide_render {slug, build, step}` before changing anything. To leave one yourself, `note_create {step}`.
- `schema` before choosing features or queries you haven't used in this conversation.
- `source_read {slug}`: the exact source and its `revision`, the token the write needs.

## 2. Edit and build

Before you write the part, work out from the request what it should come to: its size, how many bodies, its volume and how many faces. Write those numbers down. After it builds, compare them with the reply's `bodies` (a row for each body, with `bounding_box_mm`, `volume_mm3` and `faces`), and find out why when one differs, before you look at the picture. Where the request gives no size, pick sizes that all differ clearly, and say which you picked.

Pick the edges to round or chamfer from the finished body: after `const whole = f.union(a, b)` write `whole.body().edges()`, then filter. In a project at semantics level 1, `whole.edges()` is only where the pieces of that last union meet.

- `files_write {slug, changes: [{path, edits}], expected_revision}` sends only the lines you change; `source_write` replaces a whole file. On `revision_conflict`, read again and reconcile the other change; don't just retry with the new token.
- `build {slug, params?, profile?}`. Fix every source, feature and query error and build again. The reply has the build id, regeneration hash, geometry fidelity, compact body metrics, grouped findings, artifact links (3MF, STL, GLB, STEP when available) and a six-view image. `detail: true` adds the full metrics and face index.
- A parameter slider in the app is a local preview. When the person likes a value, turn it into a source change and build again.

## 3. Check

`build`'s reply has the check of that very build: `check` counts the errors, warnings and notes, and `top_findings` are the first eight, errors first. Clear every error, say what each warning means, and read the notes too: one can matter to a part that has to fit. That check counts; don't ask for it a second time. Call `check {slug, build}` for what the reply leaves out: every finding (`detail: true`), one module against the rest (`module`), how an assembly's joints move (`motions`, `path`), or a build whose reply you don't have. For another print profile, `build` again with it. Sampled wall checks and images don't certify minimum walls everywhere, and for assemblies a sampled motion that finds nothing is "unmeasured", not "clear". Say so plainly.

- **The bed.** A check is for a Bambu Lab P1S's bed, 256 × 256 mm, until the project names another. When the person names another printer, write its bed into `behold.json`, `{"profile": {"bed_mm": [180, 180, 180], "bed_excluded_mm": [0, 0]}}` for a bed of 180 mm with no blocked corner, and keep what else is in the file (its `outputs` above all). Then build with no `profile` of your own, since one given to `build` stands in place of the file's, whole, and check again. *Your printer* in the app sets the fits of joints, never the bed.
- **Strength.** Behold doesn't measure strength, and a check says nothing about it. When the person asks whether it will hold, say so, and ask what it carries and how, unless they told you. Keep the answer (`answer_record`). Then you may give an estimate of your own, and call it one. When it hangs on walls or infill, say that too: a part's own 3MF carries neither, so they set them in their slicer.

## 4. Look

- Review all six views of the sheet the build returned; don't render the same sheet again. Look at holes, openings, orientation and scale in mm.
- For a region in doubt, `render {slug, build, camera}` with an explicit camera.
- `inspect {slug, build, query}` turns queries into face, edge and vertex ids with their lineage.
- `measure {slug, build, operation, entity}` gives certified values: `radius` on a hole face for its diameter and axis; `distance`, `angle`, `length` and `area` take the same ids. Report values in mm with their bounds.

Each edit means a new build, a new check and a fresh look at the new sheet.

## 5. Compare

`diff {slug}` compares the last deploy with the latest build; `diff {slug, a, b}` compares two builds. Read the parameter and source changes, body metric and topology deltas, added and removed findings, and the before/after/changed-pixel image. On a first change with nothing deployed, compare two builds explicitly or say there is no baseline.

## 6. Comments

Turn each comment (a note, in the tools) into a change in source, then build, check and look. Only after reviewing the build that addresses it: `pin_resolve {slug, build: <note's build>, pin, note: "what changed and what verified it", addressed_by: <new build>}`. Resolving is never a substitute for making the change. To leave a comment of your own for the person, `note_create`, pinned to a face when it is about one.

## 7. Commit

`commit` the finished change with a one-line message (see the `version-control` skill), except in a quick test. Then tell the person (below).

## 8. Approve and print, only when asked

`deploy {slug, build}` is how a version is approved: the person says "approve", the tools say deploy. "Print it" asks for a file, not yet for an approval. Behold can't start a print.

Nothing approved yet, and they want it printed: `print_plan` answers `look_url`. Give it with one sentence, "Open Look it over for Milo's tag and tap Print this.", with their project's title. That tap approves it, and the app leads on to the file. If `hint` says that the build can't be approved as it is, put that right first.

- **Any time:** the 3MF, for the person's own slicer: `build`'s link, or `print_file` for an assembly. A link works for 15 minutes.
- **For a Bambu P1S, in PLA or PETG with a 0.4 mm nozzle (not an uploaded mesh):** Behold can also slice it, once the version is approved. Offer that and ask. When a plate of `print_plan` says `untried`, say in the offer that Behold hasn't tried its files of that material on a printer yet. On their yes: `deploy`, `print_plan` for the plates, and for each `plate_file`, then `plate_estimate`. Give them its `sliced.url`: they print it from the printer's microSD card, or open it in Bambu Connect on a Mac or Windows computer. When `unsliced` is `printer_unsaid`, ask which printer they have, keep it with `fits_set {printer, version}` and ask again. With any other, or `estimate_refused`, give them the plate's own file. For an assembly call `print_file` before `deploy`: then the guide link has the file as well.

They can approve in the app, too. An approval is only for a build of the current files whose check has no errors: a `deploy_blocked` refusal lists the blockers. Say what they are. Fixing one changes the design, so offer the fix and make it when the person asks for it, not because printing was mentioned or the choice was left to you. Never push an older build through. If the person shares the guide by a link, that link shows the newly approved version at once.

## What to report

The project's title, what changed, the version's number, what the check found and what it couldn't measure, and sizes you measured. End with the link to look it over: `look_url`, which `build`, `check` and `commit` answer, as a link that says "Look it over". There they see the newest build and go on to print it. With no `look_url`, say "Open Behold Home and tap Look it over on Key tag", with the project's title. `viewer_url` is one exact build's model, for when they ask to see that one. Build ids and hashes are yours to keep, not theirs to read. If a linked copy shows as `behind` (`project_get` `uses`, `parts_list` or the build), say so once in the conversation: the source project's title (from `projects_list`), its version and the newer one, and an offer to update. Don't repeat it after the person declines, and update only when asked (see the `assemblies` skill). Never claim a part is manufacturable or has minimum walls everywhere from a check or an image.
