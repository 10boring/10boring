# 10boring

A Claude Code **marketplace**: a catalog of 10boring's plugins. Add it once, then
install any plugin it lists. The catalog only *references* each plugin; every plugin
keeps its own repo and release pipeline.

> **Currently only tested and supported in Claude Code.**

## Install

```
/plugin marketplace add 10boring/10boring
/plugin install double-diamond@10boring
```

Then restart Claude Code (or `/reload-plugins`).

## Plugins

- **`double-diamond`**: design thinking's Double Diamond + Lean Startup, as skills
  discover → define → develop → decide → probe, plus a `guide` front door. Lives in
  its own repo, [`10boring/double-diamond`](https://github.com/10boring/double-diamond).

## License

[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0):
free for any **noncommercial** purpose; commercial use needs a separate license from 10boring. See
`LICENSE`. This covers the **marketplace catalog itself** (the manifest and these docs); each plugin
it lists is licensed separately in its own repository.
