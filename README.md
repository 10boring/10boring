# 10boring

A Claude Code **marketplace** — a catalog of 10boring's plugins. Add it once, then
install any plugin it lists. The catalog only *references* each plugin; every plugin
keeps its own repo and release pipeline.

## Install

```
/plugin marketplace add git@github.com:10boring/10boring
/plugin install double-diamond@10boring
```

Then restart Claude Code (or `/reload-plugins`).

## Plugins

- **`double-diamond`** — design thinking's Double Diamond + Lean Startup as skills:
  discover → define → develop → decide → probe, plus a `guide` front door. Lives in
  its own repo (`10boring/double-diamond`); this catalog references it.

## Adding a plugin

Each plugin keeps its own repo and release pipeline; the catalog only references it.
Add an entry to `.claude-plugin/marketplace.json` under `plugins`:

```json
{
  "name": "<plugin-name>",
  "source": { "source": "url", "url": "git@github.com:<owner>/<repo>.git" },
  "description": "<one line>"
}
```

- `source: "url"` — the whole referenced repo is the plugin (its `plugin.json` is at
  the repo root).
- `source: "git-subdir"` (with a `path`, and optionally `ref`/`sha` to pin) — a
  plugin that lives in a subdirectory of a larger repo.

## License

Private and proprietary. All rights reserved. See `LICENSE`.
