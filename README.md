# 10boring

A Claude Code and Codex **marketplace**: a catalog of 10boring's plugins. Add it once,
then install any plugin it lists. The catalog only *references* each plugin; every
plugin keeps its own repo and release pipeline.

## Install in Claude Code

```
/plugin marketplace add 10boring/10boring
/plugin install double-diamond@10boring
```

Then restart Claude Code (or `/reload-plugins`).

## Install in Codex

```sh
codex plugin marketplace add 10boring/10boring
codex plugin add double-diamond@10boring
```

Start a fresh Codex session so plugin and skill discovery refreshes.

## Plugins

- **`double-diamond`**: design thinking's Double Diamond + Lean Startup, as skills
  discover → define → develop → decide → probe, plus a `coach` front door. Lives in
  its own repo, [`10boring/double-diamond`](https://github.com/10boring/double-diamond).

## License

[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0):
free for any **noncommercial** purpose; commercial use needs a separate license from 10boring. See
`LICENSE`. This covers the **marketplace catalog itself** (the manifest and these docs); each plugin
it lists is licensed separately in its own repository.
