# AGENTS.md

## Scope

This repository is the package registry consumed by [gitbin](https://github.com/meop/gitbin). `registry.toml` maps the short package name users enter to a source (host and project path), a one-sentence description, and any other names the package goes by.

## Working conventions

- One `[pkg.<name>]` table per package, with `source` and `descr`, and `aliases` where the package has another name. `tag` only when the project's release tags are neither `v{version}` nor plain `{version}` (check the tag of its latest release: `tag = "rust-v{version}"`), and `pointer` only for a release whose asset names the tag holding the binaries (llama.cpp's `nightly-tag.txt`). Put `tag` and `pointer` right after `source`. The only other allowed top-level table is `[host."<host>"]` with `provider = "github"` or `"gitlab"`, for hosts other than github.com and gitlab.com.
- `source` is a host and project path with no URL scheme: `github.com/owner/repository` or `gitlab.com/group/project`.
- `descr` is a single sentence, ending in a period, under ~75 characters. Say what the tool is, not why it is good — no marketing adjectives, no emoji, no leading "A tool that".
- `aliases` is a sorted list of other names the tool is commonly called — its project name where the key is the binary (`ripgrep` for `rg`), or the binary where the key is the project (`difft` for `difftastic`). A name several unrelated tools share is not an alias (`tldr` is every tldr client's binary, `sg` is already a Linux command), since typing it would not say which was meant. An alias is a whole name gitbin's acting commands accept in place of the key, so it must not be another entry's key or alias. Do not add one to help a search along: `gitbin find` already reads the repository path and `descr`, and matches the start of any word. Leave the field out when there is no other name.
- Use the shortest unambiguous package name as the section key. Quote a key containing a dot, e.g. `[pkg."llama.cpp"]`.
- Preserve alphabetical ordering when adding or renaming entries.
- Release documents: `release-policy.md` has the rules for what belongs in the
  registry and how release variants are judged. `release-matrix.md` records
  each project's current release variants, with projects still waiting to join
  marked `pending`. The upstream work that closes release gaps is tracked
  outside this repo. Keep `registry.toml` limited to registry data.
- Avoid unrelated registry cleanup in a focused package change.

## What belongs here

Tools whose latest release ships prebuilt assets for every platform gitbin targets: Windows x64, Windows ARM64, Linux x64, Linux ARM64, and macOS ARM64. A tool missing any of these waits as a `pending` row in `release-matrix.md` until a release closes the gap. A tool built for one operating system by design, like drmvnc on Linux, is judged on that system's targets alone. Exceptions and drop rules are in the release policy. A tool that is really installed some other way — an AUR helper, a winget-only app — does not belong in the registry just because it has a repository.

## Validation

- Parse `registry.toml` with a TOML parser after editing it, and confirm every `pkg` entry has both `source` and `descr`.
- Confirm no alias repeats a key or another entry's alias.
- Check for duplicate keys and confirm each changed source path is spelled correctly.
- Run `git diff --check` before committing.
