<!-- markdownlint-disable -->

# Hardening Report: yegor256--bibcop-action/0.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **yegor256--bibcop-action/0.1.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action points to an image by a mutable tag, not an immutable SHA256 digest: `image: 'docker://yegor256/bibcop-action:0.1.0'`. Whoever controls the tag can repoint it to a different image. Pin it to a digest, e.g. `docker://yegor256/bibcop-action@sha256:<digest> # 0.1.0`.

Locations:

- `action.yml:11`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image in action.yml to docker://yegor256/bibcop-action:0.1.0@sha256:2beedec71b51940588be2f3b3f6207ad01d678c90a4d368cbc3f8a305b86fc40. The digest came from a registry lookup, and the docker:// scheme and the tag are both kept in place.

