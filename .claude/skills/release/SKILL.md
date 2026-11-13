---
name: release
description:
  Step-by-step release of @onlyoffice/n8n-nodes-docspace - pre-release checks (unit, local automation against a test
  portal, manual checklist), version and CHANGELOG, the release PR from develop to master, the create-tag and release
  workflows that publish to npm from the GitHub mirror, and the n8n verified-registry check after publishing. Use
  when the user asks to prepare, cut or verify a release.
---

# Release

The package is published to npm by `.github/workflows/release.yml` **on the GitHub mirror**
(`ONLYOFFICE/onlyoffice-docspace-n8n`), with npm Trusted Publishing and provenance. There is no npm token, and nothing
is published by hand. The package is also verified by n8n, so a release is complete only when n8n lists the new
version. The agent prepares the commits and PRs; every push, PR, merge and request to a portal happens only after the
user confirms it.

## 1. Pre-release checks on `develop`

```bash
git fetch origin && git checkout develop && git merge --ff-only origin/develop
pnpm install --frozen-lockfile
pnpm build && pnpm lint && pnpm test   # lint: 0 errors and no warnings beyond the known 4
```

- The Audit and Test workflows of the last `develop` push are green.
- After the user confirms and names a **test** portal, run `bash test/docker.sh automation` with `DOC_SPACE_BASE_URL`,
  `DOC_SPACE_USERNAME` and `DOC_SPACE_PASSWORD` in the environment. Never write these values to files or logs.
- Run the manual checklist in `HANDOVER.md` → "Smoke checks". It covers user management, room members, OAuth2, PAT and
  the trigger, which the automation does not cover.

## 2. Version and CHANGELOG

1. Make sure `CHANGELOG.md` `[Unreleased]` lists every user-visible change since the last tag. Compare it with
   `git log --no-merges v<prev>..origin/develop -- nodes credentials` and add the missing entries under
   `### Added / Changed / Fixed`. On 2026-11-13, three fixes were missing.
2. Choose the version with semver: `Fixed` only → patch, `Added`/`Changed` → minor. A removed or renamed parameter,
   operation, credential field or output key → major, and that also needs `version: [1, 2]` on the node. Ask the user
   to confirm the version.
3. Create the branch `release/<version>` from `develop`.
4. In `package.json`, set `"version": "<version>"` and change nothing else.
5. In `CHANGELOG.md`:
   - rename `## [Unreleased]` to `## [<version>] - <YYYY-MM-DD>`;
   - add `## [Unreleased]` with `There are no noticeable changes in version [unreleased].` above it;
   - in the link definitions, add
     `[<version>]: https://github.com/onlyoffice/onlyoffice-docspace-n8n/compare/v<prev>...v<version>` and change
     `[Unreleased]` to compare from `v<version>`.
6. Run `pnpm build && pnpm lint && pnpm test` again and commit as `<version>`, as in the history.

## 3. Release PRs (after the user confirms each step)

1. Push `release/<version>` and open a PR to `develop`. Merge it after review.
2. Open the PR `Release/<version>` from `develop` to `master` in Gitea, as for 1.0.0 and 1.0.1. Merge it after
   review.
3. Because the push to `master` changes `package.json`, `create-tag.yml` creates the tag `v<version>`. On the GitHub
   mirror the tag starts `release.yml` with the jobs `build` → `npm` → `gh`.
4. Merge `master` back into `develop` (`git merge origin/master`) and push after confirmation.

## 4. Verify the publication

```bash
npm view @onlyoffice/n8n-nodes-docspace version                       # = <version>
npm view @onlyoffice/n8n-nodes-docspace@<version> dist.attestations   # provenance present
```

- On GitHub, a release `v<version>` exists with `onlyoffice-n8n-nodes-docspace-<version>.tgz` attached.
- If `create-tag` did not run, the user can start it from the GitHub Actions tab with `workflow_dispatch`.
- If `npm` failed before the upload, re-run the job. If the version was uploaded, it cannot be published again; fix
  the problem and release the next patch.
- Re-run the Audit workflow (`workflow_dispatch`) on `master`. Its last step scans the newly **published** version
  with `@n8n/scan-community-package`, the same scanner n8n uses for verification, and it must pass.

## 5. n8n verified registry (manual)

Check that n8n lists the new version:

```bash
curl -s 'https://api.n8n.io/api/community-nodes?filters%5BpackageName%5D%5B%24contains%5D=onlyoffice' \
  | grep -o '"npmVersion":"[^"]*"'
```

Both nodes (`onlyofficeDocspace`, `onlyofficeDocspaceTrigger`) must show `<version>`. Until they do, verified installs
keep the previous version. If the version does not appear after the scan passes, the user follows it up with n8n
through the n8n Creator Portal. The agent only reports the state.

## 6. Manual steps after publishing

- In a clean n8n, install `@onlyoffice/n8n-nodes-docspace` from **Settings → Community Nodes**, or from the nodes
  panel once the verified version is updated. Both nodes open.
- On a test portal, run Search Room with API Key and the File Uploaded trigger through a tunnel.
- Report to the user: the version, the npm and GitHub release links, the n8n registry state, and the checks that were
  run.
