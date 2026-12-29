# Publishing to GitHub and consuming as a Blood dependency

Blood has a package manager (`blood pkg`, `package.blood`, `package.lock`) but
**no central registry**. Packages are fetched from git (tag or commit SHA) or a
local path. Publishing is just: push the repo and tag a release.

## Recommended shape: a library package + a program workspace member

The current project is a **binary** package (`entry: "scraper.main"`). Others
can still depend on it, but a binary `entry` requires access grants wherever it
is fetched, so the clean way to publish is to split the library from the CLI.

```
blood-scraper/
  workspace.blood          # Workspace { members: ["lib", "cli"] }
  lib/
    package.blood          # Package { name: "scraper" }  (no entry: it is a library)
    api.blood              # namespace scraper.api — re-exports the public surface
    ... (or move html/css/match/tree/tokenizer/... here)
  cli/
    package.blood          # Package { name: "scraper.cli", entry: "scraper.cli.main", deps: [Dep { name: "scraper" }] }
    main.blood             # the current main.blood, calling scraper.api
  tests/
  README.md
```

`blood new mylib --lib` scaffolds a library package. A `main` in the library
package has to be granted its access wherever it is fetched, and one that
provides a host layer is refused there — so keep `main` out of the library.

If you prefer to keep one package for now, that also works: consumers can depend
on it, but they must grant the access its `main` needs. See "Caveats" below.

## Publish (author side)

```sh
cd blood-scraper
git add -A && git commit -m "scraper: initial Blood port"
git tag v0.1.0
git push -u origin main --tags
```

For a subfolder package (e.g. the library under `lib/`), consumers use
`--path lib`.

## Consume (project side)

Simplest — the CLI writes the `Dep` and refreshes the lock:

```sh
blood pkg add github:owner/blood-scraper@v0.1.0            # whole repo is the package
blood pkg add github:owner/blood-scraper@v0.1.0 --path lib # package in subfolder
blood pkg add github:owner/blood-scraper@<40-or-64-hex-sha> # pin an exact commit
```

Resulting manifest (single-package, `.Git` in the repo root):

```blood
Package {
    name: "myapp"
    deps: [
        Dep { name: "scraper", source: .Git { url: "https://github.com/owner/blood-scraper", tag: "v0.1.0" } }
    ]
}
```

With a subfolder library:

```blood
Dep { name: "scraper", source: .Git { url: "https://github.com/owner/blood-scraper", tag: "v0.1.0", path: "lib" } }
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
