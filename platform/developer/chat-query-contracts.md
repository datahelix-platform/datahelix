# Chat and query contracts

!!! info "Versions"
    Describes **Mosaic v0.16.1, Aperture v0.8.0, Reel v0.3.0 and datahelix v0.7.0**; checked 4 Dec 2026.
    Every claim links to the source at those tags. GraphQL type listings marked *observed* were read
    from a running demo-reel stack by introspection, on brain bank schema `a2b054c`.

This page is the field-by-field reference for what moves between Aperture, Reel and Mosaic:

- the **QuerySpec**, the query object all three share;
- **Reel's turn contract**, the `/turn` request and response;
- **Mosaic's surfaces** the chat path uses: the GraphQL mutation and list queries, and the MCP
  resources and tools.

For how the pieces fit together and the order things happen in, see
[How Aperture, Reel and Mosaic work together](aperture-reel-mosaic.md).

## The QuerySpec

A QuerySpec describes one query: which entity type to return, and the conditions those records
must meet. It is JSON, spelled in LinkML names: the anchor is a class name, and fields and links
are slot names. Mosaic's parser and validator are the authority ([parser][m-qs-parse],
[validator][m-qs-validate]). Aperture's type is a documented subset ([code][a-qs-types]), and Reel's
model can produce a smaller subset ([tool schema][r-spec-tool]).

The chat proposed this one for "show me donors older than 70 with a post-mortem interval under
24 hours" ([discovery case 0.1](../benchmarks/chat-discovery-set.md#q-0-1)):

```json
{
  "v": 1,
  "anchor": "Donor",
  "mode": "AND",
  "criteria": [
    {"kind": "field", "slot": "age_at_death", "op": "gt", "value": 70},
    {"kind": "field", "slot": "post_mortem_interval_hours", "op": "lt", "value": 24}
  ]
}
```

### Top-level keys

| Key | Type | Required | Meaning |
|---|---|---|---|
| `v` | the integer `1` | yes | Wire version. Any other value is `INVALID_QUERYSPEC_SHAPE` |
| `anchor` | string | yes | The class to return, for example `Donor`. Each result row is one of these |
| `mode` | `"AND"` or `"OR"` | yes | How the top-level conditions combine |
| `criteria` | list | yes in practice | The conditions. An empty list means every record of the anchor. Mosaic reads a missing list as empty; Reel's request check and Aperture's reader require it |
| `columns` | list | no | Values to return per row, including values reached through links. See [Columns](#columns) |
| `sort` | list | no | At most one `{slot, direction}`. See [Sort](#sort) |
| `asOf` | string | no | A point in time. `as_of` is also accepted. See [Point in time](#point-in-time) |

Mosaic does not reject unknown top-level keys; it ignores them ([parser][m-qs-parse]).

### Conditions

Each entry in `criteria` has a `kind`: `field`, `related` or `group` ([parser][m-qs-criterion]).

**A field condition** tests one field of the record it applies to: the anchor at the top level,
or the linked record inside a link condition.

```json
{"kind": "field", "slot": "age_at_death", "op": "gt", "value": 70}
```

**A link condition** (`kind: "related"`) tests records reached through a reference field. The
chat proposed this for "brain samples from the hippocampus"
([case 0.7](../benchmarks/chat-discovery-set.md#q-0-7)), anchored on `Brain`:

```json
{
  "kind": "related",
  "edge": "anatomical_site",
  "quantifier": "some",
  "criteria": [{"kind": "field", "slot": "name", "op": "contains", "value": "hippocampus"}]
}
```

- **`edge`** is a reference field of the record the condition applies to. It can be a forward
  reference, which the record itself holds (`Sample.donor`), or a reverse link that the schema
  declares with LinkML `inverse:` (`Donor.samples`). See [What a link can follow](#what-a-link-can-follow).
- **`quantifier`**: `some` means at least one linked record meets every sub-condition. `none` means
  no linked record does.
- **`criteria`** are field conditions on the linked record, combined with AND. Only field
  conditions: Mosaic parses every entry as a field condition and does not read its `kind`, so a
  link inside a link fails with `INVALID_QUERYSPEC_SHAPE`, "'slot' must be a string"
  ([parser][m-qs-related]).
- **Empty `criteria`** means "has at least one linked record" (`some`) or "has no linked record"
  (`none`). The chat proposed this for "donors who have no samples at all"
  ([case 0.4](../benchmarks/chat-discovery-set.md#q-0-4)):

```json
{"kind": "related", "edge": "samples", "quantifier": "none", "criteria": []}
```

**A group** nests conditions with their own AND or OR:

```json
{"kind": "group", "mode": "OR", "criteria": [ ... ]}
```

Groups nest at most three deep. A fourth level is `DEPTH_EXCEEDED` ([parser][m-qs-criterion]).
Neither Reel nor Aperture produces groups. Only a spec written by hand and sent to Mosaic's MCP
tools uses them.

### Operators

Mosaic decides the operators for each field from the schema, in this order
([code][m-ops]):

| Field type | Operators |
|---|---|
| Reference (a link to another record) | none: filter it with a link condition |
| Multivalued, any other type | `eq`, `is_null` |
| Enum | `eq`, `neq`, `in`, `is_null` |
| Structured value (an inline object, for example `Brain.mass`) | `eq`, `in`, `is_null` |
| Ordered scalar: `integer`, `float`, `double`, `decimal`, `date`, `datetime`, `time` | `eq`, `neq`, `in`, `gt`, `gte`, `lt`, `lte`, `is_null` |
| Boolean | `eq`, `neq`, `is_null` |
| Any other scalar (`string`, `uri`, …) | `eq`, `neq`, `in`, `contains`, `is_null` |

The order matters: a multivalued enum takes only `eq` and `is_null`. Each field's operators are
listed in the capability manifest as `filter_ops` (see [The capability manifest](#the-capability-manifest)).

Mosaic checks values as follows ([code][m-qs-field-validate]):

- **`in`** needs a list (`INVALID_VALUE_TYPE`).
- **`is_null`** needs `true` or `false` (`INVALID_VALUE_TYPE`). `true` means the field has no value.
  Reel replaces a non-boolean operand with `true` before Mosaic sees it ([code][r-spec-normalize]).
- **Every other operator** needs a non-null `value` (`MISSING_VALUE`).
- **Enum values** given as strings must be in the enum. `INVALID_ENUM_VALUE` lists the valid ones.
- **An operator name** outside the nine above is `INVALID_QUERYSPEC_SHAPE`, listing the valid names.
- **A field operator on a reference** is `UNSUPPORTED_OP`, with a message that says to use a link
  condition instead.

Mosaic's validator does not check that a value fits the field's type, for example a string for a
number field. What happens when such a query runs was not tested.

### What a link can follow

- **A reference field whose target type Mosaic exposes.** The manifest marks such a field
  `predicate: true`. A reference to a type that is not exposed is `NOT_PREDICATE_FILTERABLE`; a
  name that is not a reference is `UNKNOWN_EDGE` ([code][m-qs-related-validate]).
- **Reverse links only where the schema declares them** with `inverse:`. The manifest lists them
  as reference fields with `inverse_of` set to the forward field they mirror
  ([field][m-caps-inverse], [manifest][m-caps-json]).
- **A family.** A link may target an abstract class; families are in the manifest, so the link is
  filterable ([code][m-caps-model]).
- **One hop.** A link condition holds field conditions only. To ask about records two links
  away, anchor on the middle type, or use a column to show values from further out.
- **Not with `asOf`.** Any link condition, anywhere, plus `asOf` is
  `ASOF_RELATIONSHIP_FILTER_UNSUPPORTED` ([code][m-qs-validate]).

### Columns

`columns` asks for values per result row ([parser][m-qs-columns],
[validator][m-qs-column-validate]):

```json
"columns": [
  {"path": ["age_at_death"]},
  {"path": ["samples", "anatomical_site", "name"], "mode": "joinIds"}
]
```

!!! note
    The second column is an illustration of the shape, not a query that has been run. Whether it
    validates depends on the schema.

- **A one-element path** names a field of the anchor.
- **A longer path** follows one or two reference hops, forward or declared reverse, and ends in a
  field of the record it reaches. At most three elements in all; a longer path is
  `COLUMNS_NOT_SUPPORTED`.
- **`mode`** is required when a hop is to-many, and refused when none is
  (`INVALID_QUERYSPEC_SHAPE`):
    - `count` and `joinIds` keep one row per anchor;
    - `explode` returns one row per anchor and linked record.
- **One to-many hop per path, one exploded link per spec.** A second of either is
  `COLUMNS_NOT_SUPPORTED`.
- **The same path in two modes** is refused; an exact repeat is dropped. Unknown keys in a column
  entry are refused, with a hint when the key is an old draft spelling (`aggregate`, `explode`,
  `many`).
- **A reverse hop with `asOf`** is `ASOF_REVERSE_HOP_UNSUPPORTED`.
- **A non-reference hop** is `NOT_A_REFERENCE`, and a hop to a type that is not exposed is
  `NOT_PREDICATE_FILTERABLE`.

Who uses columns:

- **Mosaic's `execute_query_spec`** returns them. Each item carries a `columns` object keyed by the
  dot-joined path. An exploding column adds a `grain` object, and `total` still counts anchors
  ([code][m-mcp-execute]). Mosaic's count, facet, range and search tools refuse columns
  (`COLUMNS_NOT_APPLICABLE`).
- **Aperture** keeps columns as view state and fetches the values itself, through nested GraphQL
  selections. It does not send `columns` to Mosaic to run ([type comment][a-qs-types]).
- **Reel** never proposes columns, and drops them if the model writes some. It reads the reader's
  columns in the draft Aperture sends ([tool][r-spec-tool], [normaliser][r-spec-normalize],
  [Aperture][a-qs-wire]).
- **The manifest** says what this Mosaic supports: `"column_projection": "traversal"` on every
  entity ([code][m-caps-json]).

### Sort

```json
"sort": [{"slot": "age_at_death", "direction": "desc"}]
```

- **One entry at most.** A second is `MULTI_COLUMN_SORT_UNSUPPORTED`, because Mosaic's list query
  takes one `orderBy` ([code][m-qs-validate]).
- **`direction`** is `asc` (the default) or `desc` ([parser][m-qs-sort]).
- **The field must be on the anchor and orderable:** a single-valued scalar or enum, marked
  `orderable: true` in the manifest. Otherwise `UNORDERABLE_SORT_FIELD`, or `UNKNOWN_SLOT` for an
  unknown name.
- **Who applies it:** Mosaic's `execute_query_spec` and `search_query_spec`. Count, facet and
  range refuse it (`SORT_NOT_APPLICABLE`). Aperture ignores it (see
  [Who supports what](#who-supports-what)).

### Point in time

`asOf` (or `as_of`) is a timestamp string. Mosaic's parser checks only that it is a string
([parser][m-qs-parse]).

- **It cannot be combined with** any link condition, or with a column that follows a reverse link.
- **`execute_query_spec` and `count_query_spec` accept it.** Facet, range and search refuse it
  (`ASOF_NOT_SUPPORTED`) ([code][m-mcp-aggregate]).
- **On a GraphQL list query, `asOf` cannot be combined with `orderBy`**
  (`ASOF_ORDERING_UNSUPPORTED`) ([code][m-gql-list]).
- **Neither Reel nor Aperture** produces it.

### Limits

| Limit | Value | Enforced by |
|---|---|---|
| Group nesting | 3 levels | Mosaic (`DEPTH_EXCEEDED`) |
| Link depth in conditions | 1 hop | Mosaic (`INVALID_QUERYSPEC_SHAPE`) |
| Column path | 2 hops, then a field | Mosaic (`COLUMNS_NOT_SUPPORTED`) |
| To-many hops per column path | 1 | Mosaic (`COLUMNS_NOT_SUPPORTED`) |
| Exploded links per spec | 1 | Mosaic (`COLUMNS_NOT_SUPPORTED`) |
| Sort fields | 1 | Mosaic (`MULTI_COLUMN_SORT_UNSUPPORTED`) |
| MCP execute and search page | `limit` 1 to 1000, default 100; `offset` ≥ 0 | Mosaic ([code][m-mcp-execute]) |
| GraphQL list page | `limit` default 100, `offset` default 0 | Mosaic ([code][m-gql-list]) |
| Builder page | 25 rows | Aperture |
| Aperture list page | 1 to 500 | Aperture ([code][a-source-page]) |
| Semijoin fallback | 500 related records | Aperture ([code][a-planner]) |

### Error codes

Mosaic checks a QuerySpec in two stages ([parser][m-qs-parse], [validator][m-qs-validate]):

1. **Shape.** It stops at the first problem.
2. **Validation against the capability manifest.** It reports every problem it finds.

Each error has a `code`, a `path` such as `$.criteria[0].op`, and a `message` that names the
offending field and, for operators and enum values, the valid set.

| Code | Raised when |
|---|---|
| `INVALID_QUERYSPEC_SHAPE` | The object's shape is wrong: `v` is not 1, `anchor` is missing, `mode` or `kind` has a bad value, a link sits inside a link, a column entry is malformed, an operator name is unknown, or `mode` is set on a column with no to-many hop |
| `DEPTH_EXCEEDED` | Groups nest more than three deep |
| `UNKNOWN_ANCHOR` | The anchor is not in the manifest, or its class opts out of anchoring with `mosaic_anchor: false` |
| `UNKNOWN_SLOT` | A field, column path element or sort field does not exist |
| `UNSUPPORTED_OP` | The operator is not allowed for the field's type, or any operator is used on a reference |
| `INVALID_VALUE_TYPE` | `in` without a list, or `is_null` without a boolean |
| `MISSING_VALUE` | The operator needs a value and none was given |
| `INVALID_ENUM_VALUE` | An enum value is not in the enum |
| `UNKNOWN_EDGE` | A link condition names something that is not a reference |
| `NOT_PREDICATE_FILTERABLE` | A link or column hop reaches a type that is not exposed |
| `NOT_A_REFERENCE` | A column path hops through a field that is not a reference |
| `COLUMNS_NOT_SUPPORTED` | A column path is too deep, a to-many hop has no `mode`, a path has two to-many hops, or a second link explodes |
| `ASOF_RELATIONSHIP_FILTER_UNSUPPORTED` | `asOf` together with any link condition |
| `ASOF_REVERSE_HOP_UNSUPPORTED` | `asOf` together with a column that follows a reverse link |
| `MULTI_COLUMN_SORT_UNSUPPORTED` | More than one sort entry |
| `UNORDERABLE_SORT_FIELD` | The sort field is not orderable |

Mosaic's MCP tools add codes of their own ([code][m-mcp-aggregate], [code][m-mcp-execute]):

| Code | Raised when |
|---|---|
| `INVALID_LIMIT`, `INVALID_OFFSET` | `limit` outside 1 to 1000, or a negative `offset` (execute, search) |
| `COMPILE_ERROR` | A valid spec failed to compile. This is a Mosaic bug, reported with a code |
| `COLUMNS_NOT_APPLICABLE` | `columns` sent to count, facet, range or search |
| `SORT_NOT_APPLICABLE` | `sort` sent to count, facet or range |
| `ASOF_NOT_SUPPORTED` | `asOf` sent to facet, range or search |
| `UNKNOWN_AGGREGATION_FIELD`, `UNAGGREGATABLE_FIELD` | The `field` argument of facet or range is unknown, or cannot be faceted or ranged |

The GraphQL list query raises `ASOF_ORDERING_UNSUPPORTED` and `ASOF_RELATIONSHIP_FILTER_UNSUPPORTED`
as GraphQL errors ([code][m-gql-list]).

**Where the codes surface.**

- **MCP tools** return `{"valid": false, "errors": [{"code", "message", "path"}]}`.
- **The chat** puts them in an error turn's message, in the form `CODE at path: message; …`,
  ending "Nothing was applied." ([code][m-relay-revalidate]).
- **Aperture's builder** checks hand-built specs itself and reports prose, not codes, for example
  "Criterion 1: operator “contains” is not available on this endpoint." ([code][a-qs-validate]).

### Who supports what

| | Mosaic accepts | Reel can propose | Aperture builds and runs |
|---|---|---|---|
| Field conditions | Yes | Yes | Yes, with its own operator sets (below) |
| Link condition, `some` | Yes | Yes | Yes: through `where:`, or a semijoin capped at 500 |
| Link condition, `none` | Yes | Yes | To-many links, through `where:`. Otherwise the builder flags it, but a query from the URL or the chat runs it as `some` ([known limit](aperture-reel-mosaic.md#known-limits)) |
| Groups | Yes, 3 levels | No | No |
| Columns | Yes (`execute_query_spec`) | No. Reads the reader's | Yes, fetched by Aperture itself |
| Sort | Yes, one field | Yes, one field | No. A proposed sort shows only in the chat panel's raw JSON view and is not applied |
| Point in time | Yes | No | No |
| Reverse links | Where declared | Where declared, listed in its prompt | Where declared. Also undeclared ones through a client-side semijoin |

Sources: [Mosaic][m-qs-validate]; [Reel's tool][r-spec-tool] and [normaliser][r-spec-normalize];
[Aperture's type][a-qs-types], [validator][a-qs-validate], [planner][a-planner] and
[proposal pane][a-chat-spec]. Aperture's undeclared reverse links use keys of the form
`rev:<collection>.<field>`, which never reach a server ([code][a-qs-rev]).

### Aperture's builder: fields and operators

The hand builder works from GraphQL introspection, not from Mosaic's manifest
([code][a-columnfor], [code][a-qs-ops]).

**Field kinds.** Each field gets one of id, text, number, boolean, date, enum, or reference.
Multivalued scalar and enum fields are hidden from the builder.

**Operators per kind,** offered only when the endpoint also advertises them:

| Kind | Operators |
|---|---|
| Number, date | `eq`, `neq`, `in`, `gt`, `gte`, `lt`, `lte`, `is_null` |
| Boolean | `eq`, `neq`, `is_null` |
| Enum | `eq`, `neq`, `in`, `is_null` |
| Reference, id | `eq`, `neq`, `in`, `is_null` |
| Text, and any other scalar | `eq`, `neq`, `in`, `contains`, `is_null` |

**Differences from Mosaic's QuerySpec rules:**

- **References by id.** Aperture lets a condition compare a reference's id with `eq`, `neq`, `in`
  or `is_null`. It runs through the flat `filters:` list, which Mosaic accepts on a single-valued
  reference's stored id ([Mosaic's note][m-ops]). Mosaic's QuerySpec validator refuses the same
  condition (`UNSUPPORTED_OP`). Such a spec runs in Aperture but not through Mosaic's QuerySpec
  tools.
- **Structured values.** `Brain.mass` is typed `JSON` in GraphQL *(observed)*. By the code,
  Aperture classifies a `JSON` field as text and offers text operators *(not tried)*.
- **Hand-built specs never reach Reel.** The chat sends only the conversation's own draft plus the
  reader's columns ([code][a-qs-wire]), and the builder is locked while that draft exists.

## Reel's turn contract

Reel serves one endpoint, `POST /turn`, and only Mosaic calls it. The normative description is
Reel's [turn contract][r-tc]. The models are in [serve/http.py][r-http-models].

### Request

| Field | Type | Meaning |
|---|---|---|
| `utterance` | string, required | The new words: a new request, or new wording for an earlier turn |
| `query_spec` | object or null | The reader's current draft. On an append it must be null exactly when `turns` contain no proposal. Not used on a reword |
| `turns` | list of turns, default `[]` | The conversation so far, in order, as last returned. Turns with status `error` are dropped before planning |
| `edit_turn_id` | string or null | Set it to reword that turn instead of appending a new one |

Reel checks only the outer shape of `query_spec` ([guard][r-http-guard]):

- `v` is the integer 1;
- `anchor` is a string;
- `mode` is AND or OR;
- `criteria` is a list;
- `columns`, if present, is a list of `{path, mode?}` with non-empty string paths.

Anything deeper is Mosaic's job: it re-checks every proposal Reel returns ([code][m-relay-revalidate]).

### Response

| Field | Meaning |
|---|---|
| `turn` | The turn this call produced: the new turn, or the reworded one |
| `turns` | The whole conversation after this call. Replace your list with it |
| `suspended_turn_ids` | Ids that became `suspended` during a reword. `[]` on an append |
| `held_turn_ids` | Ids held for review after a reword, in order. `[]` on an append |

### Turn fields

| Field | Meaning |
|---|---|
| `id` | A random hex string minted by Reel ([code][r-conv-draft]). A reworded turn keeps its id, and so do the turns replayed after it |
| `utterance` | The words for this turn |
| `status` | `proposal`, `clarification` or `suspended` |
| `query_spec` | The **full** QuerySpec on a proposal, not a list of changes. Null otherwise |
| `message` | The plain-language readback of a proposal, the question or answer of a clarification, or why a turn was suspended |
| `held_for_review` | Present, and true, only on a replayed turn whose query changed |
| `previous_query_spec` | Present only with `held_for_review`: the query the user last accepted for that step |

Reel serialises with `exclude_unset`, so the last two fields are absent on every other turn
([code][r-http-handler]). "Changed" ignores the order of conditions ([code][r-conv-equal]).

### Statuses

| Status | Meaning |
|---|---|
| `proposal` | Changes the draft. Carries the full QuerySpec |
| `clarification` | Changes nothing. Either a question back, or an answer about what the data holds. Reel marks the second kind internally so that it does not suspend later turns on a reword; the marker is not on the wire ([code][r-conv-blocks]) |
| `suspended` | Only after a reword. The replay could not carry this turn, and the message says why. Every turn after it is suspended too |
| `error` | Never produced by Reel. Mosaic's status for a call that failed (see [Mosaic's relay](#the-graphql-mutation-conversequeryspec)). Reel accepts error turns in `turns` and drops them |

### HTTP status codes

| Status | When | What reaches Aperture |
|---|---|---|
| 200 | A turn was produced | Mosaic checks the shape and validates every proposal. A failure there still becomes an error turn |
| 400 | `edit_turn_id` is not in `turns`; a turn before the new or reworded one is held for review; `query_spec` is null while the turns hold a proposal, or the reverse; `query_spec` fails the outer-shape check | Error turn: "The configured conversational planning service rejected the request (HTTP 400)…". Reel's reason is in Mosaic's log |
| 422 | The body does not match the request model, for example a turn without an `id` or with an unknown status | The same, with HTTP 422 *(not verified: FastAPI's default behaviour)* |
| 502 | Planning failed: the provider kept failing after 3 retries, or the model's answer could not be parsed in 3 attempts | The same, with HTTP 502. Reel logs one warning line per 502, without the user's words unless `REEL_LOG_UTTERANCES=1` ([code][r-http-log]) |

Sources: [the handler][r-http-handler], [Mosaic's relay][m-relay-errors].

### Append and reword

**Append** (no `edit_turn_id`) ([handler][r-http-handler], [code][r-conv-append]):

1. Refuse if any turn in `turns` is held for review.
2. Check that `query_spec` is null exactly when the turns hold no proposal, then check its outer
   shape.
3. Plan the new turn from that `query_spec`: the reader's draft, which may carry columns the
   conversation never proposed ([code][r-http-draft]).

**Reword** (`edit_turn_id` set) ([code][r-conv-edit]):

1. Refuse if the id is unknown, or a turn before it is held for review.
2. Redo that turn against the turns before it. The wire `query_spec` is not used.
3. Replay every later turn's original words, in order, one model call each:
    - a blocking clarification suspends that turn and every turn after it, with no further
      model calls;
    - a proposal whose query changed is held for review
      ([code][r-conv-hold]).

Neither path validates queries. Mosaic validates every proposal Reel returns, including the
replayed ones ([code][m-relay-revalidate]).

## Mosaic's surfaces

### The GraphQL mutation `converseQuerySpec`

Registered only when `MOSAIC_EXON_URL` is set when the server starts ([code][m-gql-register]). The
types, *observed* on the demo:

```graphql
type Mutation {
  converseQuerySpec(
    utterance: String!
    querySpec: JSON = null
    turns: [ConversationTurnInput!] = null
    editTurnId: ID = null
  ): ConverseResult!
}

type ConverseResult {
  turn: ConversationTurn!
  turns: [ConversationTurn!]!
  suspendedTurnIds: [ID!]!
}

type ConversationTurn {
  id: ID                  # null only on an error turn
  utterance: String!
  status: String!         # proposal | clarification | suspended | error
  message: String!
  querySpec: JSON
}

input ConversationTurnInput {
  id: ID!
  utterance: String!
  status: String!
  message: String!
  querySpec: JSON = null
}
```

Rules ([types][m-gql-types], [resolver][m-gql-resolver], [relay][m-relay-errors]):

- **`turns` is always the whole conversation.** Replace your list with it.
- **On an error, `turns` is the list you sent, unchanged,** and the error appears only in `turn`
  (status `error`, `id` null). A client must show `turn` when its status is `error`; reading
  `turns` alone hides it. Aperture v0.8.0 does hide it after the first turn (see
  [Error handling](aperture-reel-mosaic.md#error-handling)).
- **Never send an error turn back.** The input type requires an `id`, which an error turn does not
  have.
- **Held-for-review flags do not cross this boundary.** The turn type has no field for them, and
  the relay drops `held_turn_ids` ([code][m-relay-envelope]).
- **Mosaic rebuilds the capability manifest on each call** to validate proposals ([code][m-gql-resolver]).

Mosaic's error turns ([code][m-relay-errors], [code][m-relay-check]):

| Cause | Message |
|---|---|
| No answer within `MOSAIC_EXON_TIMEOUT` | "The configured conversational planning service did not respond within 120s. The conversation is unchanged -- retrying the same utterance is safe." |
| Reel answered 4xx or 5xx | "The configured conversational planning service rejected the request (HTTP 400). The conversation is unchanged; the reason is in the Mosaic server log." |
| Unreachable, or not JSON | "Could not reach the configured conversational planning service. The conversation is unchanged; the reason is in the Mosaic server log." |
| Reel's answer breaks the turn contract | The problem, for example "a 'proposal' turn carries no 'query_spec' object." |
| A proposal fails Mosaic's checks | "The configured conversational planning service proposed a QuerySpec that failed validation against this deployment's capabilities: `CODE at path: message`. Nothing was applied." Replayed turns say "recomputed (turn id …)" instead of "proposed" |

Example: a follow-up sent with no draft, observed on the demo on 3 Dec 2026. Reel refused it
(400) without a model call:

```json
{
  "data": {
    "converseQuerySpec": {
      "turn": {
        "id": null,
        "status": "error",
        "message": "The configured conversational planning service rejected the request (HTTP 400). The conversation is unchanged; the reason is in the Mosaic server log.",
        "querySpec": null
      },
      "turns": [{"id": "t-fake", "status": "proposal", "message": "All donors."}],
      "suspendedTurnIds": []
    }
  }
}
```

### The GraphQL list queries

Aperture runs queries through Mosaic's per-entity list fields. The `donors` field, *observed* on
the demo:

```graphql
donors(
  filters: [FilterInput!] = null
  where: DonorFilter = null
  filterMode: FilterMode! = AND
  limit: Int! = 100
  offset: Int! = 0
  asOf: String = null
  orderBy: DonorOrderField = null
  orderDir: OrderDirection! = ASC
)
```

- **`where`** is the typed filter ([code][m-gql-filter]). It has one entry per field, in camelCase, holding that field's operators
  (`isNull` for `is_null`), plus `and`, `or` and `not`. A to-one reference takes the target's
  filter directly (`donor: DonorFilter`). A to-many reference, including a declared reverse link,
  takes `some` and `none` (`samples: SampleEdgeQuantifiers`). For example:

    ```graphql
    donors(where: {and: [{ageAtDeath: {gt: 70}}, {samples: {none: {id: {isNull: false}}}}]}) { items { id } total }
    ```

    That is what Aperture's compiler builds for an AND query with a condition on `age_at_death`
    and an empty `none` link on `samples`. An empty link becomes "the linked record's id is not
    null" ([compiler][a-where]). *(Worked out from the compiler's code, not captured from a
    request.)*
- **`filters`** is a flat list of `{field, value, op}`, with `op` defaulting to `EQ`, combined by
  `filterMode` ([code][m-gql-filterinput]). Mosaic combines `filters` with `where` by AND
  ([code][m-gql-list]).
- **`orderBy`** takes one field from an enum of the orderable fields (`AGE_AT_DEATH`, …). It cannot
  be combined with `asOf`.
- **The result** is `{ items { … } total }`.

### MCP

Mounted at `/mcp` when Mosaic runs with `--mcp` ([code][m-mcp-router]). The transport is
streamable HTTP, stateless, with JSON responses. It accepts only loopback `Host` headers unless
`MOSAIC_MCP_ALLOWED_HOSTS` widens the list. It has no authentication.

**Resources** ([code][m-mcp-resources]), both computed once when the server starts:

| URI | Content |
|---|---|
| `mosaic://schema` | The type model: every exposed entity and family with its fields, kinds and relationships |
| `mosaic://capabilities` | The capability manifest Reel plans against (see [below](#the-capability-manifest)) |

**Tools.** Every tool except `converse_query_spec` answers `{valid, errors, …}`, and none writes
data:

| Tool | Arguments | Returns |
|---|---|---|
| `validate_query_spec` | `query_spec` | `{valid, errors}`. Never runs anything ([code][m-mcp-validate]) |
| `execute_query_spec` | `query_spec`, `limit` (1 to 1000, default 100), `offset` | `{valid, errors, items, total}`, plus `grain` when a column explodes. Applies columns and sort ([code][m-mcp-execute]) |
| `count_query_spec` | `query_spec` | `{valid, errors, count}`. Equals `execute_query_spec`'s `total`. Accepts `asOf` ([code][m-mcp-count]) |
| `facet_query_spec` | `query_spec`, `field` | `{valid, errors, facets: [{value, count}]}`. Records with no value are not counted ([code][m-mcp-facet]) |
| `field_range_query_spec` | `query_spec`, `field` | `{valid, errors, min, max}` for a number, date or time field ([code][m-mcp-range]) |
| `search_query_spec` | `query_spec`, `q`, `limit`, `offset` | Like execute: full-text matches in rank order, unless `sort` is given ([code][m-mcp-search]) |
| `converse_query_spec` | `utterance`, `query_spec`, `turns`, `edit_turn_id` | `{turn, suspended_turn_ids, turns}`. On an error, `turns` is absent, meaning "keep your list". Only when `MOSAIC_EXON_URL` is set ([code][m-mcp-converse]) |

**Prompt.** `construct_query_spec(goal)` returns guidance for writing a QuerySpec by hand, with
sections on reverse links and families ([code][m-mcp-prompt]).

The chat path uses only `mosaic://capabilities`, once, when Reel starts. The discovery test sends
its questions through the GraphQL mutation, and checks the answers with `execute_query_spec`,
`count_query_spec` and `facet_query_spec`.

### The capability manifest

`mosaic://capabilities` is a JSON object keyed by class name ([builder][m-caps-model],
[serialiser][m-caps-json]).

**Per entity:**

| Key | Meaning |
|---|---|
| `name`, `accessor_name`, `description` | The class name, its plural accessor (as in GraphQL), and its description |
| `anchor` | Whether it may be a QuerySpec anchor |
| `abstract`, `parent`, `kinds` | Family information: whether it is abstract, its nearest exposed parent, and the concrete classes it covers |
| `search_available` | Whether full-text search returns anything for it |
| `column_projection` | `"traversal"`: columns may follow up to two hops |
| `fields` | One entry per field (below) |

**Per field:**

| Key | Meaning |
|---|---|
| `name`, `kind`, `range`, `multivalued`, `required`, `description` | The LinkML slot. `kind` is scalar, enum, reference or structured |
| `enum_name`, `enum_values` | For enums |
| `target_entity_type`, `inverse_of` | For references. `inverse_of` names the forward field when this is a declared reverse link |
| `filter_ops` | The operators the field takes (see [Operators](#operators)). Empty on a reference |
| `predicate` | A reference that a link condition can follow |
| `orderable`, `aggregatable`, `range_queryable`, `searchable` | Usable for sort, facet, min and max, and full-text search |
| `only_kinds` | On a family: the kinds that have this field. Empty means all |
| `role`, `identifier`, `has_default`, `is_external_xref` | Further slot metadata |

### REST

The chat and the builder do not use Mosaic's REST API. In demo-reel, the container health check
calls `/health`, and nginx also proxies `/docs` and `/openapi.json`. REST is for programs and
scripts ([routers][m-serve]).

<!-- Sources at the release tags -->
[a-chat-spec]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/ChatPanel.tsx#L394-L473
[a-columnfor]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/data/schemaModel.ts#L441-L480
[a-planner]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/planner.ts#L22-L193
[a-qs-ops]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/querySpec.ts#L521-L539
[a-qs-rev]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/querySpec.ts#L45-L66
[a-qs-types]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/querySpec.ts#L37-L137
[a-qs-validate]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/querySpec.ts#L596-L682
[a-qs-wire]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/querySpec.ts#L374-L390
[a-source-page]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/data/mosaicSource.ts#L620-L656
[a-where]: https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/src/query/whereCompiler.ts#L22-L146
[m-caps-inverse]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/schema_typing.py#L125-L130
[m-caps-json]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/serialize.py#L25-L94
[m-caps-model]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/schema_typing.py#L442-L606
[m-gql-filter]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/graphql/schema_builder.py#L1091-L1180
[m-gql-filterinput]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/graphql/resolvers.py#L167-L170
[m-gql-list]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/graphql/resolvers.py#L1028-L1107
[m-gql-register]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/graphql/resolvers.py#L1983-L1998
[m-gql-resolver]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/graphql/resolvers.py#L537-L596
[m-gql-types]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/graphql/resolvers.py#L442-L514
[m-mcp-aggregate]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/server.py#L260-L350
[m-mcp-converse]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/server.py#L684-L733
[m-mcp-count]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/server.py#L467-L503
[m-mcp-execute]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/server.py#L373-L465
[m-mcp-facet]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/server.py#L505-L548
[m-mcp-prompt]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/server.py#L734-L848
[m-mcp-range]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/server.py#L550-L594
[m-mcp-resources]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/server.py#L207-L235
[m-mcp-router]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/router.py#L19-L78
[m-mcp-search]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/server.py#L596-L682
[m-mcp-validate]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/mcp/server.py#L352-L371
[m-ops]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/schema_typing.py#L374-L439
[m-qs-column-validate]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/query_spec.py#L523-L659
[m-qs-columns]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/query_spec.py#L257-L323
[m-qs-criterion]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/query_spec.py#L210-L241
[m-qs-field-validate]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/query_spec.py#L396-L464
[m-qs-parse]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/query_spec.py#L326-L359
[m-qs-related]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/query_spec.py#L186-L207
[m-qs-related-validate]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/query_spec.py#L467-L503
[m-qs-sort]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/query_spec.py#L244-L249
[m-qs-validate]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/query_spec.py#L662-L749
[m-relay-check]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L80-L148
[m-relay-envelope]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L388-L394
[m-relay-errors]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L239-L310
[m-relay-revalidate]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L325-L386
[m-serve]: https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/serve/__init__.py#L79-L123
[r-conv-append]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/story/conversation.py#L265-L291
[r-conv-blocks]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/story/conversation.py#L141-L159
[r-conv-draft]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/story/conversation.py#L55-L67
[r-conv-edit]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/story/conversation.py#L294-L367
[r-conv-equal]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/story/conversation.py#L87-L106
[r-conv-hold]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/story/conversation.py#L355-L364
[r-http-draft]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L198-L205
[r-http-guard]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L222-L255
[r-http-handler]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L136-L219
[r-http-log]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L258-L275
[r-http-models]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L51-L110
[r-spec-normalize]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/planner/spec_planner.py#L542-L611
[r-spec-tool]: https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/planner/spec_planner.py#L68-L172
[r-tc]: https://github.com/datahelix-platform/reel/blob/v0.3.0/design/turn-contract.md
