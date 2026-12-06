# baushi.com

Website for the Baushi Royal Foundation, representing the 13 Ushi Chiefdoms of Luapula Province, Zambia.

Live site: [https://baushi.com](https://baushi.com)  
Previous static site: [https://baushi-royal.web.app](https://baushi-royal.web.app/)

![Rebuilt baushi.com homepage](screenshots/after-baushi-com.jpg)

## Background

The previous site was a 424 MB static HTML folder. Posting a news item meant editing HTML by hand and uploading files through the hosting panel. The contact form did not submit anywhere, links shared on WhatsApp and Facebook had no preview cards, and the homepage loaded an uncompressed 58.8 MB video.

I rebuilt it as a custom WordPress theme in PHP, CSS, and vanilla JavaScript without page builders.

## Before and after

| Area | Old static site ([baushi-royal.web.app](https://baushi-royal.web.app/)) | Current site ([baushi.com](https://baushi.com)) |
| :--- | :--- | :--- |
| Theme and media size | 424 MB (duplicate folders and unused media) | 15.6 MB |
| Homepage film | 58.8 MB video loaded upfront | 10.1 MB H.264 (`+faststart`) with poster image and `preload="none"` |
| Publishing | Manual HTML edits | Three custom post types (News, Baushi Magazine, iChabuka Stories) with 13 Chiefdom and Topic taxonomies |
| Link previews | Plain URLs | Permanent article URLs with Open Graph and Twitter Card tags, plus Facebook, WhatsApp, and copy-link buttons |
| Contact form | Static HTML with no backend | Custom `admin-post.php` handler with CSRF nonces, honeypot field, IP rate limiting (5 requests per 15 minutes), and header sanitisation |
| Legacy URLs | Old `.html` links | 35 HTTP 301 redirects mapped to the new WordPress URLs |
| Analytics | None | Independent Analytics running locally inside wp-admin |
| Cover framing | Mixed aspect ratios cutting off edges | Unified 16:9 framing across homepage, mini covers, archive cards, and article headers |

## Visual comparison

Full-width views of the previous static layout next to the rebuilt sections on `baushi.com`.

### Previous static site (homepage hero)

![Previous static homepage](screenshots/before-static-site.jpg)

### Previous static site (mission and vision)

![Previous static mission and vision section](screenshots/before-mission.jpg)

### Rebuilt site (charter and key figures)

![Rebuilt charter cards and stats band on baushi.com](screenshots/after-charter-stats.jpg)

## Dark mode and editorial layout

The site switches between light and dark themes based on local time (dark from 18:30 to 06:00) using a small script in `<head>` before paint so there is no flash on load. Manual theme toggles are stored in `localStorage` until the next 06:00 or 18:30 boundary.

![Latest News and Ceremony Stories in dark mode](screenshots/editorial-dark-desktop.jpg)

## Theme structure

The theme logic is split into modules under `inc/` loaded by `functions.php`:

```text
inc/
├── post-types.php        News, Baushi Magazine, and iChabuka Stories CPTs + Chiefdom/Topic taxonomies
├── meta-boxes.php        Byline, video URL, original Facebook link, and internal photo credit fields
├── template-tags.php     Video embed resolver, homepage bands, lightbox gallery shortcode, related posts
├── social-meta.php       Open Graph and Twitter Card metadata for pages, archives, and articles
├── contact-form.php      Contact & Support form handler (wp_mail, nonce, honeypot, transient rate limit)
├── legacy-redirects.php  35 HTTP 301 redirects from legacy .html routes
└── setup-pages.php       Initial page creation, permalink flush, and version-gated upgrades
```

## Notes from the build

- Video embeds (`inc/template-tags.php`) handle YouTube (`youtube-nocookie.com`), Vimeo, MP4/WebM files, and Facebook links. Mobile Facebook `/share/r/` shortlinks are resolved via cached redirects, falling back to a clickable cover card when Facebook blocks iframe embeds.
- Related posts avoid `ORDER BY RAND()` and query by shared Chiefdom or Topic first. Monthly archive dropdown queries are written to stay compatible with MySQL 8 `ONLY_FULL_GROUP_BY`.
- Donate and Support buttons route directly to `/contact/?topic=support#contact-form` and pre-select the Support & Donations enquiry type.
- Media cleanup removed a 211 MB duplicate image folder, trimmed screenshot borders off ceremony photos, and converted the river-crossing film to 720p H.264 for mobile connections.
- Accessibility fixes added a skip link, `:focus-visible` styles, keyboard navigation in the photo lightbox, reduced-motion handling on the session-scoped preloader, and WCAG AA contrast updates.

## Source code

The theme repository (`brf-theme`) is kept private because it belongs to the Foundation.

## Contact

Chama Shapi  
chamashapi33@gmail.com
