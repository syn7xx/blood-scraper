# Publishing to GitHub and consuming as a Blood dependency

Blood has a package manager (`blood pkg`, `package.blood`, `package.lock`) but
**no central registry**. Packages are fetched from git (tag or commit SHA) or a
local path. Publishing is just: push the repo and tag a release.

## Layout: library package + program package

This repo is a Blood workspace with two packages:

```
blood-scraper/
  workspace.blood        # Workspace { members: ["lib", "cli"] }
  lib/package.blood      # Package { name: "scraper", version, deps: [html] }  (library, no entry)
  cli/package.blood      # Package { name: "scraper-cli", entry: "scraper.main", deps: [scraper] }
```

The library (`scraper`) has no `main`, so it can be depended on with no access
grants. The program (`scraper-cli`) is the `scraper` binary.

## Publish (author side)

Releases are automated by [Knope](https://knope-dev.github.io/) from
conventional-commit messages:

- Every push to `master` runs the **Create Release PR** workflow, which bumps
  the `version` in `lib/package.blood` and `cli/package.blood` and updates
  `CHANGELOG.md` based on the commits since the last tag, and opens a
  `chore: prepare release X.Y.Z` pull request.
- Merging that PR runs the **Release** workflow, which creates the `vX.Y.Z`
  tag and a GitHub Release (what makes the package installable).

Tag/version come from `knope.toml`; keep commit messages conventional
(`feat:`, `fix:`, `chore:`, with `!` or `BREAKING CHANGE:` for breaking
changes) so the version bump is right.

Manual publishing (if ever needed): `git tag vX.Y.Z && git push --tags`.

For a subfolder package (e.g. the library under `lib/`), consumers use
`--path lib`.

## Consume (project side)

Simplest — the CLI writes the `Dep` and refreshes the lock:

```sh
blood pkg add github:owner/blood-scraper@vX.Y.Z --path lib # the library (recommended)
blood pkg add github:owner/blood-scraper@vX.Y.Z --path cli # the CLI program
blood pkg add github:owner/blood-scraper@<40-or-64-hex-sha> --path lib # pin a commit
```

Resulting manifest (single-package, `.Git` in the repo root):

```blood
Package {
    name: "myapp"
    deps: [
        Dep { name: "scraper", source: .Git { url: "https://github.com/owner/blood-scraper", tag: "vX.Y.Z" } }
    ]
}
```

With a subfolder library:

```blood
Dep { name: "scraper", source: .Git { url: "https://github.com/owner/blood-scraper", tag: "vX.Y.Z", path: "lib" } }
```

Local development (no push needed):

```blood
Dep { name: "scraper", source: .Path { path: "../blood-scraper/lib" } }
```

Then commit the lock:

```sh
blood pkg lock      # regenerate package.lock from the manifest
blood pkg fetch     # download/verify per lock (CI: add --frozen --offline)
```

## Useful commands

| Command | Purpose |
| --- | --- |
| `blood pkg add …` | add a dependency (`--path`, `--tag`/`--branch`/`--rev`, `--name`, `--caps`, `--test`, `--dry-run`) |
| `blood pkg remove NAME` | drop a dependency |
| `blood pkg update [NAME]` | update pins / rewrite `package.lock` |
| `blood pkg lock` | regenerate the lockfile |
| `blood pkg fetch [--frozen] [--offline]` | fetch/verify per lock |
| `blood pkg why NAME` | who pulls a package |
| `blood pkg info NAME` | package details |
| `blood pkg search [QUERY]` | search first-party packages offline |

## Capabilities

If the dependency needs host access (files, network, …), its `Dep`/`Grant`
`caps` must cover it; `blood pkg add` prints the needed lines and `caps` are
enforced transitively. For a pure HTML/CSS library the surface needs nothing
beyond what the caller passes in, so no grants are required.

## Caveats

- **No registry**: moving to a different tag/SHA is the only "version". Pin a
  commit SHA for reproducible builds between releases.
- **`.Blood` vs `.Git`**: `.Blood` is only for the compiler's own first-party
  packages (pinned to the toolchain's `vX.Y.Z`); user packages use `.Git` /
  `.Path` or `github:owner/repo@tag`.
- **Private repos**: configure git credentials (`gh auth setup-git`).
- **Binary `entry`**: if you publish the single binary package as-is, consumers
  must grant the access its `main` needs. Prefer the library split above.
