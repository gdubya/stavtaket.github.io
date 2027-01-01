# AGENTS.md — stavtaket.no

Static Jekyll site for **Stavtaket Vel og Hytteforening** (Skeikampen, Gausdal), hosted on GitHub Pages at `https://stavtaket.no`.

## Language, Tone & Privacy
- **100% Norwegian (`nb`)** for all user-facing copy, navigation, dates, and metadata.
- Keep the tone friendly, practical, and concise — appropriate for a local mountain cabin association.
- Format dates with `{% include date-nb.html date=... %}` (e.g., `12. juli 2023`).
- **Privacy:** Never invent or publish personal names, phone numbers, or emails unless explicitly provided by the user. Official contact details live in `_config.yml` and board members in `_data/styret.yml`.

## Where Content Belongs
- **News & announcements:** `_posts/YYYY-MM-DD-slug.md` with front matter `title`, `layout: post`, `description`, `tags` (and optional `post-image`). Posts automatically appear in the homepage `#nyheter` section (latest 2), `/blog/`, `search.json`, `feed.xml`, and the footer.
- **Practical cabin info, color codes & reference guides:** `FAQ.md` (URL `/FAQ`). Use `#anchor` IDs on `##` headings and `.swatch-list` / `.swatch-item` / `.swatch-dot` for color swatches.
- **Board members (Styret):** `_data/styret.yml` (fields: `rolle`, `navn`, optional `ansvar`, `epost`).
- **Local activity & hiking tips:** `_data/tips.yml` (URL `/tips`).
- **Weather & ski trails:** `_includes/vaer-loyper.html` (uses Yr's `meteogram.svg` for Skeikampen `2-6692547` plus verified links to Yr, Sporet.no, Skeikampen langrenn, and Fnugg).
- **Site & contact config:** `_config.yml`.

## Design & Technical Constraints
- **Lightweight custom CSS only:** Edit `_sass/main.scss` (imported by `assets/css/style.scss`). Do not add Bulma/Bootstrap CDNs, third-party icon kits, or unused trackers/scripts; use CSS custom properties (`--pine`, `--bg`, `--accent`, etc.) and inline SVGs.
- **Ruby Sass (`sass 3.7.4`) compatibility:** GitHub Pages builds with `jekyll-sass-converter 1.5.2` / `sass 3.7.4`. Avoid Dart-Sass-only syntax (`@use`, `@forward`, `color.scale`, `rgb(r g b / a)`). Use classic `@import` and `rgba(r, g, b, a)`.
- **Preserve URLs & domain config:** Keep `CNAME` (`stavtaket.no`), `/FAQ`, `/blog/` (`permalink: /blog/` in `blog.md`), and `/tips` intact so existing links don't break.
- **Exclude internal docs:** Keep non-site markdown files like `AGENTS.md` and `README.md` listed under `exclude:` in `_config.yml` so Jekyll does not publish them.

## Build, CI & Deployment
- **Local preview (with Ruby 3.3):** `bundle install && bundle exec jekyll serve --future`
- **Local preview (with Docker):** `docker run --rm -p 4000:4000 -v "$PWD:/app" -w /app ruby:3.3 bash -c "bundle install && bundle exec jekyll serve --host 0.0.0.0 --future"`
- **CI:** `.github/workflows/build.yml` runs `bundle exec jekyll build --future` on Ruby `3.3` on pushes and PRs to `master`.
- **Production deploy:** Pushing or merging to `master` automatically triggers GitHub Pages (`pages-build-deployment`) and deploys to `https://stavtaket.no`. Always verify CI passes (and check live pages after deploying to `master`).
