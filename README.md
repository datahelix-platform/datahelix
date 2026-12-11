# DataHelix

[![Documentation](https://img.shields.io/badge/docs-GitHub%20Pages-blue)](https://datahelix-platform.github.io/datahelix/)

**Documentation site:** https://datahelix-platform.github.io/datahelix/

*Describes Mosaic v0.16.1, Aperture v0.8.0, Reel v0.3.0 and datahelix v0.7.0; checked 8 Dec 2026.*

DataHelix is open-source software for research data. You describe the kinds of records you keep in
a LinkML schema. Mosaic stores records of those kinds and serves them to programs. Aperture is the
web app for exploring them, with a query builder and a chat panel. Reel plans queries from plain
English for that chat panel.

This repository is the platform's home. It holds:

- the documentation site and the platform docs (`docs/`, `platform/`);
- the deployment recipes (`deploy/recipes/`);
- certification: the composition lock and the tests that check Mosaic and Aperture together
  (`certification/`);
- tests that span components (`tests/`);
- Canon, Cappella and Bridge, which live here (`canon/`, `cappella/`, `bridge/`);
- Mosaic, Aperture and Reel, as git submodules (`mosaic/`, `aperture/`, `reel/`). Clone with
  `git clone --recurse-submodules`, or run `git submodule update --init` after a plain clone.

## Components

| Component | What it does | Where it lives | Status |
|---|---|---|---|
| **Mosaic** | Stores records described by a LinkML schema, and serves them over REST, GraphQL and MCP | [datahelix-platform/mosaic](https://github.com/datahelix-platform/mosaic), submodule `mosaic/` | v0.16.1, certified with Aperture |
| **Aperture** | The web app: query builder, results table, record pages and chat panel | [datahelix-platform/aperture](https://github.com/datahelix-platform/aperture), submodule `aperture/` | v0.8.0, certified with Mosaic |
| **Reel** | Plans a query from a plain-English request, for Aperture's chat panel | [datahelix-platform/reel](https://github.com/datahelix-platform/reel), submodule `reel/` | v0.3.0, not certified |
| **Canon** | Finds or builds computed files with CWL workflows | in this repo, `canon/` | not actively developed |
| **Cappella** | Meant to bring data from outside systems into Mosaic; the final write isn't built | in this repo, `cappella/` | not actively developed |
| **Bridge** | A planned gateway for sign-in and access control | in this repo, `bridge/` | not built |

The [overview](platform/overview.md) explains each status, with sources.

## Releases

A platform release is a `vX.Y.Z` tag on this repo; v0.7.0 is the first. Each carries the
certified pair of Mosaic and Aperture recorded in
[`certification/composition.lock.json`](certification/composition.lock.json). See
[RELEASING.md](RELEASING.md) for how a release is cut, and
[`certification/`](certification/README.md) for how a pair is certified. Reel is pinned outside
the lock; whether it should join is an open question:
[Should Reel be certified with Mosaic and Aperture?](https://github.com/datahelix-platform/datahelix/issues/146)

## Running it

Each recipe runs DataHelix in Docker, with its versions pinned:

- [solo](deploy/recipes/solo/README.md): Aperture and Mosaic for your own schema and data.
- [demo](deploy/recipes/demo/README.md): Aperture and Mosaic with a large synthetic brain bank
  dataset built in.
- [demo-reel](deploy/recipes/demo-reel/README.md): `demo` plus Reel, so the chat panel works. It
  needs credentials for a language model.
- [ide](deploy/recipes/ide/README.md): a development setup that runs each part from its image or
  from your source checkout.

None of the platform's packages is on PyPI.

## Documentation

- [Overview](platform/overview.md): what DataHelix is, what a release contains, and where the code
  lives.
- [Architecture](platform/architecture.md): how the parts connect, and where they run.
- [Glossary](platform/glossary.md)
- [How Aperture, Reel and Mosaic work together](platform/developer/aperture-reel-mosaic.md): the
  developer guide to the chat path.

## Repository structure

Canon and Cappella use this layout. Bridge has `design/` and `docs/`, but no code yet.

```
<component>/
├── design/     # Engineering specification, for developers of the component
│   └── INDEX.md
├── docs/       # User documentation
└── src/        # Source code
```

## License

MIT. See [LICENSE](LICENSE).

## Acknowledgments

DataHelix is developed by Adam Labadorf with the National Center for PTSD Brain Bank, U.S.
Department of Veterans Affairs.
