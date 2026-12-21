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

A test build is pruned after 15 newer ones. To keep one, publish it as a version release (below).

## Version numbers

Firmware and qRTX share one version line, the **DB2OE edition**: `1.0.0-beta.1`, `1.0.0-beta.2`,
..., then `1.0.0`. It is the fork's own line, not a version of the official OpenRTX (0.5 at the
moment) or of qdmr, and it does not start at 0.6 so it is never mistaken for an upstream release.
(`v0.6.0-db2oe.1` would even be, by semantic versioning, a pre-release *of* 0.6.0.)

The version comes from a git tag `v<version>` in
[UnImAtrIXzEr0/OpenRTX](https://github.com/UnImAtrIXzEr0/OpenRTX) and
[UnImAtrIXzEr0/qRTX](https://github.com/UnImAtrIXzEr0/qRTX). Nothing is edited in the source.
Only tags from `v1` on count, so upstream tags (`v0.x`) are never taken for a version.

| Where | Test build (no tag) | Build of the tag `v1.0.0-beta.1` | 3 commits later |
| --- | --- | --- | --- |
| Radio, *Info > Build* | `1cb2c05` | `1.0.0-beta.1` | `1.0.0-beta.1+3` |
| Radio, *About* | no version line | `1.0.0-beta.1 (1cb2c05)` | `1.0.0-beta.1+3 (abc1234)` |
| USB identification (`ORTX?`) | `1cb2c05` | `1.0.0-beta.1+1cb2c05` | `1.0.0-beta.1+3.abc1234` |
| qRTX, *Help > About* | `Test build 0bb8f4c` | `Version 1.0.0-beta.1 (build 0bb8f4c)` | `Version 1.0.0-beta.1+3 (build ...)` |

Never sort releases by tag name as text: `beta.10` would come before `beta.2`. qRTX goes by the
publish date. The prune jobs only touch `test-*` and `qrtx-test-*`, never a version.

(This applies from OpenRTX PR 84 and qRTX PR 23 on. Older builds show only the commit.)

## Beta and stable releases (`vX.Y.Z-beta.N`, `vX.Y.Z`)

A version release holds the firmware **and** qRTX, both with the same version. It is made by hand,
from the files of tested builds, so the tested binary is exactly the released one. Releases,
tags and their names need the maintainer's OK.

1. Pick the commits to release in both repositories (merged into `master` of OpenRTX and `main`
   of qRTX).
2. Set the tag on both, e.g. `v1.0.0-beta.1`, and push it (*Releases > Draft a new release >
   Choose a tag*, target the commit, then cancel the draft; or `git tag v1.0.0-beta.1 <commit>`
   and `git push origin v1.0.0-beta.1`).
3. Each push of a `v*` tag is built and published here automatically as a candidate:
   `test-<date>-<commit>` titled *Beta candidate 1.0.0-beta.1 (...)* and
   `qrtx-test-<date>-<commit>` titled *qRTX beta candidate 1.0.0-beta.1 (...)*. The radio and
   qRTX already show the version.
4. Test the candidate firmware on a radio and the candidate qRTX. If something fails, fix it
   and use the next number (`beta.2`); a number is never reused. Candidates are pruned like test
   builds, so publish within 15 firmware / 10 qRTX builds.
5. Download the files of both candidates into one folder and join the checksums. The firmware's
   `build-info.json` keeps its name (qRTX reads it); qRTX's is `qrtx-build-info.json`.
6. Create the release `v1.0.0-beta.1` on `main` of this repository with all files:
   - Title: `OpenRTX DB2OE edition 1.0.0-beta.1` (stable: `... 1.0.0`).
   - Notes: what changed, the tested radio, links to both candidate releases and commits.
   - Beta: *Set as a pre-release* **on**. Stable: off, and *Set as the latest release* on.
7. Update the table under *Downloads* in the README if needed.

qRTX lists a beta in its firmware download without *Show test builds*. A qRTX built from a version
tag offers only version releases under *Check for Updates*, never automatic test builds. A build
after the tag (`1.0.0-beta.1+3`, e.g. a test build of `main`) is a test build: it is offered test
builds as before.

With the GitHub command line, steps 5 and 6 are:

```
FW=test-YYYYMMDD-HHMM-xxxxxxxx         # firmware beta candidate
QRTX=qrtx-test-YYYYMMDD-HHMM-xxxxxxxx  # qRTX beta candidate
VER=v1.0.0-beta.1
mkdir -p ~/release-$VER/fw ~/release-$VER/qrtx ~/release-$VER/all && cd ~/release-$VER
gh release download "$FW" -R UnImAtrIXzEr0/openrtx-releases -D fw
gh release download "$QRTX" -R UnImAtrIXzEr0/openrtx-releases -D qrtx
(cd fw && sha256sum -c --ignore-missing SHA256SUMS) && (cd qrtx && sha256sum -c --ignore-missing SHA256SUMS) || exit 1
cp fw/* qrtx/* all/ && cat fw/SHA256SUMS qrtx/SHA256SUMS > all/SHA256SUMS
gh release create "$VER" all/* -R UnImAtrIXzEr0/openrtx-releases --target main --prerelease \
  --title "OpenRTX DB2OE edition ${VER#v}" --notes-file ~/NOTES-$VER.md
```

Write the notes to `~/NOTES-<version>.md` first. For a stable release replace `--prerelease`
with `--latest`. Version releases are never pruned.

To flash a version directly, without looking up a commit:

```
VER=v1.0.0-beta.1
DIR=~/rt3s-$VER; rm -rf "$DIR"; mkdir -p "$DIR"; cd "$DIR" || exit 1
if curl -fL -o openrtx_mduv3x0.bin "https://github.com/UnImAtrIXzEr0/openrtx-releases/releases/download/$VER/openrtx_mduv3x0.bin" && [ -s openrtx_mduv3x0.bin ]; then
  ls -l openrtx_mduv3x0.bin; radio_tool -l; radio_tool -d 0 -f -i openrtx_mduv3x0.bin
else echo "ERROR: no release $VER or download failed, nothing flashed"; fi
```
