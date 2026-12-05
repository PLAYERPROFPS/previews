# Workflows

- `build-pages.yml` — manual only. Rebuilds the preview pages from a host that still has their `img/` folders, inlining both photos as base64 data URIs. It skips itself when the pages already exist, because they are already committed here and are self-contained.

The pages need no build step to be served: GitHub Pages publishes `main` / root directly. Each `<slug>/index.html` is a single self-contained file with both photos inlined, so the repo holds text only.
