# Tamim’s Log Site Project Brief

## Purpose

This is the handoff brief for the Codex project that maintains Tamim’s personal website and writing portfolio. The site is hosted free on GitHub Pages at https://asmtamim.github.io/ and is edited online through GitHub. Keep it low-maintenance, public, readable, and easy to grow with writing and selected work.

## Current site

- Site: https://asmtamim.github.io/
- Repository: https://github.com/asmtamim/asmtamim.github.io
- Owner: `asmtamim`
- Hosting: GitHub Pages, published from the `main` branch
- Generator: Jekyll
- Theme: Minimal Mistakes remote theme, pinned to `4.28.1`
- Theme skin: `air`
- Workflow: GitHub Actions workflow named `pages-build-deployment`
- Editing preference: work entirely online in GitHub’s web editor; do not assume a local checkout or desktop workflow

## Site structure and current content

| File or folder | Purpose |
| --- | --- |
| `_config.yml` | Site identity, Jekyll theme, plugins, author, URL, permalink rules, and social metadata defaults |
| `index.md` | Landing page using the theme’s `splash` layout, with intro and calls to Writing and Portfolio |
| `_data/navigation.yml` | Main navigation: Home, Posts, Portfolio, Contact |
| `posts.md` | Writing archive at `/posts/`, using the theme’s `posts` layout |
| `portfolio.md` | Portfolio at `/portfolio/`, listing Simple POS CRUD and Employee Management projects |
| `contact.md` | Contact page at `/contact/`, linking to LinkedIn |
| `_posts/` | Published Markdown blog entries using Jekyll’s dated filename convention |
| `assets/` | Uploaded assets, including site imagery used by the homepage and social cards |
| `README.md` | Repository overview, page links, content conventions, and maintenance notes |

The initial post is “A New Beginning.” Its file is `_posts/2026-12-31-pilot.md`; it currently has a date of `2026-12-31`. Confirm this date before relying on it as a real publication date. The site’s permalink rule makes post URLs date-based and based on the post filename slug.

## Implementation summary

The site was already a Jekyll/GitHub Pages project. Its configuration was moved to the Minimal Mistakes remote theme, which means the theme source is fetched when Jekyll builds instead of being copied into this repository. The content pages use theme layouts selected in YAML front matter. The home page is a splash landing page, ordinary pages use `single`, and the archive uses `posts`.

The configured plugins are `jekyll-include-cache`, `jekyll-feed`, and `jekyll-seo-tag`. They support theme includes, RSS generation, and SEO/social metadata. The site was updated and checked in the browser. GitHub Actions showed a successful Pages deployment. The site remains static: visitors do not need accounts, and GitHub Pages does not provide a backend contact form by itself.

## Important user preferences

- The user is comfortable with Git, Markdown, and configuration but wants a clean, low-maintenance setup.
- Do all routine edits online when practical. Give direct GitHub file links and clear web-editor steps if the user wants to make an edit themselves.
- The site is both a blog for diverse long-form writing and a growing professional portfolio.
- Keep complete article content publicly readable immediately, with no login gates, popups, or paywalls.
- Keep social link metadata and share cards in mind. Post title and description are set per post. A default share image was recently added; verify its actual path and rendered metadata when changing it.
- The user liked a friend’s polished single-page portfolio and may want more visual refinement over time, but prefers to grow this site continuously rather than make every possible change at once.

## Review notes and next improvements

The current site is clean and navigable. The homepage has an intro and portrait. The portfolio links to two projects and the contact page links to LinkedIn. Good next improvements:

1. Replace generic project summaries with accurate details: goal, contribution, stack, and a working demo or repository link.
2. Add project screenshots with descriptive alt text.
3. Make the homepage intro more specific about Tamim’s focus and the kind of work or writing visitors will find.
4. Confirm the first post’s date. Change it if December 31, 2026 is not the intended publication date.
5. Verify social cards with a current Facebook/X preview tool after setting a usable public image URL. Some networks cache previews; changing the page may not immediately refresh their cache.
6. Consider a dedicated About page, skills or experience section, and a CV link only when the user is ready and the information is provided.
7. Optionally improve the GitHub repository’s About description and website field so the repository itself points visitors to the live site.

Do not invent professional history, skills, project outcomes, or contact details. Ask for the user’s real information or use content already present in their public profiles/repositories.

## Operational mental model

```text
Markdown + YAML in the GitHub repository
        → commit to main
        → GitHub Actions runs the Pages build
        → Jekyll applies Minimal Mistakes layouts and plugins
        → GitHub Pages publishes the generated static site
```

The repository is the source. The browser-visible site is the generated output. If a page looks wrong, first inspect the source file and its front matter, then check the latest Actions run, then reload the published page.

## Guardrails for future work

- Preserve the username repository name `asmtamim.github.io` and the `main` publishing branch unless the user asks to migrate.
- Keep theme version pinned unless intentionally upgrading; check Minimal Mistakes upgrade notes before doing so.
- Keep each page’s permalink stable when editing content.
- Never replace a post’s body with placeholder or invented writing. Preserve the user’s text unless they request editing.
- Before suggesting a new plugin or generator, check whether it works with this repository’s GitHub Pages build path.
- Do not claim social previews were validated unless tested with the target platform’s preview/debug tool.
