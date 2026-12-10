<!-- markdownlint-disable -->

# Hardening Report: yegor256--bibcop-action/0.0.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **yegor256--bibcop-action/0.0.3** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag rather than a SHA digest: `image: 'docker://yegor256/bibcop-action:0.0.3'`. Whoever controls that tag can push new content to it, and every user of the action would run it. Pin it to a digest instead, e.g. `docker://yegor256/bibcop-action@sha256:<digest> # 0.0.3`.

Locations:

- `action.yml:30`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://yegor256/bibcop-action:0.0.3@sha256:65dd1ed06179a2627617a046f125a01afc323a59625bd0578e16ca236fc318cb, keeping the docker:// scheme and the tag inline.

