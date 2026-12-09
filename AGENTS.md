# Releasing for a new nginx version

This repository packages `nginx-dav-ext-module` as `libnginx-mod-http-dav-ext` for the official
nginx.org Debian / Ubuntu APT repositories. There is one long-lived branch per nginx.org channel:

| Branch     | nginx.org channel | APT base URL                           | packagecloud repo secret       |
|------------|-------------------|----------------------------------------|--------------------------------|
| `stable`   | stable            | `https://nginx.org/packages/`          | `PACKAGECLOUD_REPO`            |
| `mainline` | mainline          | `https://nginx.org/packages/mainline/` | `PACKAGECLOUD_MAINLINE_REPO`   |

The branches carry their own `debian/changelog` and differ by the channel URL (`autobump.sh`,
`build.sh`, `Dockerfile-deb`), the packagecloud repository (workflow secret, links in `README.md`)
and a few example versions in comments. Apply any shared change (scripts, docs) to both branches,
for example with `git cherry-pick`.

A release is one pass over both branches. Pushing a **tag** starts the `Build and Deploy` workflow
(`.github/workflows/github-actions.yml`, `on: push: tags`): it builds the packages for every
os/dist of its matrix, attaches them to a **draft** GitHub release and uploads them to packagecloud.
Pushing a branch starts nothing.

All the commands below use:

```bash
R=darylounet/libnginx-mod-http-dav-ext
```

## 1. Check the new nginx versions are on the APT repository

`Dockerfile-deb` installs `nginx=<version>~<dist>` through APT, so the version must be in the APT
index (`dists/<dist>/nginx/binary-<arch>/Packages`), not only in the pool listing.

```bash
# Latest version of each channel (pool listing): first stable, then mainline
for c in "" mainline/; do
  curl -s https://nginx.org/packages/${c}debian/pool/nginx/n/nginx/ \
    | grep -o '">nginx_[^~]*~' | sed 's/^">nginx_//; s/~$//' | sort -Vu | tail -1
done
```

```bash
# APT index check: every os/dist of the workflow matrix, both architectures.
# CHANNEL is "" for stable or "mainline/" for mainline; V is the deb version, e.g. 1.30.9-1.
CHANNEL=""; V=1.30.9-1
for os_dist in debian/bookworm debian/trixie ubuntu/jammy ubuntu/noble ubuntu/resolute; do
  os=${os_dist%/*}; dist=${os_dist#*/}
  for arch in amd64 arm64; do
    curl -sf "https://nginx.org/packages/${CHANNEL}${os}/dists/${dist}/nginx/binary-${arch}/Packages" \
      | awk -v want="Version: ${V}~${dist}" 'BEGIN{RS="";FS="\n"} {p=0;f=0; for(i=1;i<=NF;i++){if($i=="Package: nginx")p=1; if($i==want)f=1} if(p&&f)found=1} END{exit !found}' \
      && echo "OK      ${os_dist} ${arch}" || echo "MISSING ${os_dist} ${arch}"
  done
done
```

Every line must say `OK`. Keep the os/dist list in sync with the workflow matrix
(`autobump.sh` also refuses to run when the matrix and nginx.org disagree).

## 2. Check for a new nginx-dav-ext-module version

```bash
head -1 debian/changelog     # packaged module version, the part before "+nginx-"
git ls-remote --tags --refs https://github.com/arut/nginx-dav-ext-module 'v*' \
  | sed -n 's|^.*refs/tags/v\([0-9][0-9.]*\)$|\1|p' | sort -V | tail -1
gh api repos/arut/nginx-dav-ext-module/compare/v<latest tag>...master --jq '"ahead_by=\(.ahead_by)"'
```

`autobump.sh` picks the latest `v*` tag by itself. `ahead_by` above 0 means unreleased upstream
commits. As of 2026-12-09 the latest tag is `v3.0.0` and `master` is identical to it.

## 3. Run `autobump.sh` on each branch

Run it from the repository root, on a clean checkout of the branch (`stable`, then `mainline`):

```bash
git checkout stable   && ./autobump.sh
git checkout mainline && ./autobump.sh
```

The script picks the latest nginx version of the channel and the latest module tag, checks the
workflow matrix against nginx.org, adds the `debian/changelog` entry (in Docker), commits it, tags
`webdav-ext-<module version>/nginx-<deb version>` (for example `webdav-ext-3.0.0/nginx-1.30.9-1`)
and pushes the **tags only**. It has `set -e`, so a failing step stops it before the tag.

The `.deb` version comes from `debian/changelog` of the tagged commit, so check the tag before the
workflow gets far:

```bash
TAG=webdav-ext-3.0.0/nginx-1.30.9-1
git rev-parse HEAD "$TAG^{commit}"         # the same hash twice
git show "$TAG:debian/changelog" | head -1 # 3.0.0+nginx-<new version>~bullseye
```

## 4. Push the branches

The script does not push the changelog commit to the branch:

```bash
git push origin stable mainline    # fast-forward
```

## 5. Wait for the builds

```bash
gh run list --repo $R --limit 4
gh run watch <run id> --repo $R --exit-status
```

Both runs (one per tag) must end in `success`.

## 6. Check the draft releases

```bash
gh api "repos/$R/releases?per_page=10" --jq '.[]|select(.draft)|[.id,.tag_name,(.assets|length)]|@tsv'

V=1.30.9-1; TAG=webdav-ext-3.0.0/nginx-$V
gh release view "$TAG" --repo $R --json assets --jq '.assets[].name' | sort
gh release view "$TAG" --repo $R --json assets \
  --jq "[.assets[].name | select(contains(\"+nginx-$V.\") | not)] | length"   # must be 0
```

Expect one `libnginx-mod-http-dav-ext_*.deb` per matrix entry (os/dist × amd64/arm64), plus
`libnginx-mod-http-dav-ext-dbgsym_*.deb` for the Debian dists, all carrying the new version. The
count follows the matrix: with 5 dists, 10 debs + 4 dbgsym = 14 assets per release.

## 7. Publish the releases

Published releases are not prereleases and have an empty body. The mainline release carries the
"Latest" badge, as the previous ones did. Publish stable first, then mainline:

```bash
gh api -X PATCH repos/$R/releases/<stable release id>   -F draft=false -f make_latest=false
gh api -X PATCH repos/$R/releases/<mainline release id> -F draft=false -f make_latest=true
gh api repos/$R/releases/latest --jq .tag_name    # the mainline tag
```

Check "Latest" with the API call above: `gh release list` can show a different one.

## Recovery: a tag was pushed on the wrong commit

A tag on a commit whose changelog is not the new version builds mislabeled packages and still
starts the workflow.

```bash
gh run cancel <run id> --repo $R
git push origin ":refs/tags/$TAG" && git tag -d "$TAG"
# Deleting the tag does not delete its draft release: remove the stale assets, or they get
# published together with the new ones.
gh api "repos/$R/releases?per_page=10" --jq '.[]|select(.draft)|.assets[]|select(.name|contains("+nginx-<wrong version>."))|[.id,.name]|@tsv'
gh api -X DELETE repos/$R/releases/assets/<asset id>
```

Then start again from step 3 (commit first, tag after).

## Not verifiable from the command line

The packagecloud upload happens in the workflow step `Deploy to packagecloud`. A failure there
shows in the run, but the repository content can only be checked on packagecloud.io (links in
`README.md`).
