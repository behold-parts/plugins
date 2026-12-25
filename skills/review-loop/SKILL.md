---
name: review-loop
description: The evidence that ends every Behold design change - build, check, the six-view sheet, measurements, a comparison with the last version, resolved notes and a commit; deploys only on request. Use after any change to a Behold part or assembly, and when working on notes the person left in the app.
---

# Behold review loop

A build that succeeds is not a design that is right. Every change ends with this loop, and the person hears what was checked, not just that it built.

## 1. Read before editing

- `project_get {slug}`: the README intent, last built parameters and print profile, last build and check, last deploy, open note count, the guide of the latest build (steps, parts no step places, steps missing words), linked copies from other projects (`uses`, each with its status), and whether the project is protected.
- `pins_list {slug}` and look at the open notes. A face pin carries its point, camera, author and the build it was left on; a pin-less note has no spatial anchor. A note the person left on a step of the guide carries `step` (its number in that build's guide) and `step_adds` (what that step adds): read the step with `guide_read {slug, build}` or look at it with `guide_render {slug, build, step}` before changing anything. To leave one yourself, `note_create {step}`.
- `schema` before choosing features or queries you haven't used in this conversation.
- `source_read {slug}`: the exact source and its `revision`, the token the write needs.

## 2. Edit and build

Before you write the part, work out from the request what it should come to: its size, how many bodies, its volume and how many faces. Write those numbers down. After it builds, compare them with the reply's `bodies` (a row for each body, with `bounding_box_mm`, `volume_mm3` and `faces`), and find out why when one differs, before you look at the picture. Where the request gives no size, pick sizes that all differ clearly, and say which you picked.

- `source_write {slug, source, expected_revision}`. On `revision_conflict`, read again and reconcile the other change; don't just retry with the new token.
- `build {slug, params?, profile?}`. Fix every source, feature and query error and build again. The reply has the build id, regeneration hash, geometry fidelity, compact body metrics, grouped findings, artifact links (3MF, STL, GLB, STEP when available) and a six-view image. `detail: true` adds the full metrics and face index.
- A parameter slider in the app is a local preview. When the person likes a value, turn it into a source change and build again.

## 3. Check

`check {slug, build}`. Clear every error and say what each warning means. Sampled wall checks and images don't certify minimum walls everywhere, and for assemblies a sampled motion that finds nothing is "unmeasured", not "clear". Say so plainly.

## 4. Look

- Review all six views of the sheet the build returned; don't render the same sheet again. Look at holes, openings, orientation and scale in mm.
- For a region in doubt, `render {slug, build, camera}` with an explicit camera.
- `inspect {slug, build, query}` turns queries into face, edge and vertex ids with their lineage.
- `measure {slug, build, operation, entity}` gives certified values: `radius` on a hole face for its diameter and axis; `distance`, `angle`, `length` and `area` take the same ids. Report values in mm with their bounds.

Each edit means a new build, a new check and a fresh look at the new sheet.

## 5. Compare

`diff {slug}` compares the last deploy with the latest build; `diff {slug, a, b}` compares two builds. Read the parameter and source changes, body metric and topology deltas, added and removed findings, and the before/after/changed-pixel image. Keep the shared camera and both hashes with the review. On a first change with nothing deployed, compare two builds explicitly or say there is no baseline.

## 6. Notes

Turn each note into a change in source, then build, check and look. Only after reviewing the build that addresses it: `pin_resolve {slug, build: <note's build>, pin, note: "what changed and what verified it", addressed_by: <new build>}`. Resolving is never a substitute for making the change. To leave your own note for the person, `note_create`, pinned to a face when it is about one.

## 7. Commit

`commit` the finished change with a one-line message (see the `version-control` skill), except in a quick test. Then tell the person the project's title, what changed, what the check says and where to review it.

## 8. Deploy only when asked

`deploy {slug, build}` records an immutable deployment, and only when the build's check has no errors and the current source regenerates to the same hash. A `deploy_blocked` refusal lists the blockers: fix them and build again, never push an older build through. Report the deploy record, hash, artifacts and what wasn't checked. A deploy publishes nothing outside Behold.

## What to report

Title and slug, build id and regeneration hash, check counts and the findings that matter, measured values with their bounds, the version saved, and anything unmeasured. If a linked copy shows as `behind` (`project_get` `uses`, `parts_list` or the build), say so once in the conversation: the source project's title (from `projects_list`), its version and the newer one, and an offer to update. Don't repeat it after the person declines, and update only when asked (see the `assemblies` skill). Never claim a part is manufacturable or has minimum walls everywhere from a check or an image.
