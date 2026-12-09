# Security Audit

- **Last audit:** 2026-12-09 (AI-assisted, Claude, iterative loop)
- **Audited commit:** e6e78be24193b9d614563c5329d7e9dd95a4d09f
- **Result:** clean after 1 pass
- **Method:** see AUDIT-PROMPT.md template (checklist + fix-until-clean loop)

## Findings fixed
| # | Severity | Area | Summary | Fix commit |
|---|----------|------|---------|------------|
| 0 | - | - | No new findings. Re-verified that all issues in SECURITY_AUDIT.md (2026-04-06, fixed in aea0e63) still hold: attribute values escaped, `*_html` settings are `richtext` (Shopify-sanitized), link is a `url` setting, animate.css/lax.js/yall.js pinned with SRI. | - |

## Accepted risks (do not re-raise)
- Settings are admin-only (theme customizer); admin-controlled values like `video_url` are escaped but not scheme-validated (not script-executing in `<source src>`).
- `section.id` is interpolated unescaped into CSS/class names: Shopify-generated, not attacker-controlled.
- Git history: gitleaks flags `accessToken` in the shopify-features JSON of deleted pages docs/index.html (f29adb9) and wamcoffee/index.html (30b01cc). It is a Shopify Storefront access token embedded in a public storefront page (public by design, read-only storefront scope) for a closed store; not a private secret.

## Owner action required
- None.

## History
| Date | Commit | Passes | Result |
|------|--------|--------|--------|
| 2026-12-09 | e6e78be | 1 | clean after 1 pass |
