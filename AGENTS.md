# AGENTS.md — plugin-example-require

Standalone plugin repo for the `examplerequire` capability
(`verb:examplerequire`) — the reference witness for charly's declared
inter-plugin dependency mechanism (`plugin.requires:`). The plugin is a Go module
at `candy/plugin-example-require/` (module path
`github.com/opencharly/plugin-example-require/candy/plugin-example-require`); the
root `charly.yml` only declares `discover: candy` so the repo is a project and
its candy is scanned.

Canonical files:

- `candy/plugin-example-require/charly.yml` — the `plugin-example-require:` candy
  entity (`plugin:` block with `requires:`, `plan:` check).
- `candy/plugin-example-require/plugin.go` — the provider (`NewProvider()` +
  `NewMeta()` + the peer `InvokeProvider` calls).
- `candy/plugin-example-require/schema/examplerequire.cue` — the self-contained
  `#ExamplerequireInput`.
- `.github/workflows/tag-on-merge.yml` — the CalVer tag at every merge commit.
- `README.md` — user overview only; never agent guidance.

## Load these skills first (R0)

- `/charly-internals:plugin` — the plugin authoring reference: the `plugin:`
  block, the unified Provider model, the `requires:` declaration and its resolve /
  connect branches, the per-plugin CUE-schema contract, placement. Load before
  touching the provider or schema.
- `/charly-internals:install-plan` — the executor reverse channel the peer
  `InvokeProvider` calls ride.
- `/charly-internals:git-workflow` — before any git/PR action.

## Build / validate / test

- `go build ./...` in `candy/plugin-example-require/` — compile the plugin module.
- `go test ./...` in `candy/plugin-example-require/` — the plugin's Go tests.
- `charly box validate` at the repo root — the structural check (the candy +
  `plugin:` block with `requires:`, CUE schema).
- The merge gate is the **org-wide** `charly/pr-validator` (required check
  `validate / validate`, defined in `opencharly/.github`); this repo has **no**
  per-repo candy gate.

## Modify this repo

- Edit the `plugin-example-require:` candy entity, the Go source, and
  `schema/examplerequire.cue` **together** — the schema is the single source for
  the verb's params.
- The `requires:` list is the DECLARATION; the peer words arrive as data in
  `plugin_input`. Do not re-declare peers in Go (no `sdk.NewMetaWithRequires`) —
  the manifest is the one source.

## Landing

- PR-only. Every change lands through a pull request; the org-required
  `charly/pr-validator` validates the diff and body and arms native auto-merge on
  PASS. Direct pushes to `main` are blocked.
- History is `git log`: one squash commit per PR, whose message is the PR title and
  body, at its CalVer tag.
- The authoritative rulebook is the umbrella `AGENTS.md` in
  `opencharly/opencharly` and `charly/AGENTS.md` in the charly repo. Do not
  restate its rules here.
