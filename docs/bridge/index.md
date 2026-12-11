# Bridge

*Describes Mosaic v0.16.1, Aperture v0.8.0, Reel v0.3.0 and datahelix v0.7.0; checked 8 Dec 2026.*

Bridge is a planned gateway for sign-in and access control. A gateway is a single entry point that
checks each request before passing it to the parts behind it. Bridge would decide who may see
which records and fields. It isn't built: no code for it exists yet
([Dockerfile](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/bridge/Dockerfile#L1-L7)).

## Status

- Not built. Its folder holds a placeholder image and the docs for the planned service. Its last
  change was a rename in July 2026
  ([history](https://github.com/datahelix-platform/datahelix/commits/v0.7.0/bridge)).
- The 1.0 roadmap still plans a minimal Bridge, as the only part that enforces access rules
  ([roadmap](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/platform/design/roadmap-1.0.md?plain=1#L6),
  [plan](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/platform/design/roadmap-1.0.md?plain=1#L154)).
- There is no Bridge package. The name `bridge` on PyPI, the public index of Python packages, is
  an unrelated project (checked 8 Dec 2026).
- How the docs should present Bridge is an open question:
  [Canon, Cappella and Bridge while they're parked](https://github.com/datahelix-platform/datahelix/issues/149).

## What it does today

- The placeholder image is nginx, a web server, set up to forward `/mosaic/`, `/canon/` and
  `/cappella/` to those services. It checks no sign-in and no access
  ([config](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/bridge/nginx.conf#L17-L64)).
- Those service names come from a Docker Compose stack, one file that ran several containers
  together, which has been removed from this repository
  ([Makefile](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/Makefile#L73-L77)).
  None of the four [recipes](https://github.com/datahelix-platform/datahelix/tree/v0.7.0/deploy/recipes)
  runs Bridge.
- The Bridge pages in the menu, User Docs and Design Spec, describe the planned service. For
  example, they use `datahelix auth` and `datahelix admin`, but the `datahelix` command has only
  `info` and `doctor` today
  ([code](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/metapackage/src/datahelix/cli.py#L105-L118)).

## How it fits with the other parts

Today, sign-in, where there is any, happens without Bridge:

- [Mosaic](../mosaic/index.md) checks no credentials. It reads who is acting from the
  `X-DataHelix-Actor` header, to record who changed what
  ([middleware](https://github.com/datahelix-platform/mosaic/blob/v0.16.1/src/mosaic/core/middleware.py#L45-L56)).
  [Aperture](../aperture/index.md) never signs anyone in
  ([web README](https://github.com/datahelix-platform/aperture/blob/v0.8.0/web/README.md?plain=1#L76-L79)).
- The `solo` recipe can put a sign-in proxy, oauth2-proxy, in front of both
  ([README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md?plain=1#L42-L47)).
  It passes the signed-in user to Mosaic in that header
  ([README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md?plain=1#L98-L102)).
  Everyone who signs in sees the same data; access by record or by field is left to Bridge
  ([README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md?plain=1#L104-L106)).
- `demo` and `demo-reel` have no sign-in
  ([demo README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo/README.md?plain=1#L15-L19),
  [demo-reel README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/README.md?plain=1#L16-L18)).

## How to try it

There is nothing to run. For sign-in today, set `AUTH_MODE` in the
[solo](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md)
recipe: `none` (the default), `htpasswd` for passwords, or `oidc` for an organization's single
sign-on ([README](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md?plain=1#L42-L57)).

## Read next

- [The solo recipe's sign-in section](https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/solo/README.md?plain=1#L42-L106):
  what each mode gives you, and what it doesn't.
- [Canon](../canon/index.md) and [Cappella](../cappella/index.md), the two services Bridge's
  placeholder routes to.
- [The platform overview](../platform/src/overview.md): where Bridge sits among the six parts.
