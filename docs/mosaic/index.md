# Mosaic

*Describes Mosaic v0.16.1, Aperture v0.8.0, Reel v0.3.0 and datahelix v0.7.0; checked 8 Dec 2026.*

Mosaic stores records described by a LinkML schema, and serves them over REST, GraphQL and MCP.
LinkML is a language for describing data models, written in YAML. Mosaic checks each record
against the schema and keeps its provenance: who changed what, and when
([package description](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/pyproject.toml#L6-L8)).
It used to be called Hippo; since version 0.16.0 the old `hippo` aliases and names are gone
([README](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/README.md?plain=1#L3-L6)).

## Status

- Version 0.16.1, certified with Aperture. Released 23 Nov 2026
  ([changelog](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/CHANGELOG.md?plain=1#L5));
  the pair is in the [composition lock](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/certification/composition.lock.json#L16-L31).
- The image is `ghcr.io/datahelix-platform/mosaic`
  ([release workflow](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/.github/workflows/release.yml#L91)).
  The Python package, `datahelix-mosaic`, is not on PyPI, the public index of Python packages;
  the name `mosaic` there is an unrelated project (checked 8 Dec 2026).

## What it does today

- **REST always; GraphQL and MCP when asked.** `mosaic serve` adds GraphQL at `/graphql` with
  `--graphql`, and MCP at `/mcp` with `--mcp`; each needs its optional extra
  ([options](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/cli/main.py#L84-L111),
  [server](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/serve/__init__.py#L79-L123)).
  GraphQL is a query language for web APIs. MCP, the Model Context Protocol, lets AI agents call tools.
- **GraphQL** gives each record type queries to get, list, search and count records, and
  mutations to create, update and supersede them and to mark them available or not
  ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/graphql/resolvers.py#L1865-L1975)).
- **MCP is read-only.** It describes the schema
  ([resources](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/server.py#L207-L236)),
  and checks, counts, searches and runs queries written as a QuerySpec: a query as data, naming a
  record type and the conditions on it
  ([tools](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/server.py#L352-L669)).
- **The chat relay.** When `MOSAIC_EXON_URL` holds Reel's address, a `converseQuerySpec` mutation
  passes each chat turn to Reel
  ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/graphql/resolvers.py#L1983-L1998)).
  Mosaic checks every query Reel proposes and runs none of them
  ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L325-L386)).
  The variable keeps the name of Exon, the prototype Reel grew from
  ([Reel's changelog](https://github.com/datahelix-platform/reel/blob/v0.3.0/CHANGELOG.md?plain=1#L150-L151)).
- **Storage** in SQLite or PostgreSQL
  ([adapters](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/pyproject.toml#L73-L75));
  a Python client, `MosaicClient`
  ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/client.py#L43)).
- **No sign-in.** Mosaic checks no credentials. It reads who is acting from the
  `X-DataHelix-Actor` header, for provenance only
  ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/serve/routers/base.py#L1-L7),
  [middleware](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/middleware.py#L45-L56)).

## How it fits with the other parts

- [Aperture](../aperture/index.md) reads and writes data through Mosaic's GraphQL, on the same
  origin ([solo recipe](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md?plain=1#L1-L6)).
- [Reel](../reel/index.md) reads what Mosaic can query over MCP, once, when it starts
  ([Reel's code](https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L309-L316)).
  Chat turns reach Reel only through Mosaic's relay.

## How to try it

- [solo](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md):
  Mosaic and Aperture in one container, for your own schema and data.
- [demo](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo/README.md):
  the same, with a large synthetic brain bank dataset built in.
- On its own: Mosaic's quick-start check installs a source checkout, then runs
  `mosaic init --path biblio_qs`
  ([workflow](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/.github/workflows/quickstart.yml#L38-L47)).
  `mosaic init` takes no project name
  ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/cli/main.py#L14-L38)).

## Read next

- [How Aperture, Reel and Mosaic work together](../platform/src/developer/aperture-reel-mosaic.md):
  Mosaic's three surfaces, and which ones the chat uses.
- [Chat and query contracts](../platform/src/developer/chat-query-contracts.md): the QuerySpec,
  and the GraphQL and MCP operations, field by field.
- [Mosaic's changelog](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/CHANGELOG.md):
  what each release changed, and how to upgrade.
