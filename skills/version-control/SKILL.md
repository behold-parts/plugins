---
name: version-control
description: Save, compare, restore and fork Behold model revisions while editing hosted parametric projects. Use for model history and checkpoints; this does not publish Git repositories or deploy the Behold service.
---

# Behold model version control

Packaged in plugin `behold`, this skill is invoked as `behold:version-control`. A local Git commit is not a Behold version; only `commit` makes one.

## Keep the identities straight

- `source_read.revision` is the optimistic source-write token. Pass that exact value as `source_write.expected_revision`.
- `head_revision_id` is the named checkpoint head. Pass it as `expected_head` for commit/restore (null for the first checkpoint).
- `source_hash` identifies exact UTF-8 source bytes; `regeneration_hash` identifies recorded geometry. Neither is an authorization credential.
- `commit` saves history. `deploy` separately verifies current source and records a model deployment. Neither publishes GitHub changes or deploys the Behold service.

Read `project_get` for intent/current build/deploy/open feedback, `source_read` for current bytes/token/head, and `pins_list` for requested changes before editing. The server supplies author and timestamps; never invent them.

## Edit and checkpoint

1. Make the requested source change against the exact token you read. Never overwrite without `expected_revision`. On `revision_conflict`, reread and reconcile the concurrent change; do not merely substitute the new token into the old write.
2. Build with intended parameters and profile, check the recorded build, and review all six views returned by build. Inspect/render close-ups only where needed. Keep exact cameras/hashes and numerical limitations. A viewer slider is a local preview until source is changed and rebuilt.
3. Diff before saving a named checkpoint. Use `diff` with the prior checkpoint's build and the new build for parameter/metric/visual review, and compare the exact prior `revision_get` source with current `source_read` bytes. After saving, `revision_diff` can compare any two named revisions. Do not pass an uncommitted build ID as a revision ID. With no baseline, say “first checkpoint”; with missing old artifacts, compare source and report missing visual evidence.
4. Commit a meaningful completed change or a user-requested checkpoint, not every keystroke. Pass `build`, concise `message`, current `expected_revision`, `expected_head`, and a fresh `request_id`. If the reply was lost, retry that identical request ID/payload; if history changed, read it and reconcile. A checkpoint may retain check errors, but label those errors and never call it ready to deploy. Failed builds lacking valid artifacts remain preserved as source snapshots.
5. Deploy only within the user's requested model-deployment scope, after the existing build → check → six-view review → diff → feedback-resolution loop. Use the current source/head preconditions and a message. Respect `deploy_blocked`; fix and rebuild rather than forcing an old build through. Resolving a pin needs an actual addressed build and verification note.

Use an imperative summary with a concrete change and reason where useful: `Enlarge mounting bore to 8 mm for clearance`, `Move cable exit away from mounting screws`, or `Checkpoint lid draft with unresolved wall errors`. A restore message is `Restore <short revision>: <reason>`; a fork is `Try <alternative> from <short revision>`. Prefer under 80 characters; the server permits 200. Do not put credentials, invite links or private personal details in messages.

If source is already dirty when you arrive, preserve it. Build/check and offer or create a checkpoint when within the requested work, or fork the experiment; never silently discard the user's unfinished work. Existing source snapshots ensure byte retention, but do not describe that as a named checkpoint without a successful commit.

## Restore and try alternatives

For “go back to that version,” inspect the selected revision and diff it against the current head, then call `revision_restore` with current source/head tokens and a reason. Restore appends history and copies that version's exact files; it is safer than retyping remembered code. A version saved without a README leaves the project's current one in place, and the reply's `readme_kept` says so. Its old build/check/thumbnail are historical evidence. Rebuild with the returned saved parameter/profile recipe, recheck and review before a new deployment. Never deploy the old build as proof of the restored working source.

For “try another approach,” call `project_fork` from the chosen named revision into a new slug in your own workspace, with `expected_absent:true` and a message. If the desired working source is uncommitted, checkpoint it first when possible and appropriate. A fork carries source lineage, not grants, feedback or deployment approval. State which project you are editing. No automatic merge back is supported; do not imply that changing the fork changes the original.

## Explain history

Use `revisions_list` and `revision_get` to give the author, time, message and relevant build/check state. Use `revision_diff` for exact source plus parameter/metric changes; request visual output only when the existing evidence and permission allow it. Explain changed dimensions in mm, volumes in mm³, and approximation/fidelity limits. Missing legacy evidence is “unavailable,” not a clean check. If engine/profile changed, distinguish that from the design change.

Report the named revision ID, project/workspace, build/hash, check result and viewer link; separately state whether a model deployment was recorded. For a restore include `restored_from`; for a fork include the new project. Never claim minimum walls everywhere, manufacturing suitability, service deployment or GitHub publication from a model checkpoint.
