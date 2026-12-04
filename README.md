# repo-doctor-action

[![CI](https://github.com/Avapage/repo-doctor-action/actions/workflows/ci.yml/badge.svg)](https://github.com/Avapage/repo-doctor-action/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Avapage/repo-doctor-action)](https://github.com/Avapage/repo-doctor-action/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Repo health, enforced in CI.** This GitHub Action runs
[repo-doctor](https://github.com/Avapage/repo-doctor) on your
repository at every push and pull request, prints the twelve checks
in the job log, and fails the build when the score drops below your
threshold. No more quietly losing the LICENSE file, the changelog,
or the tests folder.

## Use

```yaml
name: Repo health
on: [push, pull_request]
jobs:
  doctor:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Avapage/repo-doctor-action@v1
        with:
          fail-under: "60"
```

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `path` | `.` | Checkout path to check |
| `fail-under` | `50` | Minimum passing score, 0 to 100 |
| `python-version` | `3.12` | Python used to run the tool |

## Output

`score`: the repository health score, so later steps can comment it
on a pull request, badge it, or gate a release on it.

## What gets checked

README presence and substance, README badges, license file,
changelog, contributing guide, tests, CI workflow, .gitignore,
package manifest, release tags, and a public remote. The full
checkup and its fixes live in
[repo-doctor](https://github.com/Avapage/repo-doctor).

## License

MIT
