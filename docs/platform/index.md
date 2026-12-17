# The DataHelix platform

*Describes Mosaic v0.16.1, Aperture v0.8.0, Reel v0.3.0 and datahelix v0.7.0; checked 8 Dec 2026.*

This section covers what spans the components: how they fit together, how they are released and
tested together, and how to run them. Each component's own pages are under its name in the menu.

## Pages in this section

- [Overview](src/overview.md): what DataHelix is, what a release contains, and where the code
  lives.
- [Architecture](src/architecture.md): the parts, how a request moves between them, and where
  they run.
- [Glossary](src/glossary.md): the terms these pages use.
- **Developer guide:**
  - [How Aperture, Reel and Mosaic work together](src/developer/aperture-reel-mosaic.md): each
    part's role, how the demo setup is wired, and what happens in a chat turn.
  - [Chat and query contracts](src/developer/chat-query-contracts.md): the exact formats the
    parts send each other.

## Running DataHelix

Start from one of the four recipes in
[`deploy/recipes/`](https://github.com/datahelix-platform/datahelix/tree/v0.7.0/deploy/recipes).
A recipe is a ready-made Docker setup with its versions pinned. Each README has the steps.

| Recipe | What it runs | Use it to |
|---|---|---|
| [solo](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md) | Aperture and Mosaic in one container, with optional sign-in | run DataHelix on your own schema and data |
| [demo](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo/README.md) | `solo` with a large synthetic brain bank dataset built in | look around with no setup |
| [demo-reel](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/README.md) | `demo` plus Reel; needs credentials for a language model | try the chat panel |
| [ide](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/ide/README.md) | Aperture, Mosaic and Reel, each from its image or from your source checkout | develop a component |

## The design specification

The menu's Design Spec section holds the platform's design specification. Sections 1–3 describe
an earlier design. For example, section 1 still calls GraphQL "future"
([section 1](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/platform/design/sec1_overview.md?plain=1#L44)),
while Mosaic v0.16.1 serves it
([server code](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/serve/__init__.py#L79-L123)). Whether to delete these sections or
rewrite them is an open question:
[Design sections 1–3](https://github.com/datahelix-platform/datahelix/issues/150).
