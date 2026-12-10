<!-- markdownlint-disable -->

# Hardening Report: yegor256--bibcop-action/0.0.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **yegor256--bibcop-action/0.0.4** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

1 fix(es) carried forward from the previous harden were not re-applied: the harden agent left the files they point at as upstream has them. They are listed below, and the iteration notes say why.

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a mutable tag where it should use an immutable SHA digest: `image: 'docker://yegor256/bibcop-action:0.0.4'`. Whoever controls that tag can push a different image under it, and every caller of this action would then run the new image. Pin it to the digest instead, e.g. `docker://yegor256/bibcop-action@sha256:<digest> # 0.0.4`.

Locations:

- `action.yml:11`

## Carried Forward, Not Re-applied

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index eaf2f2b..6248140 100644
--- a/action.yml
+++ b/action.yml
@@ -8,7 +8,7 @@ branding:
   color: orange
 runs:
   using: 'docker'
-  image: 'docker://yegor256/bibcop-action:0.0.4'
+  image: 'docker://yegor256/bibcop-action@sha256:c43d73a2701d69a1639004f328a3fb71dbe7be67a9aedb92162667c4dc418b6f' # 0.0.4
 inputs:
   opts:
     description: 'Command-line options for the bibcop tool'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml to the digest returned by lookup_container_digest. The image now reads docker://yegor256/bibcop-action:0.0.4@sha256:c43d73a2701d69a1639004f328a3fb71dbe7be67a9aedb92162667c4dc418b6f. The docker:// scheme is kept, and the tag stays inside the reference instead of in a comment. This re-applies the previous harden's digest pin, and the digest is the same one.

