# How Aperture, Reel and Mosaic work together

!!! info "Versions"
    Describes **Mosaic v0.16.1, Aperture v0.8.0, Reel v0.3.0 and datahelix v0.7.0**; checked 4 Dec 2026.
    Every claim links to the source at those tags. Anything not read in code is marked
    *(not verified: …)*, and anything seen on a running stack is marked *(observed on a local demo, date)*.

This page explains how a researcher's typed request becomes a query and a results table.
Three components share the work:

- **Aperture**, the web app, draws the chat panel, the query builder and the results.
- **Reel** turns words into a proposed query.
- **Mosaic** holds the data. It checks every proposed query and runs it.

The exact field-by-field contracts are on [Chat and query contracts](chat-query-contracts.md).
The measured results of asking the chat real questions are on
[Chat discovery test](../benchmarks/chat-discovery-set.md).

## The three roles

| | Aperture | Reel | Mosaic |
|---|---|---|---|
| What it is | A browser app (React, TypeScript) served as static files | A Python web service with one endpoint, `POST /turn` | A Python service over a LinkML schema and a database |
| Its job in the chat | Shows the conversation, the proposed query and the results. Holds the conversation only in the browser tab | Reads the conversation and proposes the next query, or asks a question back | Passes each turn to Reel, checks what comes back, and runs queries |
| Talks to | Mosaic's GraphQL, through the same origin it was served from | The model provider, and Mosaic's MCP endpoint once at startup | Reel's `/turn`, and its own database |
| Holds model credentials | No | **Yes, the only component that does** | No |
| Checks queries | Only for the hand builder, against the GraphQL schema it introspected | No. It checks only the outer shape of a request | **Yes, every proposal, before Aperture sees it** |
| Runs queries | Sends GraphQL list queries when the user presses Run | Never | Answers them |

Two rules hold across all three:

- **Reel plans, Mosaic checks, nothing runs without a click.** Mosaic re-checks every query Reel
  proposes against its own capability manifest, and its relay never runs one: a proposal is handed
  back for a separate run once a person confirms it ([code][m-relay-untrusted]). A proposal appears
  in the builder as an unrun draft ([code][a-builder-adopt]) and runs only when the user presses a
  run button ([code][a-chat-spec]).
- **Aperture shows only what the endpoint offers.** The chat panel exists only if Mosaic's
  GraphQL schema has the conversation mutation ([code][a-conv-derive]). Mosaic registers that
  mutation only when `MOSAIC_EXON_URL` is set ([code][m-gql-register]).

### Aperture's parts

- **Chat panel** (`ChatPanel.tsx`): the composer, the transcript, and a "Proposed query" pane
  that reads the current proposal back in words, with a **Run this query** button
  ([code][a-chat-spec]). It holds the typed text, the turn being reworded, and whether a request
  is in flight.
- **Query builder** (`QueryBuilderView.tsx`): anchor picker, condition rows, column choices and the
  results table. Its **Run** button writes the query to the URL, which runs it
  ([code][a-builder-runbtn]).
- **Shared conversation state** (`ConversationContext.tsx`): the turn list, the ids of suspended
  turns, the reader's chosen columns, and whether the builder is locked ([code][a-ctx]).
- **The planner** (`planner.ts`, `whereCompiler.ts`): turns a query into one or more GraphQL list
  queries ([code][a-planner]).

### Reel's parts

- **The turn endpoint** (`serve/http.py`): request and response models, the `/turn` handler, and
  startup ([code][r-http-turn]).
- **The conversation logic** (`story/conversation.py`): turn ids, the current draft, retries, and
  rewording ([code][r-conv-edit]).
- **One model call** (`story/turn.py`): builds the prompt and parses the model's answer
  ([code][r-turn-call]).
- **Grounding** (`planner/spec_planner.py`): renders Mosaic's capability manifest into prompt text
  ([code][r-spec-render]).

### Mosaic's three surfaces

`mosaic serve` puts all three on one port ([code][m-serve]):

| Surface | Path | Used in this flow by | For |
|---|---|---|---|
| GraphQL | `/graphql` (with `--graphql`) | Aperture | Listing records for the builder, and the `converseQuerySpec` mutation for the chat |
| MCP | `/mcp` (with `--mcp`) | Reel, at startup | Reading `mosaic://capabilities`, the manifest Reel plans against. Also offers query tools to any MCP client |
| REST | `/entities/...`, `/health` and others | The container health check (`/health`) | Programs and scripts. Not used by the chat or the builder |

None of the three checks who is calling. Mosaic reads an optional `X-DataHelix-Actor` header for
provenance only ([code][m-actor]; [the removed token check][m-noauth]).

## Deployment topology: the demo-reel recipe

The `demo-reel` recipe in datahelix runs the whole chat path on one machine
([README][d-readme]). It is built for one user on localhost or a trusted network.

```mermaid
flowchart LR
  browser(["Browser"])
  subgraph demo["demo container: built FROM the certified Mosaic and Aperture images"]
    n8080["nginx :8080<br/>Aperture's files and a /graphql proxy"]
    n8100["nginx :8100<br/>/mcp only, not published"]
    mosaic["Mosaic on 127.0.0.1:8001<br/>REST, /graphql, /mcp"]
  end
  subgraph reelbox["reel container"]
    reel["Reel on 0.0.0.0:9100<br/>POST /turn"]
  end
  provider[("Model provider<br/>Bedrock by default")]
  browser -->|"http://localhost:8080 (the only published port)"| n8080
  n8080 -->|"/graphql"| mosaic
  mosaic -->|"POST http://reel:9100/turn"| reel
  reel -->|"at startup: read mosaic://capabilities"| n8100
  n8100 -->|"/mcp with Host rewritten to 127.0.0.1:8001"| mosaic
  reel -->|"one call per turn, more on a reword"| provider
```

### Containers and listeners

| Listener | Process | Reachable from | Source |
|---|---|---|---|
| `:8080` | nginx in `demo` | The host (`DEMO_PORT`, default 8080) | [compose][d-compose-demo], [nginx][d-nginx-graphql] |
| `:8100` | nginx in `demo` | Only the compose network. Serves `/mcp`, returns 404 for everything else | [nginx][d-nginx-mcp], [compose][d-compose-demo] |
| `127.0.0.1:8001` | `mosaic serve --graphql --mcp` | Only inside `demo` | [supervisord][d-supervisord] |
| `:9100` | `python -m reel.serve.http` | Only the compose network. Reel publishes no port | [Reel's Dockerfile][r-dockerfile], [compose][d-compose-reel] |

How each hop is wired:

- **Browser → Mosaic.** nginx serves Aperture's files from `/srv/aperture` and proxies `/graphql`,
  `/health`, `/docs` and `/openapi.json` to Mosaic. Aperture learns its endpoint from
  `/config.js`, which the container writes at start (`VITE_GRAPHQL_URL`, default `/graphql`)
  ([entrypoint][d-entrypoint]).
- **Mosaic → Reel.** `MOSAIC_EXON_URL: http://reel:9100/turn`. `reel` is the compose service name
  ([compose][d-compose-exon]).
- **Reel → Mosaic.** `MOSAIC_MCP_URL: http://demo:8100/mcp` ([compose][d-compose-reel]). The `:8100`
  listener rewrites the `Host` header to `127.0.0.1:8001`. Mosaic's MCP transport accepts only
  loopback `Host` values unless `MOSAIC_MCP_ALLOWED_HOSTS` widens the list
  ([Mosaic's host check][m-mcp-router]). So Mosaic stays bound to loopback, its check stays at the
  default, and Reel can reach `/mcp` but not GraphQL or REST ([nginx][d-nginx-mcp]).
- **nginx's `Authorization: Bearer demo` header** on `/graphql` is left over from an older Mosaic.
  The nginx comment says a guard requires it, but Mosaic v0.16.1 has no such check
  ([Mosaic][m-noauth]). The header is harmless.

### Credentials

Reel is the only process that holds model credentials ([compose][d-compose-reel]):

- **Default model:** `bedrock/global.anthropic.claude-haiku-4-5-20251001-v1:0`
  ([Reel's config][r-config]). Reel calls models through litellm, so `REEL_MODEL` takes any
  litellm model string.
- **AWS credentials:** `~/.aws` (or `AWS_DIR`) is mounted read-only at `/aws`. `AWS_CONFIG_FILE`
  and `AWS_SHARED_CREDENTIALS_FILE` point into it, and `AWS_REGION` defaults to `us-east-1`.
- **Other variables pass through only when set:** `REEL_MODEL`, `AWS_PROFILE`, the AWS key
  variables, `ANTHROPIC_API_KEY` and `OPENAI_API_KEY`. The compose file uses the list form on
  purpose: an empty `AWS_PROFILE` would make boto3 look for a profile named "".
- **Reel runs as your user id, not the image's.** `~/.aws/credentials` is usually mode 600, so the
  image's own user could not read it through the mount. The Makefile passes your ids
  ([compose][d-compose-reel], [Makefile][d-makefile-creds]).
- **`make up` refuses to start** when it finds no credentials at all ([Makefile][d-makefile-creds]).

### Timeouts

| Where | Value | What happens when it runs out | Source |
|---|---|---|---|
| Aperture | none | The user can press Cancel. The request is aborted; Mosaic and Reel keep working *(not verified: server-side work is not cancelled)* | [code][a-chat-cancel] |
| nginx `/graphql` | 180 s read timeout | nginx answers 504. Aperture shows "The conversational turn failed" | [nginx][d-nginx-graphql] |
| Mosaic → Reel | `MOSAIC_EXON_TIMEOUT`: 60 s by default, **120 s in demo-reel** | Mosaic answers with an error turn: "…did not respond within 120s. The conversation is unchanged -- retrying the same utterance is safe." | [relay][m-relay-timeout], [compose][d-compose-exon] |
| Reel → model, per call | `REEL_REQUEST_TIMEOUT`, 1800 s | The call fails. Reel answers 502 | [config][r-config] |
| Reel retries | up to 3 retries on provider overload, rate limits or 5xx (1 s, 2 s, 4 s back-off, capped at 8 s). Up to 3 attempts when the model's answer can't be parsed | Reel answers 502 | [config][r-config], [code][r-conv-retry] |
| nginx `/mcp` | 180 s | Only used at Reel's startup | [nginx][d-nginx-mcp] |

The order matters: nginx's 180 s sits above Mosaic's 120 s, so a slow turn ends as a readable
error turn instead of a proxy error. Reel's own budget is much longer than Mosaic's. A slow model
can therefore still be working after Mosaic has given up. A reword replays several model calls
inside the same 120 s (see [Rewording an earlier turn](#rewording-an-earlier-turn)).

### What is pinned, and what is certified

| What | Pinned where | Certified? |
|---|---|---|
| Mosaic image | `Dockerfile` `ARG MOSAIC_IMAGE=…@sha256:6e81db4b…` ([code][d-dockerfile-pins]) | Yes: equals `certification/composition.lock.json` ([lock][d-lock]) |
| Aperture image | `Dockerfile` `ARG APERTURE_IMAGE=…@sha256:515b1e45…` | Yes |
| Reel image | `docker-compose.yml`, `reel:0.3.0@sha256:a1713bf3…` ([code][d-compose-reel]) | **No.** The lock covers only Mosaic and Aperture |
| Brain bank schema | `SCHEMA_REF=43a93d6` (86 entity types) ([code][d-dockerfile-data]) | Build input, pinned by commit |
| Data generator | linkml-data-gen `6d1386f` (brain bank), `e0454b2` (the small dataset) | Build input, pinned by commit |

- **`make check-pins`** fails when the Dockerfile's two images drift from the lock, and reports
  the Reel pin as uncertified on every run ([check_pins.py][d-checkpins]).
- **`make gate`** runs the certification pre-flight against the lock, for the Mosaic and Aperture
  pair only. It ends by printing "gate covers mosaic + aperture only — the reel planner is not
  certified" ([Makefile][d-makefile-gate]).
- **On datahelix `main`** (after v0.7.0), demo-reel bakes brainbank-hippo-schema `a2b054c` instead
  of `43a93d6`. Nothing else on this page changes.
- **Reel releases don't reach datahelix on their own.** The release-driven lock bump refuses any
  component the lock doesn't pin. The run for Reel v0.3.0 on 23 Nov 2026 ended with "refused:
  unknown component 'reel'; the lock pins ['aperture', 'mosaic']" *(observed in that run's log)*.

## Flows

The diagrams use these names: **Aperture** (the browser app), **nginx** (the `:8080` listener),
**Mosaic**, **Reel**, and **Model** (the model provider).

### Reel's grounding at startup

Reel reads Mosaic's capability manifest **once**, when it starts, and plans every turn against it
([code][r-http-main]):

```mermaid
sequenceDiagram
  autonumber
  participant R as Reel
  participant P as nginx :8100
  participant M as Mosaic /mcp
  R->>P: MCP initialize, then resources/read mosaic://capabilities
  P->>M: same request, Host rewritten to 127.0.0.1:8001
  alt Mosaic is not answering yet
    P-->>R: error
    R->>R: print "Cannot start: Could not reach Mosaic's MCP boundary ..." and exit 3
    Note over R: Docker restarts the container (restart: unless-stopped)
  else Mosaic answers
    M-->>R: the manifest, JSON keyed by entity name
    R->>R: print "Grounded in N entities", then serve /turn on port 9100
  end
```

- **The manifest** lists every entity Mosaic exposes, with its fields, the operators each field
  accepts, enum values, which fields can be sorted, which references can be filtered through, and
  the class hierarchy (families and their kinds) ([Mosaic's manifest][m-caps]).
- **Each MCP call opens its own short session**; Mosaic's MCP transport keeps no session state
  ([Reel's client][r-boundary], [Mosaic's transport][m-mcp-router]).
- **The recipe has no start-up ordering.** Reel exits with code 3 until Mosaic answers, and
  `restart: unless-stopped` brings it back, usually after one or two restarts
  ([compose][d-compose-reel]). A turn sent before Reel has grounded comes back as an error turn
  ("Could not reach …").
- **A schema change needs a Reel restart** (`make restart-planner`). In demo-reel the dataset is
  baked into the image, so this does not come up.

### A chat turn

The first turn of a conversation:

```mermaid
sequenceDiagram
  autonumber
  actor U as Researcher
  participant A as Aperture
  participant N as nginx
  participant M as Mosaic
  participant R as Reel
  participant L as Model
  U->>A: types a request and presses Enter
  A->>N: POST /graphql, mutation converseQuerySpec(utterance, turns: [])
  N->>M: same request
  M->>M: build the capability manifest from the loaded schema
  M->>R: POST /turn {utterance, query_spec: null, turns: [], edit_turn_id: null}
  R->>R: render the grounding: manifest, edges, kinds, history, current draft
  R->>L: one completion call that must use the tool emit_turn_response
  L-->>R: status, message, query_spec
  R->>R: normalise the answer and mint a turn id
  R-->>M: 200 {turn, suspended_turn_ids, turns, held_turn_ids}
  M->>M: check the response's shape, then parse and validate every proposal
  M-->>A: ConverseResult {turn, turns, suspendedTurnIds}
  A->>A: replace the transcript with turns
  A->>A: copy the proposal into the builder as an unrun draft, and lock the builder
  U->>A: presses "Run this query"
  A->>M: GraphQL list query for the anchor (see "Running a query")
```

Step by step:

1. **Aperture builds the mutation from introspection.** It sends `utterance`, `turns` (every
   earlier turn except error turns), `querySpec` (only when a draft exists) and `editTurnId`
   (only on a reword) ([code][a-conv-build]). One turn is in flight at a time, and the composer
   shows elapsed seconds ([code][a-chat-send]).
2. **Mosaic relays it.** It posts `{utterance, query_spec, turns, edit_turn_id}` to
   `MOSAIC_EXON_URL` ([code][m-relay-run]). GraphQL spells the fields in camelCase; Reel uses
   snake_case.
3. **Reel asks the model once.** The prompt is a system message plus one user message. The user
   message holds the rendered manifest, the edges each entity can traverse, the kinds of each
   family, the conversation so far as utterance and reply pairs, the current draft as JSON, and
   the new request ([grounding][r-turn-grounding], [system prompt][r-turn-prompt]). The model must
   answer through the `emit_turn_response` tool with `status` (`proposal` or `clarification`),
   `message`, and for a proposal the **full** QuerySpec, not a change list ([tool][r-turn-tool]).
4. **Reel tidies the answer; it does not validate it.** A missing `status` is inferred: a query
   means proposal, a message alone means clarification. A clarification that carries a query is
   rejected. The QuerySpec keeps only `v`, `anchor`, `mode`, `criteria` and `sort`
   ([turn][r-turn-normalize], [spec][r-spec-normalize]). Turn ids are random hex strings minted by
   Reel ([code][r-conv-draft]).
5. **Mosaic checks everything before Aperture sees it.** The response must match the turn
   contract: a known status, a message, an id and the utterance on every turn, and a query only on
   proposals ([code][m-relay-check]). Then every proposal, in `turn` and in `turns`, is parsed and
   validated against the manifest. The first failure turns the whole answer into an error turn
   ([code][m-relay-revalidate]). Mosaic never runs the query here.
6. **Aperture takes the returned `turns` as the whole conversation** and replaces its own list
   ([code][a-chat-replace]). The newest proposal becomes the draft
   ([code][a-conv-current]).

A **clarification** leaves the draft as it was. Reel uses it in two ways: to ask a question back,
and to answer a question about what the data holds ("what do we record about storage?"). Reel
marks the second kind `resolution: "answered"` internally, but that marker is not sent on the wire
([code][r-conv-blocks]). So Aperture labels every clarification "no query change", which is true
of both ([code][a-chat-labels]).

### Follow-up turns

A follow-up sends the conversation back with the current draft:

```mermaid
sequenceDiagram
  autonumber
  participant A as Aperture
  participant M as Mosaic
  participant R as Reel
  participant L as Model
  A->>M: converseQuerySpec(utterance, querySpec: draft plus the reader's columns, turns)
  M->>R: POST /turn {utterance, query_spec, turns, edit_turn_id: null}
  R->>R: drop any error turns, refuse if a turn is held for review (400)
  R->>R: refuse if query_spec is null exactly when the turns produce a draft, or the reverse (400)
  R->>R: check the draft's outer shape (400 if malformed)
  R->>L: grounding with the wire draft as "Current draft"
  L-->>R: the full updated QuerySpec
  R-->>M: the new turn and the full turn list
  M->>M: validate every proposal
  M-->>A: turn, turns, suspendedTurnIds
  A->>A: replace the transcript, adopt the new proposal into the builder draft
```

- **The draft Reel plans from is the one on the wire**, not one Reel rebuilds from the turns. This
  lets the reader's column choices reach the planner ([code][r-http-append]).
- **Aperture adds the reader's columns to the draft** when they differ, as a set, from the
  proposal's ([code][a-qs-wire]).
- **Reel never proposes columns.** Its tool schema has no `columns` field and its normaliser drops
  them ([tool][r-spec-tool], [normaliser][r-spec-normalize]). The columns reach the model only as
  part of the draft it reads. A proposal without columns leaves the reader's columns as they were
  ([code][a-builder-adopt]).

### Rewording an earlier turn

Every turn with a server id has a **rewrite** link ([code][a-chat-rewrite]). Sending the new
wording reworks that turn and replays every turn after it ([code][r-conv-edit]):

```mermaid
sequenceDiagram
  autonumber
  participant A as Aperture
  participant M as Mosaic
  participant R as Reel
  participant L as Model
  A->>M: converseQuerySpec(new utterance, turns, editTurnId: id of turn k)
  M->>R: POST /turn {utterance, query_spec, turns, edit_turn_id}
  R->>R: 400 if the id is unknown, or a turn before k is held for review
  R->>L: redo turn k against the turns before it
  L-->>R: new turn k, which keeps its id
  loop each later turn, in order
    alt the chain is still intact
      R->>L: re-ask that turn's original words against the new draft
      L-->>R: proposal or clarification
      R->>R: a blocking clarification marks the turn suspended and breaks the chain
      R->>R: a proposal whose query changed is marked held for review
    else an earlier turn was suspended
      R->>R: mark suspended without a model call
    end
  end
  R-->>M: redone turn, full turn list, suspended ids, held ids
  M->>M: validate the redone turn and every recomputed proposal
  M-->>A: turn, turns, suspendedTurnIds (held flags dropped)
  A->>A: replace the transcript and flag suspended turns
```

- **Each replayed turn is one more model call, in sequence,** with the full grounding
  ([code][r-conv-edit]). Rewording turn 1 of a five-turn conversation costs up to five calls. All
  of them share Mosaic's single timeout, 120 s in demo-reel.
- **A suspended turn** comes back with `status: "suspended"`, no query, and the model's question
  as its message. Every turn after it is suspended too, with no model call. Aperture marks them
  "needs re-wording" and shows a count banner ([code][a-chat-labels]).
- **A turn whose query changed** is meant to wait for the user's confirmation ("held for
  review"). Reel sets `held_for_review` and `previous_query_spec` on it ([code][r-conv-edit];
  [the turn fields][r-http-models]). Mosaic's GraphQL turn type has neither field and the relay drops
  `held_turn_ids` ([types][m-gql-types], [envelope][m-relay-envelope]). The turn contract states
  this gap itself: "a held step reaches the user as an ordinary proposal"
  ([compatibility table][r-tc-amend1-compat]). In Aperture v0.8.0 the changed turn is applied
  without a confirm step.
- **A rewording of a clarification that answered a data question** does not suspend later turns
  ([code][r-conv-blocks]).
- **On a reword, the wire `query_spec` is not used.** Reel rebuilds the draft from the turns
  before the edited one ([code][r-http-edit]).

### How the builder and the chat share state

```mermaid
sequenceDiagram
  autonumber
  participant C as Chat panel
  participant S as Conversation state
  participant B as Query builder
  participant U as URL
  C->>S: set turns and suspended ids from the response
  S-->>B: locked becomes true once any turn is a proposal
  B->>B: copy the newest proposal into the draft, without its columns
  B->>S: publish the table's columns, in slot names
  C->>C: the next turn sends the draft plus those columns
  C->>U: "Run this query" writes qs, and page 1
  U-->>B: qs changed, so the builder runs it
  C->>S: Clear empties turns and suspended ids
  C->>U: Clear removes qs
  S-->>B: locked becomes false, manual editing allowed
```

- **The lock.** While a conversation has produced a query, the builder's controls are disabled,
  **including its own Run button**. A note says "The composer is building this query" and offers
  **Clear conversation & edit manually** ([code][a-builder-lock]). The query runs through the chat
  panel's **Run this query** ([code][a-chat-spec]). The lock starts at the first proposal, not the
  first turn, so a data question alone does not lock the builder ([code][a-ctx]).
- **Why the lock exists.** Aperture's comment says Mosaic rejects a draft that disagrees with the
  turns ([code][a-ctx]). That was true before Reel v0.3.0. Reel now plans from the reader's draft
  and only refuses a draft that is missing, or present when the turns produce none
  ([code][r-http-append]). The lock is still in place in Aperture v0.8.0.
- **The URL holds what ran.** `view=query`, `qs` (the query that runs), `cols` (column choices,
  view state only) and `page` ([code][a-url]). The transcript is not saved anywhere: a page reload
  loses it, and keeps `qs`.
- **A proposal is a draft until someone runs it.** It lands in the builder unrun, so the screen
  matches the chat ([code][a-builder-adopt]).

### Running a query

Running means the builder's planner turns the query into GraphQL list queries
([code][a-planner]):

```mermaid
sequenceDiagram
  autonumber
  participant B as Query builder
  participant P as planner.ts
  participant M as Mosaic GraphQL
  B->>P: query, page, page size 25, path columns
  P->>P: compile each condition into the typed where input
  opt a link condition that cannot be compiled
    P->>M: list the related collection with that condition's sub-conditions, up to 500 rows
    M-->>P: rows
    P->>P: collect the linking ids, add one "in" condition on the anchor
  end
  P->>M: anchor list query with limit 25, offset, where, filters, filterMode, selecting items and total
  M-->>P: items and total
  P-->>B: rows, total, notes about caps and fallbacks
```

There are three tiers, used in order:

1. **The typed `where:` input** ([compiler][a-where]). A field condition becomes
   `{ageAtDeath: {gt: 70}}`, in Mosaic's GraphQL spelling: camelCase field names, and `isNull`
   for `is_null`. A link through a to-many reference becomes `{samples: {some: …}}` or
   `{samples: {none: …}}`. A to-one link with `some` becomes `{donor: {…}}`. A link with no
   sub-conditions tests that the linked record's id is not null. Two or more compiled conditions
   are wrapped in `{and: […]}` or `{or: […]}`. A to-one link with `none` is not compiled.
2. **The flat `filters:` list** with `filterMode`, for field conditions that did not compile.
   Mosaic combines `filters` with `where` by AND ([Mosaic's list resolver][m-gql-list]), so the two
   are mixed only for an AND query. An OR query that does not compile completely runs entirely
   through the flat list.
3. **A semijoin**, for link conditions that did not compile: list up to 500 related records that
   match, collect the ids that link them, and add one `in` condition on the anchor. A note says
   when the 500 cap was reached. The semijoin can only express `some`. For a `none` link, the
   builder's validator shows an error and disables the builder's own Run button
   ([validator][a-qs-validate]). A query that arrives through the URL, including from the chat
   panel's **Run this query**, is not validated: the runner ignores the quantifier and returns the
   opposite set ([runner][a-planner]; see [Known limits](#known-limits)).

The anchor query asks for `limit: 25` and `offset: (page − 1) × 25`, and selects `items { … }`
and `total` ([builder][a-builder-run], [list query][a-source-list]). Columns that follow a
reference are fetched as nested GraphQL selections, joined in the browser. Aperture does not send
`columns` to Mosaic for this. Two parts of a proposal are not used when it runs:

- **`sort`.** Aperture's runner never sends `orderBy` ([code][a-planner]). Reel may propose a
  sort. It appears only in the chat panel's raw JSON view: the plain-language readback leaves it
  out and the run does not apply it ([pane][a-chat-spec]).
- **`asOf`, nested groups.** Aperture's QuerySpec type has neither ([code][a-qs-types]). Reel never
  proposes them.

Mosaic's MCP `execute_query_spec` tool runs a whole QuerySpec on the server, including columns
and sort ([code][m-mcp-execute]). Aperture does not use it; the discovery test does.

### Error handling

| What goes wrong | Who catches it | What the user sees |
|---|---|---|
| Reel is slower than `MOSAIC_EXON_TIMEOUT` | Mosaic | Error turn: "…did not respond within 120s. The conversation is unchanged -- retrying the same utterance is safe." ([code][m-relay-errors]) |
| Reel answers 400, 422 or 502 | Mosaic | Error turn: "…rejected the request (HTTP 502). The conversation is unchanged; the reason is in the Mosaic server log." Reel logs its own reason for a 502 ([code][m-relay-errors], [Reel's log line][r-http-turn]) |
| Reel is unreachable, or its body is not JSON | Mosaic | Error turn: "Could not reach the configured conversational planning service…" |
| Reel's answer breaks the turn contract | Mosaic | Error turn naming the problem, for example "a 'proposal' turn carries no 'query_spec' object" ([code][m-relay-check]) |
| A proposed or replayed query is malformed or invalid | Mosaic | Error turn with every code, path and message, ending "Nothing was applied." ([code][m-relay-revalidate]) |
| The GraphQL request itself fails (504 from nginx, a GraphQL error) | Aperture | A red box: "The conversational turn failed: …". The typed text stays in the composer ([code][a-source-converse], [code][a-chat-send]) |
| The user presses Cancel | Aperture | The request is aborted and the composer reopens ([code][a-chat-cancel]) |

Error turns have `id: null`. They are not part of the conversation: Aperture gives them a local
id, shows no rewrite link, and never sends them back. Reel drops any that arrive
([Aperture][a-conv-normalize], [Reel][r-http-models]). Mosaic's client-visible messages name "the
configured conversational planning service" and never its address. The address and Reel's raw
reply go to Mosaic's log ([code][m-relay-env]).

**A gap between Mosaic and Aperture:** after the first turn, an error turn does not appear in
Aperture's transcript.

- Mosaic's GraphQL `converseQuerySpec` always returns `turns`. By design, when the relay produced
  an error, `turns` is the list the caller sent, unchanged, and the error is only in `turn`
  ([code][m-gql-echo]; the result type's own description says so). A request with one earlier
  turn and no draft came back as an error turn plus that one turn *(observed on a local demo,
  3 Dec 2026)*.
- Aperture treats any non-empty `turns` as the whole conversation and appends `turn` only when
  `turns` is empty ([code][a-conv-normalize], [code][a-chat-replace]). It then clears the composer.
- So after an error the transcript looks unchanged, no message appears, and the typed request is
  gone *(not verified in a browser; this follows from the code)*.
- Aperture's test for this case gives the response no `turns` at all, which matches Mosaic's MCP
  reply but not its GraphQL reply ([test][a-chat-test]).

## Known limits

Each limit says where it lives. Cases from the [chat discovery test](../benchmarks/chat-discovery-set.md)
are linked where they show it.

| Limit | Where it lives | Status | Discovery cases |
|---|---|---|---|
| **A "has none" link that Aperture cannot compile runs as "has some".** This covers a to-one `none` link, a `none` link whose sub-conditions do not compile, and a `none` link in an OR query where any condition does not compile. The builder shows its validation error but still lists the opposite set as the matching rows | Aperture's runner: it does not validate a query that arrives through the URL, and its semijoin ignores the quantifier ([runner][a-planner]) | Observed on a local demo, 4 Dec 2026. "Brains whose donor is not over 70", put in the URL, listed 21 brains, which is the count for "over 70". Mosaic's GraphQL `not` filter gives the right 16. The chat's **Run this query** takes the same path (read in code) | Not covered: the test checks answers with Mosaic's query tools, not Aperture's screen |
| **No summaries.** A QuerySpec returns records, never counts per group, minimum and maximum, or averages. Reel is told to say so ([prompt][r-turn-grounding]). Mosaic has count, facet and range tools on MCP ([code][m-mcp-count]), but the chat path never uses them | QuerySpec shape (Mosaic) and Reel's prompt | Read in code; seen in every Level 1 case | [1.1–1.8](../benchmarks/chat-discovery-set.md#q-1-1), [T.3](../benchmarks/chat-discovery-set.md#q-t-3) |
| **A constraint can be dropped silently.** Asked for "donors with at least 3 samples", the chat said it filtered on that and sent an empty condition list, which returns every donor. Mosaic accepts it because an empty list is valid | Reel's model output; nothing checks words against the query | Observed on a local demo, 1 Dec 2026 | [1.4](../benchmarks/chat-discovery-set.md#q-1-4) |
| **A disease filter always fails.** `Diagnosis.disease` takes the brain bank's `Disease` enum, which is defined by an ontology (LinkML `reachable_from`, Mondo) and lists no values ([schema][s-disease]). Mosaic accepts only listed enum values, so it rejects every value: "Valid values: []" ([code][m-enum-check]) | Mosaic's enum check, with the brain bank schema at both `43a93d6` and `a2b054c` | Seen as an error turn on a local demo, 1 Dec 2026; schema read at both commits | [2.1](../benchmarks/chat-discovery-set.md#q-2-1) |
| **Links are one hop deep.** A link condition holds only field conditions on the related record ([Mosaic's model][m-qs-model]), so "donors with RNA-seq datasets" cannot be one QuerySpec. When the model nests a link inside a link, Mosaic rejects it | QuerySpec v1 (Mosaic) | Read in code; seen as error turns | [2.3](../benchmarks/chat-discovery-set.md#q-2-3), [2.4](../benchmarks/chat-discovery-set.md#q-2-4) |
| **Structured values take only `eq`, `in` and `is_null`.** A quantity with a unit (for example a sample's mass) cannot be compared with `gt` ([operators][m-ops]) | Mosaic's operator rules | Read in code; seen as an error turn | [2.6](../benchmarks/chat-discovery-set.md#q-2-6) |
| **Error turns after the first turn are not shown in Aperture** (see [Error handling](#error-handling)) | Between Mosaic's GraphQL resolver and Aperture's chat panel | Mosaic half observed on a local demo, 3 Dec 2026; Aperture half read in code | Any error case, mid-conversation |
| **"Held for review" never reaches the user.** After a reword, a later turn whose query changed is applied without a confirm step | Mosaic's relay and GraphQL types; Aperture's panel | Read in code; stated in the turn contract | — |
| **A proposed sort is not applied.** Reel can propose one sort field. Aperture shows it only in the raw JSON view and never sends it | Aperture's planner and its QuerySpec type | Read in code | — |
| **The chat never proposes columns, nested groups or a point in time** | Reel's tool schema and normaliser | Read in code | — |
| **Rewording is slow and can time out.** Every later turn is replayed in sequence, each with the full grounding, inside one 120 s budget | Reel's conversation logic; Mosaic's timeout | Read in code; not timed | — |
| **Reel's prompt contradicts itself on reverse links.** It says "There is no reverse traversal" but lists reverse links, such as `Donor.samples` when declared, among the legal edges ([code][r-spec-edges]) | Reel's grounding text | Read in code; effect not measured | [0.4](../benchmarks/chat-discovery-set.md#q-0-4) passed with a reverse link |
| **The builder is locked during a conversation.** A hand edit means Clear, which drops the transcript. The builder's own Run is disabled | Aperture's conversation state and builder | Read in code | [T.2](../benchmarks/chat-discovery-set.md#q-t-2) could only be tested outside Aperture |
| **Every turn sends the whole schema.** On brain bank `a2b054c` the rendered grounding is about 300 KB of text. The demo-reel README on datahelix `main` estimates about 86k prompt tokens per turn. Reel sets no prompt caching ([call][r-turn-call]) | Reel | Size measured locally, 1 Dec 2026; token figure is the README's estimate | — |
| **Link conditions can fall back to a capped semijoin.** When a link condition does not compile to `where:`, Aperture matches at most 500 related records and says so | Aperture's planner | Read in code | — |
| **Results come 25 rows a page** in the builder | Aperture's builder | Read in code | — |
| **No authentication on any surface.** The demo is for one user on a trusted network | Mosaic; the recipe | Read in code | — |

## Glossary

| Term | Meaning |
|---|---|
| **QuerySpec** | The query object the builder, the chat and Mosaic share: an anchor, AND or OR, conditions, and optional columns, sort and point in time. Version 1 (`"v": 1`). See [contracts](chat-query-contracts.md#the-queryspec) |
| **Anchor** | The entity type a query returns, by LinkML class name, for example `Donor`. Each result row is one of these |
| **Condition** (criterion) | One filter. A *field condition* tests one field of the anchor. A *link condition* (`kind: "related"`) tests records reached through a reference |
| **Edge** | The reference field a link condition follows. *Forward*: the anchor holds the reference (`Sample.donor`). *Reverse*: declared with LinkML `inverse:` (`Donor.samples`) |
| **Quantifier** | `some` (at least one linked record matches) or `none` (no linked record matches) |
| **Family, kind** | An abstract class (`Sample`) and the concrete classes it covers (`Brain`, `Blood`, …) |
| **Capability manifest** | Mosaic's description of what can be queried: entities, fields, operators, enum values, links, families. Served as `mosaic://capabilities` |
| **Grounding** | The manifest rendered into prompt text, plus the conversation and current draft, sent to the model on every call |
| **Turn** | One request and its reply. Status `proposal` (a new query), `clarification` (no query change), `suspended` (invalidated by a reword) or `error` (Mosaic could not complete it) |
| **Draft** | The query the conversation has built: the newest proposal's QuerySpec |
| **Reword (edit)** | Sending new words for an earlier turn with `editTurnId`. Reel redoes it and replays every later turn |
| **Held for review** | A replayed turn whose query changed, meant to wait for confirmation. Not shown by Aperture v0.8.0 |
| **Semijoin** | Aperture's fallback for a link condition: find the matching related records first, then filter the anchor by their ids |
| **Certified pair** | The exact Mosaic and Aperture images recorded in `certification/composition.lock.json` and tested together |
| **MCP** | Model Context Protocol: the interface Mosaic offers to programs that plan queries, with resources, tools and a prompt |
| **Exon** | The prototype Reel's code came from. The name remains in `MOSAIC_EXON_URL`, `MOSAIC_EXON_TIMEOUT`, Mosaic's code and Reel's system prompt ("You are Exon") |

<!-- Sources at the release tags -->
[a-builder-adopt]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/QueryBuilderView.tsx#L602-L659
[a-builder-lock]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/QueryBuilderView.tsx#L815-L827
[a-builder-run]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/QueryBuilderView.tsx#L532-L564
[a-builder-runbtn]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/QueryBuilderView.tsx#L914-L925
[a-chat-cancel]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/ChatPanel.tsx#L89-L101
[a-chat-labels]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/ChatPanel.tsx#L330-L342
[a-chat-replace]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/ChatPanel.tsx#L130-L140
[a-chat-rewrite]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/ChatPanel.tsx#L362-L375
[a-chat-send]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/ChatPanel.tsx#L103-L156
[a-chat-spec]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/ChatPanel.tsx#L394-L473
[a-chat-test]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/ChatPanel.test.tsx#L320-L382
[a-conv-build]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/data/conversation.ts#L241-L299
[a-conv-current]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/data/conversation.ts#L362-L369
[a-conv-derive]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/data/conversation.ts#L140-L197
[a-conv-normalize]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/data/conversation.ts#L303-L360
[a-ctx]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/ConversationContext.tsx#L17-L90
[a-planner]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/planner.ts#L53-L193
[a-qs-types]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/querySpec.ts#L100-L137
[a-qs-validate]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/querySpec.ts#L596-L682
[a-qs-wire]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/querySpec.ts#L374-L390
[a-source-converse]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/data/mosaicSource.ts#L584-L599
[a-source-list]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/data/mosaicSource.ts#L303-L397
[a-url]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/features/collections/urlState.ts#L141-L158
[a-where]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/whereCompiler.ts#L87-L146
[d-checkpins]: https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/check_pins.py#L1-L19
[d-compose-demo]: https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/docker-compose.yml#L19-L45
[d-compose-exon]: https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/docker-compose.yml#L34-L41
[d-compose-reel]: https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/docker-compose.yml#L47-L87
[d-dockerfile-data]: https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/Dockerfile#L26-L41
[d-dockerfile-pins]: https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/Dockerfile#L23-L24
[d-entrypoint]: https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo/entrypoint.sh#L20-L36
[d-lock]: https://github.com/datahelix-platform/datahelix/blob/v0.7.0/certification/composition.lock.json
[d-makefile-creds]: https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/Makefile#L78-L86
[d-makefile-gate]: https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/Makefile#L23-L25
[d-nginx-graphql]: https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/nginx.conf#L19-L30
[d-nginx-mcp]: https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/nginx.conf#L48-L68
[d-readme]: https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/README.md
[d-supervisord]: https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/supervisord.conf#L10-L11
[m-actor]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/middleware.py#L46-L88
[m-caps]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/schema_typing.py#L442-L606
[m-enum-check]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/query_spec.py#L453-L461
[m-gql-echo]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/graphql/resolvers.py#L562-L573
[m-gql-list]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/graphql/resolvers.py#L1028-L1107
[m-gql-register]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/graphql/resolvers.py#L1983-L1998
[m-gql-types]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/graphql/resolvers.py#L442-L514
[m-mcp-count]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/server.py#L467-L503
[m-mcp-execute]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/server.py#L373-L465
[m-mcp-router]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/router.py#L19-L78
[m-noauth]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/serve/routers/base.py#L1-L7
[m-ops]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/schema_typing.py#L392-L439
[m-qs-model]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/query_spec.py#L72-L106
[m-relay-check]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L80-L148
[m-relay-env]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L51-L57
[m-relay-envelope]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L388-L394
[m-relay-errors]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L239-L294
[m-relay-revalidate]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L325-L386
[m-relay-run]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L212-L238
[m-relay-timeout]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L36-L77
[m-relay-untrusted]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L198-L205
[m-serve]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/serve/__init__.py#L79-L123
[r-boundary]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/planner/boundary.py#L43-L93
[r-config]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/config.py#L33-L67
[r-conv-blocks]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/story/conversation.py#L141-L159
[r-conv-draft]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/story/conversation.py#L55-L67
[r-conv-edit]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/story/conversation.py#L294-L367
[r-conv-retry]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/story/conversation.py#L169-L231
[r-dockerfile]: https://github.com/datahelix-platform/reel/blob/v0.3.0/Dockerfile#L47-L51
[r-http-append]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L172-L217
[r-http-edit]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L145-L170
[r-http-main]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L289-L340
[r-http-models]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L51-L110
[r-http-turn]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L139-L275
[r-spec-edges]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/planner/spec_planner.py#L243-L270
[r-spec-normalize]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/planner/spec_planner.py#L542-L611
[r-spec-render]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/planner/spec_planner.py#L186-L240
[r-spec-tool]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/planner/spec_planner.py#L68-L172
[r-tc-amend1-compat]: https://github.com/datahelix-platform/reel/blob/v0.3.0/design/turn-contract.md#compatibility-why-every-addition-is-optional
[r-turn-call]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/story/turn.py#L257-L349
[r-turn-grounding]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/story/turn.py#L160-L198
[r-turn-normalize]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/story/turn.py#L352-L431
[r-turn-prompt]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/story/turn.py#L201-L218
[r-turn-tool]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/story/turn.py#L45-L137
[s-disease]: https://github.com/VA-NCPTSDBB-Bioinformatics/brainbank-hippo-schema/blob/a2b054c9575afd8967cd46fd7794b09d89f209c6/schema/pathology.yaml#L62-L84
