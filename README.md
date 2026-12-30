# ravi-ramchandran.github.io


Notes:
- This is a user site repository (named `username.github.io`) so GitHub Pages will serve content from the root of the `main` branch.
- The included workflow ensures the site is built and deployed automatically when you push to `main`.

## Writing archive

- The homepage's **Writing & Experiments** section highlights the newsletter and recent experiments.
- `writing/index.md` groups archive entries by topic. LinkedIn remains the published source until full text is added locally.
- Each issue has a Markdown page under `writing/`, using `layout: writing`, a stable `permalink`, an `issue` number, a summary, the original LinkedIn link, experiment links, and related writing.
- To archive an issue, replace its explicit full-text placeholder note with the article, retain the original and experiment links, and update its status on the archive index. Add new entries to the relevant topic section and cross-link related issues.
- Keep subscriber and issue counts in the homepage and archive introduction current when publishing updates.
- Validate locally with `bundle exec jekyll build`; preview with `bundle exec jekyll serve`.

## Updated for artifact action deprecation

The Pages workflow has been updated to avoid using deprecated artifact actions. Specifically, the workflow now uses `actions/upload-pages-artifact@v2` which depends on the newer artifact implementation instead of `actions/upload-artifact@v3`.

See the GitHub changelog for details and migration guidance:
<https://github.blog/changelog/2024-04-16-deprecation-notice-v3-of-the-artifact-actions/>

