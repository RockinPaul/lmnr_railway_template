# Changelog

## 2026-12-02

- Laminar `v0.3.4` → `v0.3.5` (`frontend` and `app-server`). Upstream's work in this range is mostly UI and evaluation features: signal clusters, a value chart type for dashboards, agent version pages, versioned eval datasets, and optional OAuth sign-in for MCP clients. ClickHouse, Quickwit and PostgreSQL stay on the same images.
- Migrations still run on `frontend` start: PostgreSQL `0129`–`0139` and ClickHouse `84`–`89`. ClickHouse `88` adds a `spans_large_io` table that holds span inputs and outputs over 100 KiB apart from the `spans` row; `84` adds and materializes a bloom-filter index on `signal_events`. PostgreSQL `0129` deletes the long-lived ingest key that Laminar's hosted agent sandbox kept per project environment, a feature self-hosted deployments do not use; API keys you created yourself are not touched.
- New optional variables, none needed by this template: `MCP_RESOURCE_URL` (set `https://YOUR-APP-SERVER-DOMAIN/v1/mcp` on both `frontend` and `app-server` to let MCP clients such as Claude Code sign in with OAuth) and `S3_DATASETS_BUCKET` / `S3_HOSTED_EVALS_BUCKET` (eval datasets and hosted eval runs, with AWS credentials). `CLICKHOUSE_POSTGRES_CONNECTION_LIMIT` now defaults to 24; it only applies when ClickHouse's SQL access to Postgres entities is configured, which this template does not do.
- Upstream fixed SSO sign-ins being redirected to the server's bind address. This template binds Next.js to `::`, so OAuth sign-in is the flow that fix is for.
- The vendored Quickwit index definitions in `frontend/quickwit-indexes/` are byte-identical at `v0.3.5`.

### Upgrading an existing deployment

Nothing to change by hand: no variable was renamed or became required, and no service was added.

1. Optionally back up the `postgres` volume. Drizzle migrations only go forward, so returning to `v0.3.4` afterwards needs that backup.
2. Pull this repository's `main` into `frontend` and `app-server` (redeploy both; they move to the same Laminar version together). `clickhouse`, `quickwit` and `postgres` need no redeploy.
3. Watch the `frontend` log for the migrations. On an existing database they take seconds; the `signal_events` index build in ClickHouse `84` grows with the number of signal events you have.

Rehearsed on Railway on 2026-12-02: a one-click deploy of the v0.3.4 template with a user, workspace, project, API key and trace, then `frontend` and `app-server` moved to this release on the same volumes. PostgreSQL migrations 129 → 140, ClickHouse 83 → 89, data and key intact, old key still ingests, both healthchecks passed.

## 2026-11-02

- Laminar `v0.2.4` → `v0.3.2` (`frontend` and `app-server`), and **Quickwit `v0.8.2` → `v0.9.1`**, the version upstream's compose file moves to in the same range. Laminar now upserts its Quickwit index configs on startup. The vendored index definitions in `frontend/quickwit-indexes/` are byte-identical at v0.3.2.
- Per-feature LLM provider variables (`INPUT_EXTRACTION_LLM_PROVIDER` and the like) are replaced by a `llm_feature_routes` table. This template set none of them.
- Security-related: vulnerable `sharp` and `browserslist` dependencies bumped, search withholds snippets under a masking policy, API keys and CLI tokens read masked in dual mode.
- **The `frontend` healthcheck timeout is now 900 s** (set in the template definition). A fresh v0.3.2 deploy applied its Postgres migrations in 2 s, then spent about five minutes on ClickHouse migrations before answering; the 300 s default gave up six seconds before the server was ready.

### Upgrading an existing deployment

**Back up the `quickwit` volume first.** Quickwit 0.9 migrates its metastore on the first write, and going back to 0.8.2 needs that backup. Postgres and ClickHouse migrations run on `frontend` start as before.

## 2026-09-09

Initial release.

- Four services: `frontend`, `app-server`, `clickhouse`, `postgres`, each built
  from its own directory in this repository.
- Pinned to Laminar `v0.2.4`, ClickHouse `26.5` and PostgreSQL `16`.
- Runs in Laminar's `LITE` mode, so RabbitMQ, Redis and Quickwit are not
  required. Full-text span search is the feature this gives up.
- The `app-server` wrapper adds an IPv6 bridge, because the upstream server
  binds IPv4 only and Railway's private network is IPv6.
- The `clickhouse` wrapper bakes in upstream's two configuration files, which
  its compose file bind-mounts, plus an IPv6 listener.
- The `frontend` wrapper waits for both stores before starting, so a first
  deploy does not crash-loop while they come up, and refuses to start with
  passwordless sign-in unless that is explicitly allowed.
- GitHub OAuth credentials are required. Without an identity provider,
  Laminar's self-hosted sign-in accepts any email address with no password.
- The `frontend` entrypoint exports `HOSTNAME=::` so Next.js binds IPv6.
  Railway injects `HOSTNAME` at run time and it overrides the image's ENV, so
  this cannot be set in the Dockerfile.
- The `frontend` healthcheck is `/api/auth/ok`. The site root redirects to the
  sign-in page, and Railway's healthcheck counts a redirect as a failure.
- Published to the Railway marketplace as `laminar` under Observability.
  The marketplace overview avoids `<angle-bracket>` placeholders: the publish
  pipeline strips them as HTML, even inside backticks, which silently turned a
  callback URL into `https:///api/auth/callback/github`.

## 2026-09-09, later

Two changes after review.

- **Added a fifth service, `quickwit`,** restoring full-text search over prompts
  and completions. Without it the search box returned no results silently: the
  lookup failed and the frontend swallowed the error, so it read as "no
  matches" rather than "search is off".
- **The frontend now carries Laminar's Quickwit index definitions.** The
  published image copies `lib/db/migrations` and `lib/clickhouse/migrations`
  into its standalone output but not `lib/quickwit/indexes`, so upstream's own
  startup code logged "Quickwit indexes directory not found" and created
  nothing. The three files are vendored at the same tag as the image; see
  `frontend/quickwit-indexes/README.md` before bumping it.
- **The sign-in guard now accepts any of Laminar's five identity providers,**
  not just GitHub. Previously a team on Google Workspace or Okta had to set
  `ALLOW_PASSWORDLESS_SIGNIN=true` to get past the check, which read as opting
  into an open deployment when they had a perfectly good provider configured.
  The variable groups mirror upstream's own checks, so a partial group (two of
  Okta's three values) is correctly treated as not configured.
- **The app-server now waits for Quickwit before starting.** It connects once
  at boot and, on failure, logs "Quickwit not available - skipping spans
  indexer workers" and never retries, so losing a DNS race against a
  sibling service disabled search for the life of the container.
