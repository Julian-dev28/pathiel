# pathiel 0.9.2

Released 2026-12-16. A maintenance release: a patched base image and the
privacy page back online. The full list is in
[CHANGELOG.md](../CHANGELOG.md). pathiel stays free: no builder fee.

## Patched base image

The MCP image (`ghcr.io/julian-dev28/pathiel-mcp`) now builds on the
current `python:3.11-slim` digest, with Debian's latest security updates.
Python and every locked dependency are unchanged, and nothing about orders,
signing or keys changed.

## The privacy page is back

The privacy page on the website answered 404 since 0.9.0. It is published
again, and a release can no longer ship without its website.

## Upgrade

`claude plugin update pathiel@pathiel`. Docker:
`ghcr.io/julian-dev28/pathiel-mcp:0.9.2`.

Not financial advice.
