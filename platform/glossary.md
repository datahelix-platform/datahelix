# Glossary

*Describes Mosaic v0.16.1, Aperture v0.8.0, Reel v0.3.0 and datahelix v0.7.0; checked 8 Dec 2026.*

The terms these docs use, in plain words. Each component's page explains its own terms in more
depth. [How Aperture, Reel and Mosaic work together](developer/aperture-reel-mosaic.md#glossary)
explains the chat path's terms.

## The parts

| Term | Meaning |
|---|---|
| **Aperture** | The web app: query builder, results table, record pages and chat panel. See [Aperture](../../aperture/index.md) |
| **Bridge** | A planned gateway for sign-in and access control. Not built. See [Bridge](../../bridge/index.md) |
| **Canon** | Finds or builds computed files with CWL workflows. Not actively developed. See [Canon](../../canon/index.md) |
| **Cappella** | Meant to bring data from outside systems into Mosaic; its final write to Mosaic isn't built. Not actively developed. See [Cappella](../../cappella/index.md) |
| **Mosaic** | Stores records described by a LinkML schema, and serves them over REST, GraphQL and MCP. See [Mosaic](../../mosaic/index.md) |
| **Reel** | Plans a query from a plain-English request, for Aperture's chat panel. It runs no queries. See [Reel](../../reel/index.md) |
| **Hippo** | Mosaic's former name. Since Mosaic 0.16.0 the old `hippo` aliases and names are gone ([Mosaic's README](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/README.md?plain=1#L3-L6)) |
| **Brain bank** | The VA National PTSD Brain Bank, where Mosaic was first deployed ([Mosaic's README](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/README.md?plain=1#L13)) |

## Data

| Term | Meaning |
|---|---|
| **Schema** | The description of the record types, their fields and the links between them, written in LinkML |
| **LinkML** | A language for describing data models, written in YAML ([linkml.io](https://linkml.io)) |
| **Record, record type** | A record is one stored item, such as one donor. A record type is a LinkML class, such as `Donor`. Mosaic's API calls records *entities* |
| **Family, kind** | An abstract class (`Sample`) and the concrete classes it covers (`Brain`, `Blood`, …) |
| **Provenance** | The history of who changed what, and when. Mosaic keeps it for every record, and only ever adds to it ([package description](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/pyproject.toml#L8)) |
| **Availability** | Whether a record is current. Mosaic never deletes a record: a deleted or superseded record is marked unavailable and kept ([API reference](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/docs/api-reference.md?plain=1#L447-L448)) |
| **Supersede** | Replace a record with another one. Mosaic marks the old record unavailable, and its provenance keeps the link ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/graphql/resolvers.py#L1772-L1773)) |
| **Ingest** | Load records into Mosaic in bulk, through its `/ingest` route ([server code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/serve/__init__.py#L79-L82)) |
| **Synthetic data** | Generated data that fits the schema's types and patterns but describes no real person. The `demo` and `demo-reel` recipes are built with it ([demo README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo/README.md?plain=1#L15-L19)) |

## How programs talk to Mosaic

| Term | Meaning |
|---|---|
| **REST** | A style of web API: plain HTTP requests, one address per kind of resource. Mosaic always serves one |
| **GraphQL** | A query language for web APIs ([graphql.org](https://graphql.org)). Mosaic builds its GraphQL API from the schema. Aperture uses only GraphQL |
| **Mutation** | A GraphQL request that changes something, such as creating a record. The chat relay is also a mutation |
| **MCP** | Model Context Protocol ([modelcontextprotocol.io](https://modelcontextprotocol.io)): a standard way for AI programs to read resources and call tools. Mosaic's MCP endpoint is read-only. Reel uses it to learn what can be queried |
| **Capability manifest** | Mosaic's description of what can be queried: entities, fields, operators, enum values, links, families. Served over MCP as `mosaic://capabilities` ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/server.py#L221-L236)) |
| **Extra** | A named set of optional dependencies of a Python package. Mosaic's GraphQL and MCP each need theirs ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/cli/main.py#L84-L111)) |

## Queries

| Term | Meaning |
|---|---|
| **QuerySpec** | The query object the builder, the chat and Mosaic share: an anchor, AND or OR, conditions, and optional columns, sort and point in time. See [Chat and query contracts](developer/chat-query-contracts.md#the-queryspec) |
| **Anchor** | The record type a query returns, for example `Donor`. Each result row is one of these |
| **Condition** | One filter. A *field condition* tests one field of the anchor. A *link condition* tests records reached through a reference |
| **Edge** | The reference field a link condition follows. *Forward*: the anchor holds the reference (`Sample.donor`). *Reverse*: declared with LinkML `inverse:` (`Donor.samples`) |
| **Quantifier** | `some` (at least one linked record matches) or `none` (no linked record matches) |
| **Query builder** | Aperture's screen for building a query: pick a record type, then add conditions on its fields and on linked records |
| **Results table** | The table of a query's results in Aperture |
| **Record page** | Aperture's page for one record |
| **Graph view** | Aperture's view of the links between records |
| **Semijoin** | Aperture's fallback for a link condition: find the matching related records first, then filter the anchor by their ids |
| **Planner** | Two things share this name. Reel plans a query from a chat message. Aperture's query planner turns a QuerySpec into GraphQL requests ([code](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/planner.ts#L53-L193)) |

## The chat

| Term | Meaning |
|---|---|
| **Chat panel** | The panel in Aperture where you ask for data in plain English. It appears only when Mosaic offers the chat relay ([code](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/data/conversation.ts#L140-L197)) |
| **Chat relay** | The `converseQuerySpec` mutation. It carries each chat turn from Aperture through Mosaic to Reel, and Mosaic checks Reel's answer. Mosaic offers it only when `MOSAIC_EXON_URL` holds Reel's address ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/graphql/resolvers.py#L1983-L1998)) |
| **Turn** | One request and its reply. Status `proposal` (a new query), `clarification` (no query change), `suspended` (invalidated by a reword) or `error` (Mosaic could not complete it) |
| **Proposal** | A turn with a new query. The query fills the builder as a draft and runs only when you press Run |
| **Clarification** | A turn in which Reel asks a question back instead of changing the query |
| **Draft** | The query the conversation has built: the newest proposal's QuerySpec |
| **Reword (edit)** | Sending new words for an earlier turn with `editTurnId`. Reel redoes it and replays every later turn |
| **Held for review** | A replayed turn whose query changed, meant to wait for confirmation. Not shown by Aperture v0.8.0 |
| **Grounding** | The capability manifest rendered into prompt text, plus the conversation and current draft, sent to the language model on every call |
| **Language model** | The AI model Reel asks for each query. By default Claude Haiku 4.5 on Amazon Bedrock; `REEL_MODEL` picks another ([code](https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/config.py#L33-L34)). Reel is the only part that holds model credentials ([demo-reel README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/README.md?plain=1#L29-L30)) |
| **Exon** | The prototype Reel's code came from. The name remains in `MOSAIC_EXON_URL` and in parts of the code ([Reel's changelog](https://github.com/datahelix-platform/reel/blob/v0.3.0/CHANGELOG.md?plain=1#L150-L151)) |
| **Data story** | A saved record of an exploration: the sequence of QuerySpecs and the instructions that produced them. Planned for Reel, not built yet ([Reel's README](https://github.com/datahelix-platform/reel/blob/v0.3.0/README.md?plain=1#L4-L7), [not built](https://github.com/datahelix-platform/reel/blob/v0.3.0/README.md?plain=1#L24-L26)) |
| **View Contract** | A planned output format from Reel: a description of a view plus the data to show, for any display to draw. Not built ([Reel's README](https://github.com/datahelix-platform/reel/blob/v0.3.0/README.md?plain=1#L4-L7)). Its shape is an open question: [What shape should the View Contract take?](https://github.com/datahelix-platform/datahelix/issues/147) |

## Releases

| Term | Meaning |
|---|---|
| **Platform release** | A hand-cut `vX.Y.Z` tag on the datahelix repository's `main`, with a GitHub release. The series starts at v0.7.0 ([RELEASING.md](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/RELEASING.md?plain=1#L3-L13)). What a release should contain is an open question: [What a platform release is](https://github.com/datahelix-platform/datahelix/issues/148) |
| **Certified pair** | The exact Mosaic and Aperture images recorded in the composition lock and tested together. In v0.7.0: Mosaic 0.16.1 and Aperture 0.8.0. Reel is not certified ([lock](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/certification/composition.lock.json#L16-L31)); whether it should be is an open question: [Should Reel be certified with Mosaic and Aperture?](https://github.com/datahelix-platform/datahelix/issues/146) |
| **Composition lock** | `certification/composition.lock.json`: the file that names the certified pair by version and digest ([lock](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/certification/composition.lock.json#L16-L31)) |
| **`certified/` tag** | A git tag that names a certified pair, such as `certified/aperture-0.8.0+mosaic-0.16.1`. It is added when a certification run passes and its pull request merges. It is not a release ([lock notes](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/certification/composition.lock.json#L2-L12), [RELEASING.md](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/RELEASING.md?plain=1#L8)) |
| **Bump bot** | The workflow that, when Mosaic or Aperture releases, opens a pull request moving that component's pin in the lock ([workflow](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/.github/workflows/bump-lock.yml#L3-L11)). It refuses any other component ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/certification/scripts/bump_lock.py#L70-L72)) |
| **Digest** | A `sha256:` fingerprint of an image's exact contents. The lock and the recipes name images by digest: a version number is a claim, and the digest is what was tested ([lock notes](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/certification/composition.lock.json#L9-L13)) |
| **Image** | A packaged copy of a component and everything it needs to run. The platform's images are published to ghcr.io, GitHub's container registry |
| **Pin** | An exact version or digest that a file names, so the same thing runs every time |
| **Submodule** | A pointer from the datahelix repository to one commit of another repository. Mosaic, Aperture and Reel are submodules ([.gitmodules](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/.gitmodules)) |
| **PyPI** | The public index of Python packages. None of the platform's packages is published there (checked 8 Dec 2026) |
| **Not actively developed** | How these docs describe Canon and Cappella: their tests run only nightly or on demand, and since mid-July 2026 their code has changed only through renames ([test workflow](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/.github/workflows/tests.yml#L41-L67)). How the docs should present them is an open question: [Canon, Cappella and Bridge while they're parked](https://github.com/datahelix-platform/datahelix/issues/149) |
| **Not built** | How these docs describe Bridge: there is no code, only a placeholder gateway image ([Dockerfile](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/bridge/Dockerfile#L1-L7)) |
| **1.0 roadmap** | The plan of work for DataHelix 1.0 ([roadmap](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/platform/design/roadmap-1.0.md?plain=1)) |
| **Design specification** | The numbered design sections in each component's `design/` folder. The platform's sections 1–3 describe an earlier design: [Design sections 1–3](https://github.com/datahelix-platform/datahelix/issues/150) |

## Running it

| Term | Meaning |
|---|---|
| **Recipe** | A ready-made way to run DataHelix, in [`deploy/recipes/`](https://github.com/datahelix-platform/datahelix/tree/v0.7.0/deploy/recipes): `solo` (your own schema and data), `demo` (a synthetic brain bank dataset built in), `demo-reel` (the demo plus Reel and the chat panel) and `ide` (for development, from your source checkout) |
| **Container** | A running copy of an image |
| **Docker Compose** | A tool that runs several containers together from one file. Each recipe has a `docker-compose.yml` |
| **Profile** | A named group of services in a Compose file that runs only when asked for, such as `reel-image` and `reel-source` in the `ide` recipe ([compose file](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/ide/docker-compose.yml#L195-L249)) |
| **nginx** | A web server. In the recipes it serves Aperture's files and passes `/graphql` to Mosaic ([demo-reel config](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/nginx.conf#L4-L26)) |
| **Gateway** | A single entry point that checks each request before passing it to the parts behind it. Bridge is the planned one |
| **Same origin** | Served from the same scheme, host and port. The recipes serve Aperture and Mosaic's `/graphql` from one origin, so the browser needs no cross-origin setup ([solo README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md?plain=1#L1-L6)) |
| **SQLite, PostgreSQL** | The two databases Mosaic can store records in ([adapters](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/pyproject.toml#L73-L75)) |
| **React, Vite** | React is a library for building web interfaces. Vite builds Aperture's files from its source ([package file](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/package.json)) |
| **uv** | A Python package tool. The install commands on these pages use `uv pip install` |
| **Virtual environment** | A private set of Python packages for one project, kept apart from the system's |

## Sign-in

| Term | Meaning |
|---|---|
| **Sign-in proxy** | A program in front of an app that signs people in and lets only signed-in requests through. The `solo` recipe can run oauth2-proxy as one ([solo README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md?plain=1#L42-L47)) |
| **`AUTH_MODE`** | The `solo` recipe's sign-in setting: `none` (the default), `htpasswd` (usernames and passwords, for testing) or `oidc` (an organization's single sign-on) ([solo README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md?plain=1#L42-L57)) |
| **OIDC** | OpenID Connect, a standard for single sign-on |
| **htpasswd** | A file of usernames and hashed passwords |
| **Actor header** | `X-DataHelix-Actor: actor:<name>`, the request header that tells Mosaic who is acting. Mosaic records it as provenance and checks no credentials ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/middleware.py#L45-L56)) |
| **Access control** | Deciding who may see which records and fields. Planned for Bridge, not built. Everyone who signs in to `solo` sees the same data ([solo README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md?plain=1#L104-L106)) |

## Canon and Cappella

| Term | Meaning |
|---|---|
| **CWL** | The Common Workflow Language, a standard format for describing analysis pipelines ([commonwl.org](https://www.commonwl.org)). Canon runs CWL workflows with cwltool, the reference runner ([entry points](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/pyproject.toml#L52-L59)) |
| **Computed file** | A file made from other data by a workflow. Canon calls them artifacts ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/src/canon/api/app.py#L86-L93)) |
| **Rule** | Tells Canon how to get a file of one type. A production rule names the CWL workflow that builds the file and the inputs it needs; a fetch rule names where to download it ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/src/canon/rules/models.py#L79-L95)) |
| **Adapter** | A plug-in for one kind of outside system. Cappella has one per source type (CSV, JSON, XML, SQL), Mosaic one per database, and Canon some for running workflows and storing files ([Cappella](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/pyproject.toml#L37-L41), [Mosaic](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/pyproject.toml#L73-L75), [Canon](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/pyproject.toml#L52-L59)) |
| **Reconciliation check, finding** | Cappella's five checks look for missing, out-of-date or conflicting records, broken links and missing files. Each problem found is a finding ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/reconciliation/engine.py#L255-L261)) |
| **Trigger** | Starts a Cappella job: on a schedule, by hand, from a webhook, on a named event inside Cappella, when Mosaic records change, or after another trigger succeeds ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/triggers/models.py#L46-L54)) |
| **Webhook** | A web address another system calls to report an event |
| **S3** | Amazon's file storage service; one of the places Canon can keep files |
