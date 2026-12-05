# Security policy

Thanks for taking the time to look. If you think you have found a security problem, please tell me privately first.

## Reporting a vulnerability

Open this repository's **Security** tab and choose **Report a vulnerability**. That opens a private conversation between you and me; nothing is public until it is sorted out. Please don't open a public issue or pull request for a vulnerability.

A few things that help: what you did, what you expected, what happened instead, and which commit or page you tested. You'll hear back within a few days. This is a one-person project, so a fix may take longer than a reply, but I will keep you posted and credit you if you'd like.

## Supported versions

Only the latest commit on the default branch (what is live or published today) is supported.

## What is in scope

Ultimate Component is a Liquid section that store admins drop into their theme. Its settings come from the theme customizer, so the main risks are on the storefront:

- Cross-site scripting through any customizer field that is output as raw HTML or into an attribute or style.
- Unsafe handling of image, video or link URLs.
- Third-party scripts or styles loaded from a CDN without integrity protection.

`SECURITY_AUDIT.md` in this repository records an earlier review; reports that go beyond it, or show that something it lists is still exploitable, are especially welcome. The component is not actively maintained, so fixes land as time allows.
