# Architecture

*Describes Mosaic v0.16.1, Aperture v0.8.0, Reel v0.3.0 and datahelix v0.7.0; checked 8 Dec 2026.*

This page shows how the parts of DataHelix connect and where they run. For the chat path in
depth, read [How Aperture, Reel and Mosaic work together](developer/aperture-reel-mosaic.md).

## The picture

This is the `demo-reel` recipe, the one setup that runs every part that ships. The `solo` and
`demo` recipes are the same without Reel.

```mermaid
flowchart LR
    subgraph browser["Your browser"]
        ap["Aperture web app"]
    end
    subgraph demo["demo container"]
        gw["nginx gateway<br/>port 8080: app files and /graphql<br/>port 8100: /mcp only"]
        mo["Mosaic<br/>REST, GraphQL and MCP"]
        db[("SQLite database")]
    end
    subgraph reelbox["reel container"]
        reel["Reel<br/>POST /turn"]
    end
    llm(["Language model provider"])
    ap -- "loads the app, then sends GraphQL" --> gw
    gw --> mo
    mo --> db
    mo -- "chat turns" --> reel
    reel -- "reads the schema once, at startup (MCP)" --> gw
    reel -- "asks for a query" --> llm
```

Where each line comes from:

- **Two containers, one published port.** The browser reaches only port 8080; port 8100 stays
  inside the Docker network
  ([compose file](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/docker-compose.yml#L29-L33)).
- **The gateway.** Port 8080 serves Aperture's files
  ([nginx.conf](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/nginx.conf#L4-L6))
  and passes `/graphql` to Mosaic
  ([nginx.conf](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/nginx.conf#L25-L26)).
  Port 8100 passes only `/mcp`
  ([nginx.conf](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/nginx.conf#L56-L59)).
- **Mosaic** runs with GraphQL and MCP turned on
  ([supervisord.conf](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/supervisord.conf#L11)).
  The demo dataset is built into a SQLite database
  ([build script](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo/build-dataset.sh#L36)).
- **Mosaic sends chat turns to Reel** because the compose file sets `MOSAIC_EXON_URL`
  ([compose file](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/docker-compose.yml#L34-L37)).
  Reel reads Mosaic over MCP at `MOSAIC_MCP_URL`
  ([compose file](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/docker-compose.yml#L68-L69)).
- **Reel is the only part that talks to a language model.** Neither Reel nor Mosaic holds
  credentials of its own; the recipe passes them in
  ([ide compose file](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/ide/docker-compose.yml#L194-L198)).

## The parts

- **[Aperture](../../aperture/index.md)** runs in the browser. It talks only to Mosaic, through the
  gateway, over GraphQL
  ([data code](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/data/mosaicSource.ts)).
- **[Mosaic](../../mosaic/index.md)** is the only part that stores data and runs queries. It
  serves REST, plus GraphQL and MCP when they are switched on, as they are here
  ([server code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/serve/__init__.py#L100-L123),
  [the stack's command](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/supervisord.conf#L11)).
  It also passes chat turns to Reel and checks what Reel proposes.
- **[Reel](../../reel/index.md)** plans queries from plain English. It never runs them
  ([README](https://github.com/datahelix-platform/reel/blob/v0.3.0/README.md?plain=1#L8-L9)).
- **The nginx gateway** belongs to the recipe, not to a component. It gives the browser one
  address for the app and its data.

## Reading data

1. The browser loads Aperture's files from the gateway.
2. Aperture sends GraphQL queries to `/graphql`, and the gateway passes them to Mosaic.
3. Mosaic answers from its database.

## A chat turn

1. You type a request in the chat panel. Aperture sends it to Mosaic as the GraphQL call
   `converseQuerySpec`
   ([code](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/data/conversation.ts#L241-L299)).
2. Mosaic passes the request on to Reel's `POST /turn`
   ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L212-L238)).
   Mosaic offers this call only when `MOSAIC_EXON_URL` is set
   ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L30-L34)).
3. Reel asks the language model for a query in the platform's query format, a QuerySpec. It
   returns either a proposed query or a question back to you
   ([code](https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L139)).
4. Mosaic checks every proposal against the schema before passing it on, and never runs it
   ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L203-L205),
   [the check](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L325-L386)).
5. Aperture puts the proposal into its query builder as a draft
   ([code](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/QueryBuilderView.tsx#L602-L659)).
   Nothing runs until you run it. Then Aperture sends the query to Mosaic, which runs it.

[How Aperture, Reel and Mosaic work together](developer/aperture-reel-mosaic.md) covers errors,
follow-up questions and rewording an earlier turn.
[Chat and query contracts](developer/chat-query-contracts.md) has the exact formats.

## Sign-in

- Mosaic has no sign-in of its own. It records who made each change from the
  `X-DataHelix-Actor` header, for provenance
  ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/middleware.py#L46-L88)).
- In `solo`, sign-in is optional. With `AUTH_MODE` set to `htpasswd` or `oidc`, nginx checks every
  request with an oauth2-proxy, which holds the sign-in session
  ([README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md?plain=1#L17-L20),
  [README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md?plain=1#L44-L47),
  [Dockerfile](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/Dockerfile#L36-L40)).
- `demo` and `demo-reel` have no sign-in. Their gateway sends a fixed `Authorization: Bearer demo`
  header ([demo](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo/nginx.conf#L23),
  [demo-reel](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/nginx.conf#L27)),
  which Mosaic v0.16.1 doesn't check
  ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/serve/routers/base.py#L1-L7)).
- Bridge, the planned sign-in gateway, isn't built.

## Where the parts run: the recipes

| Recipe | Containers | Mosaic and Aperture | Reel |
|---|---|---|---|
| `solo` | one | from their images | none |
| `demo` | one | from their images, with a dataset built in | none |
| `demo-reel` | two | as in `demo` | from its image, pinned by digest |
| `ide` | one per part, behind a gateway | each from its image or from your source checkout | from its image or your source checkout |

Sources: the README summaries of
[solo](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md?plain=1#L1-L6),
[demo](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo/README.md?plain=1#L1-L6),
[demo-reel](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/README.md?plain=1#L1-L6)
and [ide](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/ide/README.md?plain=1#L1-L6);
the Reel image in
[demo-reel's compose file](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/docker-compose.yml#L62);
and the image and source options in
[ide's compose file](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/ide/docker-compose.yml#L199-L226).
No recipe runs Canon, Cappella or Bridge.

## How versions are tested together

- The composition lock names one Mosaic and one Aperture, by version and image digest
  ([lock](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/certification/composition.lock.json#L16-L31)).
- When either one releases, a bot opens a pull request that moves that pin
  ([workflow](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/.github/workflows/bump-lock.yml#L3-L11)).
  A certification run boots the new pair and runs the tests. A green merge adds a tag naming the
  pair, such as `certified/aperture-0.8.0+mosaic-0.16.1`
  ([lock notes](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/certification/composition.lock.json#L2-L12)).
- `solo`, `demo` and `demo-reel` build from the locked pair, by digest
  ([demo-reel Dockerfile](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/Dockerfile#L23-L24)).
  Each of the three has a `check_pins.py` that compares its pins with the lock
  ([solo's](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/check_pins.py)).
- Reel is outside the lock. Whether it should join is an open question:
  [Should Reel be certified with Mosaic and Aperture?](https://github.com/datahelix-platform/datahelix/issues/146)

## Not in the picture

- **Canon** and **Cappella** live in this repo and have code, but no recipe runs them and they
  aren't actively developed. The [overview](overview.md) has the details.
- **Bridge** isn't built.

## Read next

- [How Aperture, Reel and Mosaic work together](developer/aperture-reel-mosaic.md)
- [Chat and query contracts](developer/chat-query-contracts.md)
- The component pages: [Mosaic](../../mosaic/index.md), [Aperture](../../aperture/index.md),
  [Reel](../../reel/index.md)
