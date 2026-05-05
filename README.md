# Northstar Landing Showcase

Static preview of every landing-page direction we've explored, side by side.
Voting happens via a Google Form (one form, eight options).

## Sites

- **Gallery**: [`/`](./)
- **Designs**: `/<slug>/` for `faces`, `pulse`, `civic`, `continuity`,
  `product`, `ontario`, `os`, `manifesto`.

## Voting

The "Vote" buttons link to a Google Form:

```
REPLACE_WITH_YOUR_GOOGLE_FORM_URL
```

If the URL above is `REPLACE_WITH_YOUR_GOOGLE_FORM_URL`, swap it everywhere
with one find-and-replace before pushing:

```bash
grep -rl REPLACE_WITH_YOUR_GOOGLE_FORM_URL . | \
  xargs sed -i '' "s|REPLACE_WITH_YOUR_GOOGLE_FORM_URL|<your-form-url>|g"
```

(The `''` after `-i` is for macOS sed; drop it on Linux.)

## Hosting

Published to GitHub Pages from the repo root. The `.nojekyll` file is
present so Pages doesn't try to Jekyll-process the templates.

## Source

These designs were generated from the FastAPI app at
`stevebit/northstar-backend`. The build script that produced this
static export lives in that repo at
`scripts/build_static_showcase.py` (closed PR #123).
