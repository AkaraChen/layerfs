# Releasing @layerfs/node

> **Status:** Current general guide.

[Release builds](../../.github/workflows/nightly.yml) attaches five npm
tarballs to every stable and nightly GitHub Release, alongside the host,
bundle and source archives. Registry publication is a separate opt-in step.
Scheduled runs, forks and manual runs with `publish_npm` left off need no
npm credentials.

## Check a GitHub Release

The SDK archive is `layerfs-node-<version>.tgz`. Each native archive is
`layerfs-node-<platform>-<version>.tgz`, where the platform is
`darwin-arm64`, `darwin-x64`, `linux-x64-gnu` or `linux-arm64-gnu`. The
SDK pins all four optional packages to its own version.

| GitHub tag | npm version | npm tag if published |
| --- | --- | --- |
| `v2.0.2` | `2.0.2` | `latest` |
| `nightly-20261227-2300` with SDK base `2.0.1` | `2.0.1-nightly.202612272300` | `nightly` |

The nightly base comes from the [SDK manifest](../../api/node/package.json)
at the build commit. The [packager](../../api/scripts/node-packages.mjs)
sets the version and pins in staging only. The host jobs build with TLS.
Linux jobs check for dynamic OpenSSL dependencies and supply the same
OpenSSL notice for both Linux packages. macOS checks each architecture
with `lipo`. Each native build loads the SDK and reads its call table.
The Intel macOS cross-build skips that smoke check.

For a fork test, dispatch a nightly on the branch under test with `force`
enabled and `version` and `commit` empty. A manual fork nightly uses the
selected ref. Upstream nightlies build `main`. For release creation, make
sure the fork's default branch has the same workflow files as the build
commit. [GitHub restricts release creation](https://docs.github.com/en/rest/releases/releases#create-a-release)
when those files differ.

`manifest.json` lists all 13 archives with their SHA-256 digests.
`SHA256SUMS` covers the archives and the manifest. To try the SDK on Linux
x64 with glibc and Node 22 or later, download the checksums and the two
matching tarballs into an empty directory. Use the version from the release.

```bash
version=2.0.1-nightly.202612272300
sdk=layerfs-node-$version.tgz
addon=layerfs-node-linux-x64-gnu-$version.tgz
for file in "$sdk" "$addon"; do
  awk -v file="$file" '$2 == file' SHA256SUMS | sha256sum --check - || exit 1
done
unset LAYERFS_NATIVE
npm install --offline "./$sdk" "./$addon"
node --input-type=module -e 'import { table } from "@layerfs/node"; console.log(table.length)'
```

See [build and pack locally](../../api/README.md#package-and-install)
and [platform selection](../../api/node/README.md#platforms-and-addon-loading).

## Enable npm Trusted Publishing

1. The npm owner configures a [GitHub Actions trusted publisher](https://docs.npmjs.com/trusted-publishers/)
   for **each** of the [five package names](../../api/node/README.md#platforms-and-addon-loading).
   If a name is new, arrange its initial publication before configuring
   its package settings. Choose a fresh version for the workflow.
2. Enter organization `Ephemeral-AI-Lab`, repository `layerfs` and workflow
   filename `nightly.yml`. Leave the environment blank and allow direct
   `npm publish`. Keep the package repository URL pointed at that repository.
   No npm token or login step is needed.
3. Dispatch **Release builds** on upstream `main` with `publish_npm` enabled.
   For a stable release, give the new `vX.Y.Z` tag. For a nightly, leave
   `version` empty and use `force` if the commit already has a nightly.
   Leave `commit` empty so the source matches the dispatch SHA recorded in
   provenance. An older stable commit can still be released to GitHub alone.
4. After the GitHub Release succeeds, only `publish-npm` gets `id-token: write`.
   It downloads the five tarballs, checks all of them against the packaging
   job's hashes, then publishes the four platforms and finally the SDK with
   public access, provenance and the tag above. Check the version and
   provenance on npm for all five packages before announcing the release.

A failure can leave a partial publication. Inspect each package on npm
before taking further action. Never reuse a published version. The GitHub
Release remains available if the registry step fails.

The npm CLI package `@layerfs/cli` is separate. The
[2.0.0-rc.1 release instructions](https://github.com/Ephemeral-AI-Lab/layerfs/blob/ee0a1a32d72093380efce892a039dd9fe741d218/docs/develop/npm-release.md)
cover the historical single-addon SDK and CLI.
