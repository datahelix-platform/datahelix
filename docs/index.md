# DataHelix

*Describes Mosaic v0.16.1, Aperture v0.8.0, Reel v0.3.0 and datahelix v0.7.0; checked 8 Dec 2026.*

DataHelix is open-source software for research data. You describe the kinds of records you keep,
their fields and how they link to each other, in a LinkML schema. Mosaic stores records of those
kinds and serves them to programs. Aperture is the web app for exploring them: you can build a
query, or ask for data in plain English in its chat panel.

Mosaic's first deployment is at the VA National PTSD Brain Bank, where it tracks
biospecimens, data files and how each file was derived
([Mosaic's README](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/README.md?plain=1#L13)).

## The components

| Component | What it does | Status in this release |
|---|---|---|
| [Mosaic](mosaic/index.md) | Stores records described by a LinkML schema, and serves them over REST, GraphQL and MCP | Version 0.16.1, certified with Aperture |
| [Aperture](aperture/index.md) | The web app: query builder, results table, record pages and chat panel | Version 0.8.0, certified with Mosaic |
| [Reel](reel/index.md) | Plans a query from a plain-English request, for Aperture's chat panel | Version 0.3.0, not certified |
| [Canon](canon/index.md) | Finds or builds computed files with CWL workflows | Code exists; not actively developed |
| [Cappella](cappella/index.md) | Meant to bring data from outside systems into Mosaic; the final write isn't built | Code exists; not actively developed |
| [Bridge](bridge/index.md) | A planned gateway for sign-in and access control | Not built |

- **Certified** means this pair of versions was tested together. The pair is recorded in the
  platform's
  [composition lock](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/certification/composition.lock.json#L16-L31).
  Reel is pinned outside the lock
  ([demo-reel compose file](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/docker-compose.yml#L62)).
  Whether it should join is an open question:
  [Should Reel be certified with Mosaic and Aperture?](https://github.com/datahelix-platform/datahelix/issues/146)
- **Not actively developed:** Canon's and Cappella's tests run only nightly or on demand
  ([test workflow](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/.github/workflows/tests.yml#L41-L67)),
  and since mid-July 2026 their code has changed only through renames
  ([Canon's history](https://github.com/datahelix-platform/datahelix/commits/v0.7.0/canon),
  [Cappella's history](https://github.com/datahelix-platform/datahelix/commits/v0.7.0/cappella)).
- **Not built:** Bridge's folder holds a placeholder gateway image and its docs
  ([Dockerfile](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/bridge/Dockerfile#L1-L7)).

## How the parts fit

- Aperture runs in your browser. It reads and writes data through Mosaic's GraphQL interface
  ([solo recipe](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md?plain=1#L1-L6)).
- The chat panel sends each question through Mosaic to Reel. Reel asks a language model for a
  query. Mosaic checks the proposed query, and it lands in Aperture's query builder. It runs only
  when you run it.
- Mosaic is the only part that stores data and runs queries. Reel plans queries but never runs
  them
  ([Reel's README](https://github.com/datahelix-platform/reel/blob/v0.3.0/README.md?plain=1#L8-L9)).

The [architecture page](platform/src/architecture.md) has a diagram, with sources.
[How Aperture, Reel and Mosaic work together](platform/src/developer/aperture-reel-mosaic.md)
explains the chat path in detail.

## Where to start

- **To understand it:** read the [overview](platform/src/overview.md), then the
  [architecture](platform/src/architecture.md). The [glossary](platform/src/glossary.md) explains
  the terms.
- **To try it:** each recipe below runs DataHelix in Docker, and its README has the steps.
  - [demo](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo/README.md):
    Aperture and Mosaic, with a large synthetic brain bank dataset already loaded.
  - [demo-reel](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/README.md):
    the same, plus Reel, so the chat panel works. It needs credentials for a language model.
  - [solo](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md):
    Aperture and Mosaic for your own schema and data.
  - [ide](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/ide/README.md):
    a development setup that can run each part from your own source checkout.
- **To work on the chat path:** start with
  [How Aperture, Reel and Mosaic work together](platform/src/developer/aperture-reel-mosaic.md).
