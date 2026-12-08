# Portfolio Entries

- Sources: the session that added the six project previews, 2026-12-08
- Updated: 2026-12-08

## Structure

- One file per entry: `_projects/<slug>/<slug>.md`. Front matter: `title`, `order` (list position),
  `status`, `stack` (list), `pitch` (the first sentence becomes the card teaser), `thumb`, optional
  `github`, `live`, `note`, and `gallery` (list of `src`, `width`, `height`, `portrait`, `alt`,
  `caption`).
- Images in `assets/images/projects/<slug>/`. Stills as WebP
  (`magick in.png -resize '1600x>' -quality 82 out.webp`), animations as GIF via ffmpeg
  palettegen/paletteuse. Keep each GIF small; the six entries together are about 6 MB.
- `portrait: true` puts a phone-format shot in a narrow column, capped at 70vh.
- Links in templates go through `| relative_url`.

## Which links are allowed

See the [decision log](owner-decision-log.md). Do not add a link the log does not allow.

## Capture traps

- Never capture real people's data: use seed or throwaway databases and fake demo content, hide
  usernames, development badges and feedback buttons before taking a screenshot.
- Images of minors whose origin is unknown stay out.
- A GIF that jumps between screens reads worse than a still; drop it.

## See Also
- [Owner Decision Log](owner-decision-log.md)
