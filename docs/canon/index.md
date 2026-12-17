# Canon

*Describes Mosaic v0.16.1, Aperture v0.8.0, Reel v0.3.0 and datahelix v0.7.0; checked 8 Dec 2026.*

Canon finds or builds computed files with CWL workflows. CWL, the Common Workflow Language, is a
standard format for describing analysis pipelines. You ask Canon for a file by its type and
parameters, not by its path
([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/src/canon/api/app.py#L33-L37)).
Canon first looks in Mosaic for a matching record and reuses it. Otherwise it follows a rule that
fetches the file or builds it
([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/src/canon/resolver/planner.py#L176-L214)).

## Status

- Code exists; not actively developed. The package is `datahelix-canon` 0.1.0
  ([package file](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/pyproject.toml#L5-L8)).
  It is not on PyPI, the public index of Python packages; the name `canon` there is an unrelated
  project (checked 8 Dec 2026).
- Its tests run only nightly or on demand
  ([test workflow](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/.github/workflows/tests.yml#L66-L67)).
  Since mid-July 2026 its code has changed only through renames
  ([history](https://github.com/datahelix-platform/datahelix/commits/v0.7.0/canon)).
- How the docs should present Canon is an open question:
  [Canon, Cappella and Bridge while they're parked](https://github.com/datahelix-platform/datahelix/issues/149).

## What it does today

- A command-line tool, `canon`, with the commands `get`, `plan`, `rules` and `status`
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/src/canon/cli/main.py#L20-L24)).
  It runs CWL workflows with cwltool, and stores files on local disk, over HTTP or in S3
  ([entry points](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/pyproject.toml#L52-L59)).
- An HTTP API with a `/resolve` endpoint
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/src/canon/api/app.py#L86-L93)),
  and rules you can add while it runs, kept in memory
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/src/canon/rules/dynamic_store.py#L1-L5)).
- `/resolve` and the Python function `canon.resolve()` import two names that Canon's code doesn't
  define, `HippoHttpClient` and `load_rules`
  ([endpoint](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/src/canon/api/app.py#L57-L69),
  [function](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/src/canon/__init__.py#L29-L41)).
  The client module defines only `MosaicQueryClient`
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/src/canon/resolver/hippo_client.py#L26-L40)),
  which the command-line tool uses
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/src/canon/cli/commands/get.py#L56)).
  So both should fail when called (not verified: found by reading the code; one call to `/resolve`
  on a running Canon would settle it).

## How it fits with the other parts

- Canon reads and writes [Mosaic](../mosaic/index.md) records through Mosaic's REST API. Its
  update call sends `PUT /entities/{id}`
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/canon/src/canon/resolver/hippo_client.py#L193-L200)),
  but Mosaic v0.16.1 serves `PUT /entities/{type}/{id}`
  ([Mosaic's code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/serve/routers/entity.py#L13),
  [route](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/serve/routers/entity.py#L171)).
  (Not verified: whether updates fail against Mosaic v0.16.1; a run against it would show.)
- [Cappella](../cappella/index.md) has a client for `/resolve` and `canon.resolve()`, but nothing
  in Cappella uses it yet
  ([Cappella's client](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/canon/client.py#L39-L52),
  [the only place that takes one](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/cappella/src/cappella/resolver/collection.py#L28-L33)).
- None of the four [recipes](https://github.com/datahelix-platform/datahelix/tree/v0.7.0/deploy/recipes)
  runs Canon.

## How to try it

From source, as the nightly test job does
([test workflow](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/.github/workflows/tests.yml#L81-L87)):

```bash
cd canon
uv pip install --system -e ".[dev]"
pytest -v
```

Leave out `--system` to install into your own virtual environment.

## Read next

- [Canon's code at v0.7.0](https://github.com/datahelix-platform/datahelix/tree/v0.7.0/canon/src/canon).
- [Cappella](../cappella/index.md), also not actively developed, and [Bridge](../bridge/index.md),
  not built.
- [The platform overview](../platform/src/overview.md): where Canon sits among the six parts.
