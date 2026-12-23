# JKDWedNite.com maintenance log

Running record of site maintenance. Newest entries first. (Also kept in the claude.ai "JkdWedNite.com" Project as `claude/site-maintenance-log.md`.)

## 2026-12-23

### Podcast
- Added the Tim Tackett Memorial posts: part 1 (2026-12-13, `r6Bmpa7L8-g`, 57min) and part 2 (2026-12-21, `02_2aY1je2Y`, 44min). Thumbnails are in `wp-content/uploads/2026/12/`.
- Skipped the short clips on the channel, as before.

### Build
- Build failed on GitHub Actions after the push: `cannot load such file -- bigdecimal (LoadError)`. Ruby 3.4 no longer ships `bigdecimal` as a default gem, and Liquid 4 needs it. Fixed by adding `gem 'bigdecimal'` to the Gemfile. The repo has no Gemfile.lock, so every CI build resolves the newest gems, and a new release can break the build without any change to the site.

## 2026-09-25/26

### Podcast
- Added blog posts for episodes 2, 4, 5, 7-14 and S2 E1-3. Thumbnails are saved to `wp-content/uploads/YYYY/MM/wng-podcast-*.jpg`.
- `_includes/podcast-media.html` shows a linked episode image and a youtube-nocookie player. Posts set `youtube_id`, `image`, `og_image` and `excerpt` in front matter.
- The front page "Recent News & Events" list builds itself from posts in the `Updates` category. No hard-coding is needed.

### New podcast episode checklist
1. Save the YouTube thumbnail (1280x720) to `wp-content/uploads/YYYY/MM/wng-podcast-<ep>.jpg`.
2. Copy an existing `_posts/*-wng-jkd-podcast-*.md` post and update `title`, `date`, `permalink`, `image`, `og_image`, `youtube_id`, `excerpt`, the description, and the runtime.
3. Keep `categories: [Podcast, Updates]` so the post shows on the front page and in Group News.

### WordPress migration cleanup
- Converted the Markdown that sat inside WP HTML blocks (`<figure>`/`<div>`) to HTML across 31 posts/pages. Kramdown does not parse Markdown inside block HTML. This fixed the raw `[`, `](url)`, `**`, `###` and tables.
- WP attachment-page links now point to the image files. Text glued after `</figure>` is split into its own paragraph.
- CSS (`assets/css/custom.scss`) covers nested galleries, pullquotes, tables, "Buy Now" groups, video/Spotify embeds, and mobile rules.
- Replaced dead WP embeds with real players: 3 Spotify posts, JKD Trapping, JKD Attack. Restored the lost Back Fist video (`oxeVlBkbkzA`, found via the Wayback Machine).
- Title entities (`&#8211;` etc.) replaced with real characters.
- Restored 5 article PDFs from the Wayback Machine (2016 copies) to `wp-content/uploads/pdf/`, compressed with Ghostscript `/ebook`.
- Link fixes:
  - YouTube `@jkdwednite` -> `@jkdwng` and Facebook `jkdwednite` -> `jkdwng`.
  - `/tag/wng-apparel/` -> `/tags#WNG-Apparel`.
  - VA Bert Poe link -> archived copy.
  - Removed the dead `jkdinstitute.net` link.
- Self Defense Blog and Group News now list posts (Self-Defense / Updates categories).

### Open items
- phlmar.org (Legacy Camp posts) and saekson.com (DM Blue interview) could not be verified.
- Other posts may also have lost SiteOrigin video widgets (Back Fist did). The Wayback Machine check was rate-limited and is incomplete.
- The Gallery page is only a Facebook link.

## Authoring notes
- Markdown inside a block-level HTML tag (`<figure>`, `<div>`, `<section>`) is NOT rendered. Write the inner content as HTML, or keep the Markdown outside the HTML block.
- Don't indent HTML by 4+ spaces in Markdown files. Kramdown treats it as a code block.
- New images go under `wp-content/uploads/YYYY/MM/`.
