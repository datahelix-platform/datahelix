# Cappella

*Describes Mosaic v0.16.1, Aperture v0.8.0, Reel v0.3.0 and datahelix v0.7.0; checked 8 Dec 2026.*

Cappella is meant to bring data from outside systems into Mosaic. It reads each source through an
adapter: a plug-in that turns one kind of source, such as a CSV file or a SQL database, into
records. It can also check records for problems and start jobs on a schedule. Today nothing it
reads reaches Mosaic, because the final write step is simulated
([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/ingest/pipeline.py#L110-L112)).

## Status

- Code exists; not actively developed. The package is `datahelix-cappella` 0.1.0
  ([package file](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/pyproject.toml#L5-L8)).
  It is not on PyPI, the public index of Python packages (checked 8 Dec 2026).
- Its tests run only nightly or on demand
  ([test workflow](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/.github/workflows/tests.yml#L41-L42)).
  Since mid-July 2026 its code has changed only through renames
  ([history](https://github.com/datahelix-platform/datahelix/commits/v0.7.0/cappella)).
- The 1.0 roadmap still plans one Cappella adapter that brings live data into Mosaic on a schedule
  ([roadmap](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/platform/design/roadmap-1.0.md?plain=1#L159)).
- How the docs should present Cappella is an open question:
  [Canon, Cappella and Bridge while they're parked](https://github.com/datahelix-platform/datahelix/issues/149).

## What it does today

- A command-line tool, `cappella`, with `resolve`, `ingest`, `reconcile`, `status`, `findings`,
  `trigger run` and `trigger list`
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/cli/main.py#L46-L260)),
  and an HTTP API with routes for the same jobs and for webhooks
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/api/app.py#L105-L216)).
- Adapters for CSV, JSON, XML and SQL sources
  ([package file](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/pyproject.toml#L37-L41)).
- Five reconciliation checks. They look for missing, out-of-date or conflicting records, broken
  links between records, and missing files
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/reconciliation/engine.py#L255-L261)).
- Triggers, which start a job on a schedule, by hand, from a webhook, on a named event inside
  Cappella, when Mosaic records change, or after another trigger succeeds
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/triggers/models.py#L46-L54)).
- **None of it acts on Mosaic yet.** The HTTP routes accept jobs but don't run them: `/resolve`
  and `/ingest/{adapter}` mark a job complete at once, and `/reconcile` returns no findings
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/api/app.py#L105-L186)).
  A trigger describes its action but doesn't carry it out
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/triggers/engine.py#L114-L126)).
  The command-line `resolve` and `reconcile` use a stand-in for Mosaic that finds no records and
  saves nothing
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/cli/main.py#L27-L43)).

## How it fits with the other parts

- Its adapters build on [Mosaic](../mosaic/index.md)'s loader class, so Cappella needs Mosaic's
  code ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/adapters/base.py#L4-L17)).
  Mosaic is listed only among its test dependencies, which install it from this repository's
  `mosaic` folder
  ([package file](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/pyproject.toml#L23-L32)).
- It has a client for [Canon](../canon/index.md), but nothing in Cappella creates one yet
  ([client](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/canon/client.py#L39-L52),
  [the only place that takes one](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/resolver/collection.py#L28-L33)).
- None of the four [recipes](https://github.com/datahelix-platform/datahelix/tree/v0.7.0/deploy/recipes)
  runs Cappella.

## How to try it

From source, as the nightly test job does. Clone this repository with `--recurse-submodules`, so
that its `mosaic` folder holds Mosaic's code
([test workflow](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/.github/workflows/tests.yml#L48-L64)):

```bash
cd cappella
uv pip install --system -e ".[test]"
pytest -v
```

Leave out `--system` to install into your own virtual environment.

## Read next

- [Cappella's code at v0.7.0](https://github.com/datahelix-platform/datahelix/tree/v0.7.0/cappella/src/cappella).
- [Canon](../canon/index.md), also not actively developed, and [Bridge](../bridge/index.md), not
  built.
- [The platform overview](../platform/src/overview.md): where Cappella sits among the six parts.
