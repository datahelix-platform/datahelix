# Aperture

*Describes Mosaic v0.16.1, Aperture v0.8.0, Reel v0.3.0 and datahelix v0.7.0; checked 8 Dec 2026.*

Aperture is the web app: query builder, results table, record pages and chat panel. It runs in
your browser and is built from what Mosaic's GraphQL reports about the schema, with no hand-written
screen per record type
([code](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/data/schemaModel.ts#L15-L20)).
It is a React app built with Vite
([package file](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/package.json#L2-L4)).

## Status

- Version 0.8.0, certified with Mosaic. Released 23 Nov 2026
  ([changelog](https://github.com/datahelix-platform/aperture/blob/v0.8.0/CHANGELOG.md?plain=1#L8));
  the pair is in the [composition lock](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/certification/composition.lock.json#L16-L31).
- It needs Mosaic 0.16.0 or later, and Reel 0.3.0 or later when the chat panel is on
  ([compatibility](https://github.com/datahelix-platform/aperture/blob/v0.8.0/README.md?plain=1#L46-L52)).
- The image is `ghcr.io/datahelix-platform/aperture`
  ([changelog](https://github.com/datahelix-platform/aperture/blob/v0.8.0/CHANGELOG.md?plain=1#L80-L81)).
  The repo also holds a small Python package, `datahelix-aperture` 0.1.0, with no command-line tool
  ([package file](https://github.com/datahelix-platform/aperture/blob/v0.8.0/pyproject.toml#L5-L22)).
  It is not on PyPI, the public index of Python packages; the name `aperture` there is an
  unrelated project (checked 8 Dec 2026).

## What it does today

- **Browse:** a table for each record type, a page for each record, and create and edit forms
  where Mosaic offers them
  ([code](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/features/collections/CollectionMain.tsx#L84-L139)).
- **Query:** the builder picks a record type and adds conditions on its fields and on linked
  records ([code](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/QueryBuilderView.tsx#L52-L58)).
- **Chat:** the panel appears only when Mosaic offers the chat mutation
  ([code](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/data/conversation.ts#L140-L197)).
  A proposed query fills the builder as a draft and runs only when you press Run
  ([code](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/QueryBuilderView.tsx#L602-L640)).
- **Graph:** a graph view of links between records, using Mosaic's `neighbors` query when offered
  ([changelog](https://github.com/datahelix-platform/aperture/blob/v0.8.0/CHANGELOG.md?plain=1#L62-L64)).
- **No sign-in of its own:** behind a sign-in proxy, it shows who you are
  ([web README](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/README.md?plain=1#L76-L79)).

## How it fits with the other parts

- It talks only to [Mosaic](../mosaic/index.md)'s GraphQL, at one address, `VITE_GRAPHQL_URL`. The
  recipes serve it at `/graphql` on the same origin
  ([code](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/data/endpoint.ts#L3-L25)).
- It never calls [Reel](../reel/index.md). Each chat turn goes to Mosaic, which passes it to Reel
  and checks the answer
  ([demo-reel README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/README.md?plain=1#L35-L41)).

## How to try it

- [demo](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo/README.md):
  Aperture and Mosaic with a large synthetic brain bank dataset, and nothing to set up.
- [demo-reel](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/README.md):
  the same plus Reel, so the chat panel works. It needs credentials for a language model.
- [solo](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md):
  your own schema and data, with optional sign-in.
- [ide](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/ide/README.md):
  Aperture live from your source checkout
  ([commands](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/ide/README.md?plain=1#L24-L30)).

## Read next

- [Aperture's v0.8.0 release notes](https://github.com/datahelix-platform/aperture/blob/v0.8.0/CHANGELOG.md?plain=1#L8-L104):
  what changed, what it needs, and how to upgrade.
- [How Aperture, Reel and Mosaic work together](../platform/src/developer/aperture-reel-mosaic.md):
  the chat panel, the builder and how a query runs.
- [Chat and query contracts](../platform/src/developer/chat-query-contracts.md): what the builder
  and the chat can express.
