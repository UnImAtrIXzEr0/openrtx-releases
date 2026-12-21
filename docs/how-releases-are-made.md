# How releases are made

This page is for maintainers. It explains where the releases in this repository come from, how
to find the one for a given build, and how to publish a stable release.

## Firmware test builds (`test-<date>-<commit>`)

They are published automatically, without any manual step:

1. A commit is pushed to the integration branch `claude/test-build-all` of
   [UnImAtrIXzEr0/OpenRTX](https://github.com/UnImAtrIXzEr0/OpenRTX).
2. The workflow *Build and test* (`.github/workflows/main.yml`) builds all radios and runs the
   unit tests.
3. If both are green, its job `publish-test-release` creates a **pre-release** here:
   - tag `test-YYYYMMDD-HHMM-<first 8 characters of the commit>`, time in UTC when the build
     finished;
   - title `Test build <commit> (<commit time in CET/CEST>)`. That is the same time the radio
     shows under *Info > Build*;
   - files `openrtx_<radio>.*` for every radio, `SHA256SUMS` and `build-info.json`;
   - it is never marked as *latest*.
4. The same job deletes the oldest test builds, so the newest 15 are kept. It sorts by tag
   name, because GitHub gives all releases of this repository the same creation date.

Only a **push** to the integration branch publishes. Builds of pull requests, of other
branches and of `master` do not.

The job needs, in the settings of the OpenRTX fork (*Settings > Secrets and variables >
Actions*):

| Name | Kind | Content |
| --- | --- | --- |
| `RELEASES_REPO` | variable | `UnImAtrIXzEr0/openrtx-releases` |
| `RELEASES_TOKEN` | secret | Fine-grained token with *Contents: read and write* on this repository only |

Without the token the job writes a warning and publishes nothing; the build stays green. When
the token expires, renew it and save it again under the same name.

## qRTX test builds (`qrtx-test-<date>-<commit>`)

They work the same way, from the release job of
[UnImAtrIXzEr0/qRTX](https://github.com/UnImAtrIXzEr0/qRTX) with its own `RELEASES_REPO` and
`RELEASES_TOKEN`. The newest 10 are kept.

## Finding the release of a build

The radio shows the first 7 characters of the commit under *Info > Build*. The release tag
ends with the first 8. This block downloads the release of one commit and flashes it only if
the release exists. Replace the commit and the folder name:

```
SHA=1cb2c051
DIR=~/rt3s-test; rm -rf "$DIR"; mkdir -p "$DIR"; cd "$DIR" || exit 1
TAG=$(curl -s "https://api.github.com/repos/UnImAtrIXzEr0/openrtx-releases/releases?per_page=50" | grep -o "\"tag_name\": *\"test-[0-9-]*$SHA\"" | head -1 | sed 's/.*"\(test-[^"]*\)"/\1/')
if [ -z "$TAG" ]; then echo "ERROR: no release for $SHA, nothing flashed"; else
  echo "Release: $TAG"
  if curl -fL -o openrtx_mduv3x0.bin "https://github.com/UnImAtrIXzEr0/openrtx-releases/releases/download/$TAG/openrtx_mduv3x0.bin" && [ -s openrtx_mduv3x0.bin ]; then
    ls -l openrtx_mduv3x0.bin; radio_tool -l; radio_tool -d 0 -f -i openrtx_mduv3x0.bin
  else echo "ERROR: download failed, nothing flashed"; fi
fi
```

To check that a release exists without downloading it:

```
git ls-remote --tags https://github.com/UnImAtrIXzEr0/openrtx-releases.git | grep 1cb2c051
```

A test build is pruned after 15 newer ones. To keep one, publish it as a stable release (below).

## Stable releases (`vX.Y.Z`)

Stable releases are made by hand, only after a test build has been tested on a radio and merged
into `master`. Nothing publishes them automatically.

1. Pick the test build whose commit was merged into `master`. The merge commit on `master` has
   another hash, but the same files, so the test build is the right binary. Note its tag.
2. Download all its files: `openrtx_*`, `SHA256SUMS` and `build-info.json`.
3. On this repository: *Releases > Draft a new release*.
   - *Choose a tag*: type the new version, for example `v0.6.0-db2oe.1`, and create it on `main`.
   - Title: `OpenRTX DB2OE edition vX.Y.Z`.
   - Notes: what changed since the last stable release, the tested radio and test build, and
     a link to the test release and to the `master` commit.
   - Attach the downloaded files unchanged, so the checksums stay valid.
   - Leave *Set as a pre-release* off and *Set as the latest release* on.
4. Publish, then update the table under *Downloads* in the README if needed.

With the GitHub command line the same steps are:

```
TAG=test-YYYYMMDD-HHMM-xxxxxxxx
VER=v0.6.0-db2oe.1
mkdir -p ~/release-$VER && cd ~/release-$VER
gh release download "$TAG" -R UnImAtrIXzEr0/openrtx-releases
sha256sum -c --ignore-missing SHA256SUMS
gh release create "$VER" ./* -R UnImAtrIXzEr0/openrtx-releases --target main \
  --title "OpenRTX DB2OE edition $VER" --notes-file ~/NOTES-$VER.md --latest
```

Write the notes to `~/NOTES-<version>.md` first, outside the folder that is uploaded. Stable
releases are never pruned.
