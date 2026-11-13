# CLAUDE.md

n8n community node package `@onlyoffice/n8n-nodes-docspace`. It has two nodes: **ONLYOFFICE DocSpace** (File, Folder,
Room and User, 35 operations) and **ONLYOFFICE DocSpace Trigger** (webhooks). It has four credentials: API Key, Basic
Auth, OAuth2 and Personal Access Token. The package is verified by n8n.

Load the skills before working: `onlyoffice-n8n-docspace` (repo map, auth, requests, trigger) and
`onlyoffice-n8n-docspace-development` (n8n API, lint, tests, review). Use the `release` skill to cut a release.
Background and history are in `HANDOVER.md`.

## Commands

```bash
pnpm install --frozen-lockfile   # Node 24.13.0 / pnpm 10.28.1 from mise.toml; never pnpm 12
pnpm build                       # -> dist/
pnpm lint                        # n8n-node lint (strict); must exit 0, no new warnings
pnpm test                        # unit tests, offline, seconds (the only suite in CI)
bash test/docker.sh automation   # real n8n against a real DocSpace portal + Cloudflare tunnel, local only
```

Run the automation tests only after the user confirms and names a test portal. They need `DOC_SPACE_BASE_URL`,
`DOC_SPACE_USERNAME` and `DOC_SPACE_PASSWORD` in the environment, and they create and delete rooms, files, an API key
and a webhook.

## Layout

- `nodes/OnlyofficeDocspace/OnlyofficeDocspace.node.ts`: about 4400 lines. It holds the description,
  `methods.listSearch` and `execute` (a `switch` on the resource, then on the operation).
- `nodes/OnlyofficeDocspace/GenericFunctions.ts`: credential resolution, JSON/buffer/form-data requests, `fileops`
  polling.
- `nodes/OnlyofficeDocspace/OnlyofficeDocspaceTrigger.node.ts`: webhook registration and signature check.
- `credentials/*.credentials.ts`, `docs/` (user docs linked from the node), `test/unit`, `test/automation`.

## Rules

- Never rename parameter `name`s, operation `value`s, `authentication` values, credential fields or output keys, and
  never change a default on the existing node version. Saved user workflows depend on them.
- Send HTTP only through the `GenericFunctions.ts` helpers and pass the item index `i`. Put a DocSpace-server source
  link above every new API call. Await async `fileops` with `docspaceResolveAsyncApiResponse` and pick their results
  by id, not by position.
- The trigger starts a workflow only for a delivery with a valid `x-docspace-signature-256`. The trigger has no
  OAuth2.
- No runtime `dependencies`, no lifecycle scripts, no edits to `eslint.config.mjs`. Lint disables are inline with `-- reason`.
- Never add the automation tests to CI.
- A bug fix comes with a unit test that fails without it. Add user-visible changes to `CHANGELOG.md` under
  `[Unreleased]`, to `README.md`, and to the matching `docs/` page.
- Prettier: tabs, single quotes, width 100. Format only the files you touched.
- Branch from `develop` as `feat/…`, `fix/…`, `chore/…` and open PRs to `develop` (Gitea). Commits use lower-case
  Conventional Commits with no `Co-Authored-By` trailer. Push, open PRs and bump `version` only when the user asks.
  Never put portal credentials in files, logs or commits.
