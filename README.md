# gitbin-config

Package repo registry for [gitbin](https://github.com/meop/gitbin).

## registry.toml

One `[pkg.<name>]` table per package, keyed by the short name users type. A file may also hold `[host."<host>"]` tables stating a host's provider (`github` or `gitlab`), needed only for hosts other than github.com and gitlab.com that should not be probed. Any other key is an error.

```toml
[pkg.rg]
source = "github.com/BurntSushi/ripgrep"
descr = "Recursively search directories with regex, respecting gitignore."
aliases = ["ripgrep"]
```

- `source` — the host and project path, no scheme: `github.com/owner/repo`, or `gitlab.com/group/subgroup/project`.
- `descr` — one sentence saying what the tool is. Shown by `gitbin find` and `gitbin info`, and searched by `gitbin find`.
- `aliases` — optional. Other names the tool is commonly called. `gitbin add ripgrep` installs `rg`, and `remove`, `sync` and `info` accept the alias the same way; the package is always installed under its key.

gitbin downloads every `.toml` file at this repository's root and caches it locally under `~/.gitbin/registry/github.com/meop/gitbin-config/`. The cache is refreshed by `gitbin refresh`.

## Adding repos

Open a PR editing `registry.toml`, keeping entries in alphabetical order. Registry entries are for tools whose releases ship prebuilt assets for Windows x64 and ARM64, Linux x64 and ARM64, and macOS ARM64 (see [release-matrix.md](release-matrix.md) and [release-tracking.md](release-tracking.md) for tools with gaps); a tool better installed by a system package manager belongs in that manager, not here.

## License

[MIT](LICENSE)
