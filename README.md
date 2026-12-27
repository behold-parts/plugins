# Behold plugins

Behold is parametric CAD that an agent can drive. Describe what you want to make, and the agent writes it as code, builds it on Behold's own B-rep geometry kernel, checks it for printing and reviews it from six views. You review designs, leave comments on faces and confirm deletions in the Behold app at https://app.behold.parts.

This is the Behold plugin, one folder for Claude, Claude Code, ChatGPT and Codex. It connects to the Behold server and adds five skills:

| Skill | What it covers |
|---|---|
| `behold:projects` | Choosing where a change goes: an existing project, a quick test or a new project; titles, keeping quick tests, tidying up, and how you send a design to somebody |
| `behold:review-loop` | Build, check for your printer's bed, review the six-view sheet, measure, compare, resolve comments, save a version; approve one and get its print files only when you ask |
| `behold:version-control` | Versions: save, compare, undo, go back and fork |
| `behold:ask-and-measure` | Asking one question at a time with pictures of real builds, reading what the person already said, and fit tests whose answer every later design uses |
| `behold:assemblies` | Parts placed with joints and fits, interference and clearance checks, and the build guide |

## Install

Download https://www.behold.parts/download/behold-plugin.zip; https://www.behold.parts/docs/plugin has every step.

- **Claude apps:** Customize, Plugins, Add, Upload plugin, and choose the zip. Then connect Behold under the plugin's Connectors.
- **ChatGPT:** Plugins, Add ZIP file, and choose the zip.
- **Claude Code:** `claude plugin marketplace add behold-parts/plugins`, then `claude plugin install behold@behold`. `claude plugin update behold@behold` gets a newer version.
- **Codex:** `codex plugin marketplace add behold-parts/plugins`, then `codex plugin add behold@behold`.

In Claude Code and Codex you can also add the unzipped folder in place of `behold-parts/plugins`.

Once Behold is listed in Claude's and ChatGPT's directories, you can install it from there instead.

The first tool call opens Behold's sign-in. Behold asks to read your projects, change them and run builds; you can disconnect it from Account in the app.

## What it sends and fetches

The plugin has no code of its own: only skills (instructions for the agent) and one MCP server, `https://app.behold.parts/mcp`, reached over HTTPS with OAuth. Through that server the agent sends what it needs to work on your designs: part source, project titles and READMEs, build parameters, notes and guide text. It receives builds, check reports, images and files from your Behold projects. Nothing is sent anywhere else. The privacy policy is at https://behold.parts/privacy.

## Support

https://behold.parts/support

## License

Apache-2.0. See `LICENSE`.

This repository is published from Behold's own with each release; changes are made there.
