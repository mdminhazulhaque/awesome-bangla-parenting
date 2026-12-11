# Awesome Bangla Parenting

Single-page Jekyll site listing Bangla parenting resources.
Live at https://parenting.mdminhazulhaque.io/, published by GitHub Pages from `gh-pages` (the default and only branch). A push to `gh-pages` is a deploy.

## Files

- `_data/parenting.json`: all content, as `{ "Category": { "Name": "URL" } }`
- `_layouts/default.html`: the whole page, including meta tags and the Masonry setup
- `assets/css/style.css`: all styles
- `og-banner.png`: 1200x630 share image. If the size changes, update the `og:image` tags too.

## Local build

The default macOS `ruby` (2.6) is too old. Use Homebrew's:

```bash
export PATH=/opt/homebrew/opt/ruby/bin:$PATH
bundle install
make serve   # http://127.0.0.1:4000
```

## Resource names

- Prefer Bangla, ideally the page's actual `og:title`.
- Never translate or transliterate a name yourself. If the source publishes no Bangla name, keep the English one.
- Write two-part names as `Name | Detail`. The layout shows the detail on a smaller second line. It also splits on ` - `, ` :: ` and ` • `, and drops anything after a second separator.
- Keep each category sorted by name, case-insensitively (English first, then Bangla).
- Use `www.facebook.com`, not `web.facebook.com`.

## Categories

Icons are matched by category name in `_layouts/default.html`. Colours are assigned by position in `style.css` (`.grid-item:nth-child(n)`, where the first category is `n = 2`). Adding or reordering categories means updating both.

## Checking links

- `ruby check_links.rb` edits `_data/parenting.json`: it deletes entries that return 404, time out or fail to connect. Review the diff before committing.
- Facebook returns 400 to simple requests, and private groups redirect to login. Neither means the link is dead.
- Retry 5xx errors before removing a link.

## Commits

Do not add Claude as an author or co-author, or mention it in commit messages.
