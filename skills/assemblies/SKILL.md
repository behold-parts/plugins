---
name: assemblies
description: Design Behold assemblies - several parts placed together with joints and fits, checked for interference, clearance and motion, with a step-by-step build guide for the person. Use when a design has more than one part, moving joints, fasteners or a guide, and when a part comes from another project: bringing one in, or whether a linked copy is up to date with its source.
---

# Behold assemblies

An assembly is a design made of placed parts: printed parts the agent writes and parts people buy (screws, servos, bearings), joined by joints and checked for fit. In Behold the assembly and its parts are written in source with `@behold/sdk`, and they build, check and version like any part.

If `schema` has no assembly reference, or `build` refuses assembly source, assemblies aren't available on this server yet: say so plainly, and offer what works today, such as a multi-body part with each piece as a named body.

## The project's files

One project holds the whole design: one file per part (`parts/lid.ts`), shared dimensions in `lib/`, sub-assemblies (`sub/crank.ts`), the top assembly (`assembly.ts`), `README.md` (intent), `AGENTS.md` (the brief) and `behold.json`, whose `outputs` names what the project makes: `{"outputs": [{"name": "music-box", "entry": "assembly.ts"}]}`. Files import each other by relative path (`import lid from './parts/lid.ts'`). Every file is in one tree with one `revision`; `files_write {changes, expected_revision}` changes several files in one revision.

**Adding a part to a single-part project** is one `files_write`: delete `part.ts`, add it again as `parts/<name>.ts`, add `parts/<new>.ts`, write `assembly.ts` that places both, and write `behold.json` with that output. The project stays the same project. Then build the new part alone (`build {slug, target: "parts/<new>.ts"}`), then the top (`build {slug}`), and check.

`build {target}` builds one part or sub-assembly to iterate on it or print it alone; without `target` it builds the top. A build's input is every file in the project, at most 64 files and 8 MiB: when `build` refuses with `build_input_too_large`, merge files the build doesn't read into one (many evidence or log files into one JSON array keeps all their content, so do it without asking), then build again; never remove sources it imports.

Keep the brief's map current: one line per directory and sub-assembly saying what lives there, and the parts list. Update it in the same write that adds or moves a part.

## Before writing

- Route the request first (the `projects` skill). Adding a part to a design goes into that design's project: a base plate for the music box is a change to *Music box*, not a new project.
- Call `schema {topic: "assembly"}` before writing assembly source in a conversation: instances, connectors, joints, fits, and bought parts (a part whose `supply` names the item, such as an M3 screw, fanned out over the holes it fills). `schema {topic: "feature_json"}` has the full grammar. Don't write joint or fit fields from memory.
- `project_get` for the top and the brief, `files_list` for the files, `files_read` the ones you will change, and `pins_list {slug, status: "open"}`: notes on an assembly are often about a collision or a fit.

## Parts from other projects: linked copies

A linked copy is a part or assembly of another project held in this one at one saved version of its source, with a link back to that source. Its files are under `uses/<name>/`, read-only here; import it as `./uses/<name>/<path>`. Only `part_use`, called in the project that holds the copy, adds or moves one. A change to the source never rebuilds or changes the projects that copy it.

- **Bring one in** ("use the crank from my Crank kit"): `part_use {slug, name, from, path, expected_revision}` copies the source's latest version. Then, in one `files_write`, point the import at `./uses/<name>/<path>` and delete the local files it replaces that nothing else imports. Build the top, check the fits, and commit naming the source and version ("Crank from Crank kit v2"). Never copy the files by hand.
- **Behind**: `project_get`, `parts_list` and a build's result show the status `behind`, with `locked` and `now`, when the source has a newer saved version. Say so in one line, with both versions, and update only when the person asks. To say what changed before updating, use `revisions_list` on the source and `revision_diff` between the two versions.
- **Update, when asked**: `part_use {slug, name, expected_revision}` moves the copy to the source's latest (or `version`) in one change and returns `changed`: the source's versions in between with their messages, the files, and the parts whose definitions changed. Build the top and check the fits across each joint's range. With no new error, commit one version ("Crank kit v2 → v3: shorter handle") and say what changed. With a new error, roll back with `part_use {version: <the earlier one>}`, tell the person what broke, and offer to adapt this project's own files instead. Never commit a failing fit, and never write under `uses/`.
- **Changing the source** ("make the Crank kit's handle longer") is work in the source project alone: change, build, check and commit it there. Projects that copy it keep their version and show an update (the commit's `used_by` counts them; your own show `uses_behind` in `projects_list`). Say so, offer to update them, and do it only when asked.
- **Erased in its source**: `erased_at_source` on a copy means its source's owner erased a file this copy still holds. Tell the person and follow its `next` when they ask: move to the clean version it names, or remove the copy when there is none, then `files_purge` the old file here. After your own `files_purge`, `still_held_by` says which of the person's other projects still hold the bytes.

## Write the assembly

- `assembly({params, build: (p, a) => { ... }})` builds the assembly. `a.add(part, {name, at, params, fit, explode})` places an instance of a part or of a sub-assembly; names are short and stable (`base`, `lid`, `crank.handle`), because notes, findings and the guide refer to them. The file name of a part is its name in the guide (`parts/comb-clamp.ts` reads "Comb clamp"), so give each part its own file; a bought part reads as its supply `item`.
- Joints connect two connectors: `kind`, `parent`, `child`, `limits`, `zero`, and an optional `fit` and `clearance`. Give every moving joint its real range; the check sweeps that range.
- A fit is `contact`, a fastener's `thread`, or a class between two selections with an optional band in mm. Declare the fits the design depends on, so the check can hold them.
- Keep each part a function of the parameters it shares with the assembly (a bore that matches a shaft, a lid that matches a box), so one change moves every part that depends on it.
- Change only the files and parts the request is about. When a note asks to fix a collision, choose the smallest change that clears it (move a part, shorten a feature, add relief) and say which you chose and why.

## Build and check

Follow the `review-loop` skill. For an assembly, `check` adds:

- **Interference** between instances, at rest and across each joint's range.
- **Certified clearance** where it can be computed, and declared **fit bands**.
- **Motion** is sampled: a sample that finds a collision is a failure; a sample that finds nothing is reported as unmeasured, not as clear. Report it that way.

Review the sheet with the parts in their places, and `render` close-ups of joints and fits: `render {hide, dim}` takes instance paths, and `camera.highlight` takes `{instance, face}`. `inspect {instance}` and `measure {instance, other_instance}` work on one placed part in the assembly's frame; `measure` the distances and bores the fits depend on.

A note on an assembly names an instance (`pins_list` returns `instance`, such as `crank.handle`, and the point the person picked); read it, change the part or the joint, rebuild the top and check. To leave a note yourself, `note_create {face: {instance, point_mm, face_id?}}`, with a definition-local `face_id` from `inspect {instance}`. `commit` and `deploy` work on a build of the top, as for a part; deploy refuses a build of one part alone (`not_top`). A note on an instance is resolved only after a build whose check shows no interference error for that pair.

## One module at a time: tries

A module is a sub-assembly (or a part) inside a bigger design. People iterate on one module many times while the rest stays put; the person sees each distinct design of it that a build of the whole thing held as a **try** (Try 1, Try 2, ...), with how it fit the rest. Nothing is stored for this: `parts_list` reads it from the builds, on each node as `tries` (`parts_list {under: "sub/jaw.ts"}` gives one module all of its tries).

- **Change one module** ("make the jaw's tongue longer"): change only that module's files. `build {slug, target: "sub/jaw.ts"}` to look at it alone if that helps, then `build {slug}` (the top), then `check {slug, module: "sub/jaw.ts"}`: only the findings between that module and the rest, with `fit.state` `fits`, `not_sure` or `touches`. Only a build of the top makes a try. A build of the module alone is not one (`tries.alone`): never tell the person it fits until the top is built with it. Commit when the check has no new error. To show the person what changed, `diff {slug, a, b}` with the two tries' builds (`tries.items[].build.id`): the app shows that picture when they compare the tries.
- **Go back to an earlier try** ("put try 2 of the jaw back"): nothing restores one module for you; you write it. Find the try in `parts_list {under}` and what it changed (`changed`). Read the module's files as that try had them: `files_read {slug, path, revision}` with the try's `build.revision`, or `revision_diff` against its `version` when it was saved. Write those files back with `files_write`, only the module's own (the parts inside it). Leave alone the assembly that places it and any library other parts read, unless the try needs one of them: then make that one edit and tell the person what else it moves. Build the top, `check {module}`, and commit. Never `revision_restore` to change one module: that puts the whole project back and undoes every other change since.
- `tries.draft_ahead` means a file the last build of the top read has changed since (or that build no longer holds the module): no try is the design's until you build the top.
- Say tries by their number and the module by its name ("try 2 of the jaw module"), never by a hash or a build id.

## The guide

Behold draws the build guide from the assembly on every build: what the person needs (printed and bought parts, with counts), the modules (each sub-assembly, numbered, built before it joins), and one step per part or module in the order the source adds them, each with its picture, the way it goes on, its fasteners and what the check found. There is no guide file and nothing to keep in sync. You add the words.

- **Words go on the joint that puts the part in place:** `a.joint({ parent, child, step: { say: 'Press the nut into its pocket.', check: 'It sits flush.', warning: 'Mind the thin wall.', glue: true, tools: ['2.5 mm hex key'] } })`. `say` is one sentence telling the person what to do; the rest is optional. On a part no joint places (an `at` frame, screws fanned out over holes, the ground) put the same `step` on `a.add`. Plain text only.
- **Order:** parts go on in the order you `a.add` them, once what they attach to is there (the joint the build placed them with; a joint that only closes a loop orders nothing). To hold a step back, `step: { say, after: [lid] }` waits for those instances. Make a group that is built on the bench a sub-assembly: it becomes a module.
- Words change no geometry: a words-only edit keeps the build's hash, so nothing reprints.
- `guide_read {slug, build?}` returns the guide of a build. A step you gave no words has `generated: true` and a caption Behold wrote from the part names. `certainty` says what the check found for the parts the step brings together: `fit` and `clear` are a plain answer, `not_sure` (not measured) or `not_checked`; `path` is whether the part can get in: `blocked` (with `in_the_way`, the parts that stop it) or `not_checked` (with `path_why`). It is never clear: Behold can show that a part can't get in, not that it can.
- **A part can fit where it ends up and still not get there** (a gear whose D-bore can't pass the shaft's round journal). Behold sweeps a move only where you declare it: on the joint's fit, `fit: { class, between, insert: { along, length } }`. `along` is the way the part comes *out*, in the child connector's frame (`'+z'`, `'-z'` or a direction); `length` is how far in mm. Declare it for every part that slides, drops or pushes into place and whose joint has a fit between two surfaces; `guide_check` lists those steps as `path_sweepable`. Keep `length` short enough to end before a part that a later step adds, or the check reports an error against it (`path_swept_late`). A collision along the move makes the step `blocked`, an error in `check` (`path.blocked` names the step and the parts): change the part, the order, or the way in. A move that met nothing shows only that the move is free (`path_why: "way_in_not_proven"`), so the step stays `not_checked`, as does every step with no declared move: tell the person Behold hasn't checked that those parts can get in, never that it has.
- `guide_check {slug, build?}` reports the parts no step places, the steps still missing words, the steps Behold is not sure about, the steps counted by `path`, and a `hint`. If it says the build carries no words at all although the source has them, this server's builder doesn't pass them on yet: go on, don't retry.
- `guide_render {slug, build, step}` renders one step: on an assembly the instances the step adds are highlighted, those placed before it are dimmed and later ones hidden.

Place bought parts (screws, nuts, inserts) as instances with their supply, fanned out over the holes they fill, so they are counted and get a step. After a change that adds or removes a part, build and run `guide_check`; give new steps their words in the same piece of work. Approving (`deploy`) is refused while a part is placed by no step (`unplaced_part`) or a step's part can't get in (`step_blocked`): fix the design, build, and approve that build. A path Behold hasn't checked never refuses; `guide_check` counts those steps, and the approval lists them.

## What isn't available

Slicing, sending to a printer and simulation aren't part of Behold. Say so and offer what the build returns: an assembly's 3MF for printing (`print_file {slug, build}`: a plate for each plate of `print_plan`), or a part's 3MF, STL, and STEP for other CAD tools when it is certified.
