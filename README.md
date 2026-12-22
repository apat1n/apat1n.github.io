# apat1n.me

Personal site, built by GitHub Pages with Jekyll. No JavaScript and no external fonts.

- `index.html`: home page
- `resume.html`: CV as a web page (prints to one or two pages)
- `_posts/`: published posts, named `YYYY-MM-DD-title.md`
- `_drafts/`: posts that are not on the site yet (but are visible in this public repo)

Preview locally with drafts:

    bundle install
    bundle exec jekyll serve --drafts

To publish a draft, move it to `_posts/` and put the date in front of its name.
