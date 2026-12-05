# Workflows

- `build-pages.yml` — manual only. Rebuilds the three preview pages from a host that still has their `img/` folders, inlining both photos as base64 data URIs. It skips itself when the pages already exist, because they are already committed in this repo and are self-contained.

The pages themselves need no build step to be served: GitHub Pages publishes `main` / root directly.
