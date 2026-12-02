# Vendored Quickwit index definitions

These three files come from `frontend/lib/quickwit/indexes/` in
[lmnr-ai/lmnr](https://github.com/lmnr-ai/lmnr) at tag **v0.3.5**, the same tag
as the `ghcr.io/lmnr-ai/frontend` image this template pins (Apache-2.0). They
were last re-fetched on 2026-12-02 and were byte-identical to the v0.3.2 copy.

They were vendored because the v0.2.4 frontend image did not include them:
its Dockerfile copied `lib/db/migrations` and `lib/clickhouse/migrations` into
the standalone output but not `lib/quickwit/indexes`. Upstream's Dockerfile has
copied this directory too since v0.3.1, so the copy here now overwrites the
image's own files with identical ones. Upstream's own startup
code reads that directory to create the search indexes, and without it logs
"Quickwit indexes directory not found, skipping index initialization", leaving
the search box returning no results forever.

**When bumping the image tag, re-fetch these files at the new tag.** Since the
image now ships them itself, this directory and the `COPY` in the Dockerfile can
be dropped in a later update, once a deploy without them is shown to create the
indexes.
