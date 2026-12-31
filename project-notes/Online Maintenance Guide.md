# Maintaining Tamim’s Log Online

## 1. Add a blog post

1. Open the repository: https://github.com/asmtamim/asmtamim.github.io
2. Open the `_posts` folder.
3. Choose **Add file → Create new file**.
4. Name the file using `YYYY-MM-DD-short-title.md`, for example `2027-01-05-a-walk-by-the-river.md`.
5. Add front matter at the top. Replace the sample values with real information:

```yaml
---
layout: single
title: "A Walk by the River"
date: 2027-01-05
excerpt: "A short summary shown in the writing archive."
description: "A concise description suitable for search and social previews."
---
```

6. Add the full story below the closing `---`. Use normal Markdown headings, paragraphs, links, lists, and images.
7. Select **Commit changes**, write a clear commit message, and commit to `main`.
8. Open the repository’s **Actions** tab. Wait for the latest `pages-build-deployment` run to succeed.
9. Visit `/posts/` and open the article. Confirm its date, title, content, image links, and layout.

The post’s date controls its archive date. The filename and `_config.yml` permalink rule determine its URL. Changing a post filename can change its URL, so be deliberate if it has already been shared.

## 2. Add or update a normal page

1. Create or open a root-level Markdown file such as `about.md`.
2. Give it front matter, for example:

```yaml
---
layout: single
title: About
permalink: /about/
excerpt: "A short introduction to Tamim."
---
```

3. Write the page content under the front matter.
4. Commit to `main` and check the Actions build.
5. To add it to the top menu, edit `_data/navigation.yml` and add an item:

```yaml
  - title: "About"
    url: /about/
```

Use the same indentation as the surrounding entries.

## 3. Add a project to the portfolio

Edit `portfolio.md` and add a section with accurate details. A useful format is:

```markdown
### Project title

What it does and who it helps.

**My contribution:** What you personally built or worked on.

**Tools:** Languages, frameworks, or services actually used.

[View the repository](https://github.com/your-account/your-project)
```

Only include a demo link if the demo is public and works. For screenshots, upload the image under `assets/images/`, then reference it with Markdown and provide useful alt text:

```markdown
![A short description of the screenshot](/assets/images/project-screen.png)
```

## 4. Update the homepage

Edit `index.md`. Its front matter controls the splash layout and hero content. The Markdown below it controls the intro and Explore sections. Keep the short intro specific and easy to scan. Check that every homepage link points to a live page.

## 5. Update social sharing metadata

Each post should have a good `title`, `description`, and usually an `excerpt`. A public cover image can improve a Facebook or X card. Store the image in the repository’s `assets/images/` folder, then set the appropriate image metadata in `_config.yml` or that post’s front matter. Use an absolute public URL or a correct site-relative path as the theme expects. Verify the generated card using the target platform’s current preview/debugger; browser appearance alone does not confirm what a social network will cache.

## 6. Understand commits and deployment

A commit is a saved change to the repository. Since this Pages site publishes from `main`, committing a page edit starts the GitHub Pages Actions workflow. The build converts Markdown and layouts into static HTML, CSS, and related assets. A green successful run means GitHub completed its build/deploy steps. If the workflow fails, open the run and read the failing job’s log before making another change.

A successful build can still take a short time to appear in a browser or a social preview cache. Reload the page after deployment. Social networks may keep a cached preview until their cache is refreshed.

## 7. Common issues

- **Page is missing:** Check the file name, front matter, permalink, and latest Actions run.
- **Page has no theme styling:** Check that the front matter has a valid Minimal Mistakes layout and that the build succeeded.
- **Menu link is broken:** Compare the navigation URL with the page’s permalink, including trailing slashes.
- **Post is not in the archive:** Confirm that it is under `_posts/`, has a valid dated filename, and valid front matter.
- **Old share preview remains:** The platform may have cached the old metadata or image. Confirm the live page’s metadata first, then refresh the platform cache.
- **Contact form request:** GitHub Pages is static and has no server-side form handler. Use a public contact link or choose a separate form service if a form is needed.

## 8. Before every change

- Make sure the change is in the intended file and branch.
- Preserve existing writing and URLs unless the user asks for a change.
- Use a clear commit message.
- Check the Actions result and the actual live page.
- Do not publish private information or unverified claims.
