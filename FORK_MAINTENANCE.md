# Fork maintenance notes

This repository is a personal fork of [iptv-org/iptv](https://github.com/iptv-org/iptv).
The upstream project remains the source of truth for channel metadata, stream contribution
rules, playlist generation, and project tooling.

## Maintenance approach

- Keep upstream playlist data and generated playlist indexes intact unless a reviewed
  upstream change or a verified local correction requires an update.
- Prefer small, reviewable changes over bulk edits to generated files.
- Run the existing validation commands before publishing changes:
  `npm run playlist:lint`, `npm run playlist:validate -- --log-level=error`,
  and `npm test`.
- Treat stream availability as time- and region-dependent. A successful syntax check
  does not prove that every external stream is playable.
- Do not commit provider credentials, subscription details, private endpoints, or
  access tokens.

## Useful maintenance links

- [Upstream repository](https://github.com/iptv-org/iptv)
- [Upstream releases and changes](https://github.com/iptv-org/iptv/commits/master/)
- [Playlist catalogue](./PLAYLISTS.md)
- [Contributing guide](./CONTRIBUTING.md)
- [Workflow documentation](./docs/workflows.md)

## Scope

This fork's documentation and maintenance checks do not imply that it independently
hosts, owns, or verifies third-party broadcasts. Respect channel-owner rights, local
law, geographic restrictions, and the terms of the relevant stream providers.
