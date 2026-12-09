## How to contribute

Government employees, public and members of the private sector are encouraged to contribute to the repository by **forking and submitting a pull request**.

(If you are new to GitHub, you might start with a [basic tutorial](https://help.github.com/articles/set-up-git) and check out a more detailed guide to [pull requests](https://help.github.com/articles/using-pull-requests/).)

Pull requests will be evaluated by the repository guardians on a schedule and if deemed beneficial will be committed to the master.

All contributors retain the original copyright to their stuff, but by contributing to this project, you grant a world-wide, royalty-free, perpetual, irrevocable, non-exclusive, transferable license to all users **under the terms of the license under which this project is distributed.**

## Releasing

Releases are published to npm from the `vite-migration` branch by `.github/workflows/release.yml`, using npm trusted publishing (OIDC). There is no npm token.

1. Bump the version: `npm version <version> --no-git-tag-version`. This updates `package.json` and both versions in `package-lock.json`. The version is `X.Y.Z` (published as `latest`) or `X.Y.Z-<id>.N`, for example `3.1.1-alpha.8` (published under the dist-tag `alpha`).
2. Merge to `vite-migration`.
3. The workflow runs when the version in `package.json` changes. It tests, lints, builds and packs, then publishes the tarball, pushes the tag `v<version>` and creates a GitHub release titled `common-lib-vue@<version>` (marked pre-release for `-<id>.N` versions).

If a run fails before `npm publish`, re-run it from Actions, Release, "Run workflow" on `vite-migration`, with the version as the input. If the version is already on npm, or the tag or release already exists, the workflow stops and the leftovers need manual cleanup.

One-time setup:

- On npmjs.com, package `common-lib-vue`, Settings, Trusted Publisher, GitHub Actions: organization `bcgov`, repository `common-lib-vue`, workflow filename `release.yml`, environment `npm`.
- A repository admin creates the GitHub environment `npm` (Settings, Environments), ideally restricted to the `vite-migration` branch.
