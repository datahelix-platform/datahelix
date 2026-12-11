# Reel

*Describes Mosaic v0.16.1, Aperture v0.8.0, Reel v0.3.0 and datahelix v0.7.0; checked 8 Dec 2026.*

Reel plans a query from a plain-English request, for Aperture's chat panel. It proposes the next
query, or asks a question back. The query is a QuerySpec: a
query written as data, which the builder, the chat and Mosaic share. Reel draws nothing and runs no
queries
([package description](https://github.com/datahelix-platform/reel/blob/v0.3.0/pyproject.toml#L6-L8),
[README](https://github.com/datahelix-platform/reel/blob/v0.3.0/README.md?plain=1#L8-L9)).

## Status

- Version 0.3.0, released 23 Nov 2026 to pair with Aperture 0.8.0
  ([changelog](https://github.com/datahelix-platform/reel/blob/v0.3.0/CHANGELOG.md?plain=1#L3-L10)).
  The image is `ghcr.io/datahelix-platform/reel`
  ([release workflow](https://github.com/datahelix-platform/reel/blob/v0.3.0/.github/workflows/release.yml#L73)).
  The package `datahelix-reel` is not on PyPI, the public index of Python packages; `reel` there
  is an unrelated project (checked 8 Dec 2026).
- Not certified. The composition lock, the list of image versions tested together, holds only
  Mosaic and Aperture, and the bot that updates it refuses any other component
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/certification/scripts/bump_lock.py#L70-L72)).
  Whether Reel should join is an open question:
  [Should Reel be certified with Mosaic and Aperture?](https://github.com/datahelix-platform/datahelix/issues/146)
- Not built yet: saved data stories, and output in the View Contract, a planned format for a view
  together with its data
  ([README](https://github.com/datahelix-platform/reel/blob/v0.3.0/README.md?plain=1#L24-L26)).
  The contract's shape is an open question:
  [What shape should the View Contract take?](https://github.com/datahelix-platform/datahelix/issues/147)

## What it does today

- **One endpoint, `POST /turn`.** A request carries the new message and the conversation so far.
  The answer is a proposal, a question back, or a turn set aside after an earlier one was reworded
  ([code](https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L51-L85)).
- **Grounding at startup.** Reel reads what Mosaic can query, over MCP, once. It exits if Mosaic
  doesn't answer, and a schema change needs a restart
  ([code](https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L289-L316)).
- **A language model**, by default Claude Haiku 4.5 on Amazon Bedrock; `REEL_MODEL` picks another
  ([code](https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/config.py#L33-L34)).
  Reel is the only part that holds model credentials
  ([demo-reel README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/README.md?plain=1#L29-L30)).
- **Settings:** `MOSAIC_MCP_URL`, Mosaic's MCP address
  ([code](https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/planner/boundary.py#L43-L51));
  `REEL_TURN_HOST` and `REEL_TURN_PORT`, by default 127.0.0.1 and 9100
  ([code](https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L283-L286));
  `REEL_LOG_UTTERANCES=1` puts users' words in failure logs, which are redacted otherwise
  ([code](https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/redact.py#L24-L29)).

## How it fits with the other parts

- [Aperture](../aperture/index.md) never calls Reel. [Mosaic](../mosaic/index.md) passes each chat
  turn to Reel's `/turn`, at the address in `MOSAIC_EXON_URL`, and checks every proposal before
  Aperture sees it
  ([code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/converse_query_spec.py#L325-L386)).
  Exon was the prototype Reel grew from
  ([changelog](https://github.com/datahelix-platform/reel/blob/v0.3.0/CHANGELOG.md?plain=1#L150-L151)).
- `/turn` checks no credentials
  ([code](https://github.com/datahelix-platform/reel/blob/v0.3.0/src/reel/serve/http.py#L139-L142)).
  In `demo-reel`, Reel publishes no port, so only Mosaic reaches it
  ([compose file](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/docker-compose.yml#L52-L54)).

## How to try it

- [demo-reel](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/README.md):
  the populated demo plus Reel and the chat panel. It needs model credentials: an AWS profile for
  the default model, or `REEL_MODEL` with `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`
  ([README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/README.md?plain=1#L103-L112)).
- [ide](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/ide/README.md):
  its `reel-image` and `reel-source` profiles run Reel from its image or from your checkout
  ([compose file](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/ide/docker-compose.yml#L195-L249)).

## Read next

- [How Aperture, Reel and Mosaic work together](../platform/src/developer/aperture-reel-mosaic.md):
  a chat turn, step by step.
- [Chat and query contracts](../platform/src/developer/chat-query-contracts.md): the turn format,
  field by field.
- [Reel's v0.3.0 release notes](https://github.com/datahelix-platform/reel/blob/v0.3.0/CHANGELOG.md?plain=1#L3-L55):
  what changed, and how to upgrade.
