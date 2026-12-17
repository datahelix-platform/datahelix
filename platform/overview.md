# DataHelix overview

*Describes Mosaic v0.16.1, Aperture v0.8.0, Reel v0.3.0 and datahelix v0.7.0; checked 8 Dec 2026.*

## What it is

DataHelix is open-source software for research data, under the MIT license
([LICENSE](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/LICENSE)).

- You describe the kinds of records you keep, their fields and how they link to each other, in a
  LinkML schema. LinkML is a language for describing data models, written in YAML.
- Mosaic stores records of those kinds and gives programs a typed way to read and write them.
- Aperture is the web app for finding and reading those records.
- Reel lets people ask for data in plain English, in Aperture's chat panel.

Mosaic's first real deployment is at the VA National PTSD Brain Bank, where it tracks
biospecimens, data files and how each file was derived
([Mosaic's README](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/README.md?plain=1#L13)).

## The components

### Mosaic

- A runtime for LinkML schemas. Point it at a schema and it stores records of those kinds, with a
  typed Python client, a REST API, provenance (a record of who changed what, and when) and
  validation
  ([package description](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/pyproject.toml#L6-L8)).
- It can also serve GraphQL at `/graphql`, and MCP at `/mcp` for AI agents. Each is off unless
  switched on with `--graphql` or `--mcp`
  ([server code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/serve/__init__.py#L100-L123)).
  Every recipe switches GraphQL on, and `demo-reel` also switches on MCP, which Reel needs
  ([solo](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md?plain=1#L3-L4),
  [demo-reel](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/supervisord.conf#L11)).
  It stores data in SQLite or PostgreSQL
  ([PostgreSQL adapter](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/storage/adapters/postgres_adapter.py)).
- It was called Hippo until the rename. Version 0.16.0 removed the last `hippo` names
  ([README](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/README.md?plain=1#L3-L6)).
- More: [Mosaic](../../mosaic/index.md).

### Aperture

- The web app: a query builder
  ([code](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/QueryBuilderView.tsx)),
  a results table, record pages, and a chat panel
  ([code](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/ChatPanel.tsx)).
  It is a React app built with Vite
  ([package file](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/package.json#L2-L4)).
- It reads and writes data through Mosaic's GraphQL. It needs Mosaic 0.16.0 or later, and Reel
  0.3.0 or later when the chat panel is on
  ([compatibility](https://github.com/datahelix-platform/aperture/blob/v0.8.0/README.md?plain=1#L46-L52)).
- More: [Aperture](../../aperture/index.md).

### Reel

- The planner behind the chat panel. It turns a request in plain English into a proposed query,
  and Mosaic checks every proposal
  ([package description](https://github.com/datahelix-platform/reel/blob/v0.3.0/pyproject.toml#L6-L8)).
  Reel doesn't draw anything and doesn't run queries
  ([README](https://github.com/datahelix-platform/reel/blob/v0.3.0/README.md?plain=1#L8-L9)).
- It is a web service with one endpoint, `POST /turn`
  ([code](https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L139)).
  It calls a language model, so it needs credentials for one
  ([model setting](https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/config.py#L33-L34)).
- More: [Reel](../../reel/index.md).

### Canon, Cappella and Bridge

These three live in this repo, in `canon/`, `cappella/` and `bridge/`.

- **Canon** finds or builds computed files with CWL workflows. Its command-line tool has `get`,
  `plan`, `rules` and `status`
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/src/canon/cli/main.py#L20-L24)).
  Its web endpoint and Python entry point import two names its code never defines
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/src/canon/__init__.py#L31-L41)), so they likely fail (not verified by
  running; the [Canon page](../../canon/index.md) has the details).
- **Cappella** is meant to bring data from outside systems into Mosaic. Its command-line tool has
  `resolve`, `ingest`, `reconcile`, `status`, `findings` and `trigger`
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/cli/main.py#L46-L260)).
  Its last step doesn't write yet: the write to Mosaic is simulated
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/ingest/pipeline.py#L110-L112)).
- **Bridge** is a planned gateway for sign-in and access control. It isn't built: its folder holds
  a placeholder image and docs
  ([Dockerfile](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/bridge/Dockerfile#L1-L7)).
- Canon and Cappella aren't actively developed. Their tests run only nightly or on demand
  ([test workflow](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/.github/workflows/tests.yml#L41-L67)),
  and since mid-July 2026 their code has changed only through renames
  ([Canon's history](https://github.com/datahelix-platform/datahelix/commits/v0.7.0/canon),
  [Cappella's history](https://github.com/datahelix-platform/datahelix/commits/v0.7.0/cappella)).
  The 1.0 roadmap still lists one Cappella adapter for live data
  ([roadmap](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/platform/design/roadmap-1.0.md?plain=1#L159)).
- How the docs should present the three is an open question:
  [Canon, Cappella and Bridge while they're parked](https://github.com/datahelix-platform/datahelix/issues/149).

## What a release is

- A platform release is a git tag on this repo, `vX.Y.Z`, with a GitHub release. The series starts
  at v0.7.0; earlier `v*` tags belong to Mosaic's history from before it moved out
  ([RELEASING.md](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/RELEASING.md?plain=1#L3-L13)).
- A release carries the **certified pair**: one Mosaic version and one Aperture version, tested
  together and recorded with their image digests in the
  [composition lock](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/certification/composition.lock.json#L16-L31).
  For v0.7.0 that is Mosaic 0.16.1 and Aperture 0.8.0.
- When Mosaic or Aperture releases, a bot opens a pull request that moves that one pin
  ([workflow](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/.github/workflows/bump-lock.yml#L3-L11)).
  A certification run boots the new pair and runs the tests. A green merge adds a tag that names
  the pair, such as `certified/aperture-0.8.0+mosaic-0.16.1`
  ([lock notes](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/certification/composition.lock.json#L2-L12)).
- Reel isn't in the lock. The bot refuses any component other than Mosaic and Aperture
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/certification/scripts/bump_lock.py#L70-L72)),
  so Reel 0.3.0 is pinned in the recipes by hand
  ([demo-reel compose file](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/docker-compose.yml#L62)).
  Whether Reel should join is an open question:
  [Should Reel be certified with Mosaic and Aperture?](https://github.com/datahelix-platform/datahelix/issues/146)
- There is also a `datahelix` Python package, version `1.0.0a1`, that would install the components
  together
  ([package file](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/metapackage/pyproject.toml#L6-L10)).
  Whether a platform release is the tag, this package, or both is an open question:
  [What a platform release is](https://github.com/datahelix-platform/datahelix/issues/148).
- None of the platform's packages is on PyPI (checked on PyPI, 8 Dec 2026). To run DataHelix, use
  a recipe.

## Running it

Each recipe is a ready-made Docker setup with its versions pinned
([`deploy/recipes/`](https://github.com/datahelix-platform/datahelix/tree/v0.7.0/deploy/recipes)):

- [solo](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md):
  Aperture and Mosaic in one container, for your own schema and data
  ([summary](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md?plain=1#L1-L6)).
- [demo](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo/README.md):
  `solo` with a large synthetic brain bank dataset built in
  ([summary](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo/README.md?plain=1#L1-L6)).
- [demo-reel](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/README.md):
  `demo` plus Reel, for the chat panel
  ([summary](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/README.md?plain=1#L1-L6)).
- [ide](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/ide/README.md):
  a development setup that runs each part from its image or from your source checkout
  ([summary](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/ide/README.md?plain=1#L1-L6)).

## Where the code lives

- [datahelix-platform/datahelix](https://github.com/datahelix-platform/datahelix): this repo. It
  holds the platform docs and this site, the recipes, certification, tests that span components,
  and Canon, Cappella and Bridge.
- [datahelix-platform/mosaic](https://github.com/datahelix-platform/mosaic),
  [datahelix-platform/aperture](https://github.com/datahelix-platform/aperture) and
  [datahelix-platform/reel](https://github.com/datahelix-platform/reel): one repo each, included
  here as git submodules
  ([`.gitmodules`](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/.gitmodules)).

DataHelix is developed by Adam Labadorf with the National Center for PTSD Brain Bank, U.S.
Department of Veterans Affairs
([README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/README.md?plain=1#L43-L45)).
