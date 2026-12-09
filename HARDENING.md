<!-- markdownlint-disable -->

# Hardening Report: andrewmcodes--standardrb-action/v2.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **andrewmcodes--standardrb-action/v2.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### hardcoded-credentials (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. In action.yml, the env block sets `GITHUB_TOKEN: secrets.GITHUB_TOKEN`. The value `secrets.GITHUB_TOKEN` is a plain literal string — it is NOT a GitHub Actions expression (which would require `${{ secrets.GITHUB_TOKEN }}`). This means the GITHUB_TOKEN environment variable will be set to the literal text "secrets.GITHUB_TOKEN" rather than the actual secret, and the literal value matches the hardcoded-credentials pattern (key contains "token", value is a non-expression alphanumeric string). The correct form is `GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}`

Locations:

- `action.yml:9`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 1817e27..b580696 100644
--- a/action.yml
+++ b/action.yml
@@ -6,7 +6,7 @@ runs:
   using: 'docker'
   image: 'Dockerfile'
 env:
-  GITHUB_TOKEN: secrets.GITHUB_TOKEN
+  GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
 branding:
   icon: 'code'
   color: 'gray-dark'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** hardcoded-credentials, prior-fix

**Notes:**

Re-applied the previous harden's change in action.yml. The env value was the plain text 'secrets.GITHUB_TOKEN'; it is now the expression ${{ secrets.GITHUB_TOKEN }}, the same as the earlier patch. No other files were changed. Possible problem: GitHub ignores a top-level env: block in action.yml metadata, so this change probably has no effect when the action runs. Consumers still need to pass GITHUB_TOKEN through env in their own workflow.

