# Handover: ONLYOFFICE DocSpace n8n nodes

State as of 2026-11-13. Published on npm: `@onlyoffice/n8n-nodes-docspace` **1.0.1** (2026-06-15). It is **verified
by n8n**: version 1.0.1 is listed in the n8n vetted community node registry. `develop` holds three fixes, tests and
CI changes that are not released yet.

## 1. Integration type

- **A plugin inside the host**, not a separate service. The package is an n8n community node installed into n8n.
  Because it is verified, users can also install it from the n8n nodes panel. The code runs inside the n8n process and
  calls the DocSpace portal that the user names in the credential.
- **ONLYOFFICE product: DocSpace**, through these interfaces:
  - the REST API `api/2.0/...` (files, folders, rooms, users, settings);
  - chunked upload through `ChunkedUploader.ashx` after `create_session`;
  - async file operations (copy, move, delete, archive, bulk download) through `api/2.0/files/fileops`, polled until
    they finish;
  - webhooks: the trigger registers a webhook through `api/2.0/settings/webhook` and receives signed deliveries.
- **Authentication:** API Key (`Bearer`), Basic Auth (email and password), OAuth2 (the authorization server
  defaults to `https://oauth.onlyoffice.com`; the portal URL is taken from the `aud` claim of the access token), and a
  Personal Access Token (`Authorization: <token>` without `Bearer`). The trigger has no OAuth2 because the OAuth server
  does not issue webhook scopes.
- **Versions:** every API call in the code links to the DocSpace-server sources at tag `v3.0.4-server`. The tests pin
  n8n **2.40.7** and Node 24. The package uses n8n nodes API version 1 in `strict` mode.
- **Why this is a separate package from the Docs (Document Server) nodes:** they target different products with
  different access models. DocSpace is a portal with users, rooms and a REST API with user-level authentication. Docs
  is a Document Server that you reach by URL and a shared JWT secret. If both lived in one node, a user could pick a
  credential that does not fit the operation. Separate packages also let users install only the product they run,
  let each package be released on its own, and let this package be verified by n8n without depending on the other.
- **History:** the node was first written in 2025 inside a fork of the n8n monorepo
  (`packages/nodes-base/nodes/Onlyoffice…`) and moved to this standalone package in January 2026. That is why `git
blame` shows old paths and `vanyauhalin` as the author of most of the description.

## 2. Main features

1. **Files:** create (document, spreadsheet, presentation, PDF form), upload (binary or text content, in 10 MB
   chunks), download (with optional format conversion, or as text), copy, move, delete (to the trash), rename or
   update, get info, get a shared link.
2. **Folders:** create, list contents with search, get history filtered by dates, copy, move, delete, update, get
   info, get a shared link.
3. **Rooms:** create (form filling, collaboration, custom, public, virtual data room), archive, update, search, get
   info, get a shared link, invite a user with a role, remove a user, change a user's role, search the users of a room.
4. **Users:** invite, search, get, update, enable, disable, delete.
5. **Trigger:** 29 events (users, groups, files, folders, rooms), or All Events. Each event becomes one item
   `{ event, payload, webhook }`.
6. **Typical chain:** Trigger (File Uploaded) → Download File → processing → Upload File → Get File Shared Link.
7. Every operation can also be used as an AI Agent tool (`usableAsTool`).

## 3. Build

- Toolchain from `mise.toml`: Node 24.13.0 and pnpm 10.28.1. Node 22 also builds. Do not use pnpm 12: it creates
  `pnpm-workspace.yaml` and fails with `ERR_PNPM_IGNORED_BUILDS`.
- `pnpm install --frozen-lockfile && pnpm build && pnpm lint && pnpm test`. The build tool is
  `@n8n/node-cli` 0.32.1.
- n8n strict mode forbids runtime dependencies (the only peer dependency is `n8n-workflow`), most globals, and any
  change to `eslint.config.mjs`. There are no private packages.
- Unit tests (`pnpm test`) need nothing external, and they are the only tests in CI.
- Automation tests (`bash test/docker.sh automation`) need Docker and a **test DocSpace portal** whose owner or admin
  login is passed in the environment (`DOC_SPACE_BASE_URL`, `DOC_SPACE_USERNAME`, `DOC_SPACE_PASSWORD`). They also
  download `cloudflared`. Never use a production portal: the tests create and delete rooms, files, an API key and a
  webhook, and then empty the new items from the trash.

### Local n8n with hot reload

1. Install n8n globally (`npm i -g n8n@2.40.7`, Node 24), then run `pnpm install --frozen-lockfile && pnpm build` in
   the repo.
2. Link the repo **without the npm scope**: `ln -s <repo> ~/.n8n/custom/node_modules/onlyoffice-docspace-n8n`. n8n's
   watcher does not follow a link under `@onlyoffice/`, so `npm link` and `pnpm dev` give no hot reload.
3. Run `pnpm exec tsc --watch` in the repo and start n8n with
   `N8N_DEV_RELOAD=true NODE_ENV=development N8N_SECURE_COOKIE=false n8n start`.
4. The nodes appear as `CUSTOM.onlyofficeDocspace` and `CUSTOM.onlyofficeDocspaceTrigger`. When they reload, the log
   prints `Hot reload triggered for CUSTOM`. Description changes may need a page refresh, and svg/json changes need a
   restart.
5. For the trigger, the portal must reach n8n through a public URL. Run a tunnel
   (`cloudflared tunnel --url http://localhost:5678`) and start n8n with `N8N_WEBHOOK_URL=<tunnel URL>`.

## 4. Publishing

There are two channels: **npm**, and the **n8n verified community node registry**. The full procedure is in
`.claude/skills/release/SKILL.md`. In short:

- Bump `version` and move the `CHANGELOG.md` entries to the new version, then open the PR `Release/x.y.z` from
  `develop` to `master`. Releases 1.0.0 and 1.0.1 were done this way.
- When a push to `master` changes `package.json`, `create-tag.yml` creates the tag `v<version>`. On the GitHub mirror
  (`github.com/ONLYOFFICE/onlyoffice-docspace-n8n`), the tag starts `release.yml`. It runs
  `pnpm publish --provenance --access public` with npm Trusted Publishing (no token; this works only on GitHub
  Actions) and creates a GitHub release with the `.tgz`.
- **n8n verification:** the n8n registry (`https://api.n8n.io/api/community-nodes`) lists each verified version
  with its tarball checksum, and verified installs in n8n use that version. After an npm release, check that the new
  version appears there. The Audit workflow runs `npx @n8n/scan-community-package @onlyoffice/n8n-nodes-docspace`,
  the scanner n8n uses for verification. It scans the **published** npm version, not the working tree, so re-run
  Audit after a release.
- npm does not accept the same version twice. If a publish fails after the upload, release the next patch version.
- After a release, merge `master` back into `develop`.

## 5. Implicit knowledge

- **`fileops` results come in no fixed order.** A finished folder copy or move also lists the destination folder.
  Pick the result by id or `parentId`, never by position.
- **Use the item index everywhere.** Pass `i` to `getNodeParameter` and to every helper, and never pass a loop
  counter such as a chunk index. Both the credentials and `pairedItem` depend on it.
- **The OAuth2 base URL comes from the access token's `aud` claim**, not from a credential field.
- **The webhook signature** is the HMAC-SHA256 of the **raw body** with the webhook secret, in upper-case hex with the
  prefix `sha256=`, compared with `timingSafeEqual`. A parsed and re-serialized body gives a different hash. The
  `HEAD setup` webhook answers 200 without a signature, because DocSpace checks the URL with it. A changed
  `secretKey` takes effect only after the workflow is activated again, because the portal signs with the key it
  registered.
- **The portal registers only public webhook URLs** that answer its `HEAD` check. localhost and private IPs are
  rejected as "URL host is in the blacklist". Deactivating a workflow deletes the webhook, but stopping n8n leaves it
  on the portal.
- **Trigger events are ordered by bit value**, not alphabetically, and `0` means All Events. DocSpace 3.7 has event
  bits above 2^31.
- **Delete File and Delete Folder move the item to the trash.** It stays there even after its room is deleted.
- **A binary output item keeps the input item's JSON** (file info only when the input JSON is empty), so chains keep
  their context.
- **The automation tests are local only.** They change a real portal, and the trigger test needs a Cloudflare quick
  tunnel. `test/run.sh` refuses them when `CI` is set. With n8n 2.x, a trigger workflow must be published
  (`n8n publish:workflow`) before `n8n start`. vitest sets `NODE_ENV=test`, and the n8n CLI then silently does
  nothing, so setup forces `production`.
- **Every API call has a comment with a DocSpace-server source link above it.** These comments are the only API
  reference in the code; add one for every new call.
- **CI runs on Gitea Actions** (`git.onlyoffice.com`), and the repository is mirrored to GitHub. `paths-ignore`
  skips Markdown-only and `.github/**`-only pushes, so use `workflow_dispatch` to run a changed workflow.

## 6. Known issues and tech debt

- **There are no unfinished branches.** The remote has only `develop` and `master`.
- **`CHANGELOG.md` `[Unreleased]` says there are no changes, but `develop` has three fixes since v1.0.1**
  (`git log --no-merges v1.0.1..origin/develop -- nodes`). Add them before the next release.
- `pnpm lint` passes with 4 warnings (`options-sorted-alphabetically`) on the "Type" options of Create File, Create
  Room, Invite User and Update User. The options are listed by their DocSpace value. Reordering them changes only the
  display, not the stored values.
- `OnlyofficeDocspaceTrigger.node.ts` has an `eslint-disable-next-line` with no `-- reason`, and
  `GenericFunctions.ts` disables `no-explicit-any` for the whole file.
- `OnlyofficeDocspace.node.ts` has about 4400 lines, with all resources in one file.
- `test.yml` uses `actions/checkout@v4`, while the other workflows use v7.
- The automation suite does not cover user management (invite, update, enable, disable, delete), room members
  (invite, remove, change role, search), or the OAuth2 and Personal Access Token credentials. Only unit tests with a
  mocked portal cover them. Check them by hand (see "Smoke checks").

## 7. Plans and commitments

There are no open plans and no commitments to customers or partners.

## Smoke checks

Automated: the unit tests cover every operation and the trigger lifecycle with a mocked portal, in CI. The local
automation suite (`bash test/docker.sh automation`) runs on a real portal and covers files, upload and download,
folders, rooms without members, getting and searching users, Basic Auth, API Key, a wrong key, and a real webhook
delivery to the trigger.

Manual, before a release, on a **test portal** with test users only. These operations send real invitation emails
or need an interactive OAuth sign-in, so they are not automated.

- [ ] Install the packed `.tgz` (or the published version) through **Settings → Community Nodes** in a clean n8n.
      Both nodes and all four credentials appear.
- [ ] Credential tests: API Key, Basic Auth and Personal Access Token pass; a wrong token fails.
- [ ] OAuth2: connect the credential (sign-in in the popup), then run Get Folder Contents of My Documents.
- [ ] Personal Access Token: run Search Room.
- [ ] Users: Invite User (a test address), Update User, Disable User, Enable User, Delete User.
- [ ] Rooms: Invite User to Room with a role, Update User in Room (change the role), Search User in Room, Remove
      User from Room. The role lists match the room type.
- [ ] Trigger through a tunnel: activate a workflow with File Uploaded. A webhook appears in DocSpace → Developer
      Tools → Webhooks. Upload a file and the workflow runs once. Deactivate it and the webhook disappears.
- [ ] The chain Trigger (File Uploaded) → Download File (binary, and As Text) → Upload File → Get File Shared Link.
- [ ] One error case with and without **Continue On Fail**. Two input items produce two output items with the right
      `pairedItem`.
- [ ] Use the node as a tool of an AI Agent and let it call one search operation.
