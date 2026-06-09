# asylumdx.com

Personal security notes and responsible-disclosure site. Built with
[Jekyll](https://jekyllrb.com/) and hosted on GitHub Pages at
**https://asylumdx.com**.

## Add a disclosure

Create a file in `_posts/` named `YYYY-MM-DD-title.md`. Copy the example post
for the structure. It appears automatically on `/disclosures/`.

## Add a note

Create a file in `_notes/`. It appears automatically on `/notes/`.

## Preview locally (optional)

```bash
bundle install
bundle exec jekyll serve
# open http://localhost:4000
```

## Publish

Just `git push`. GitHub Pages rebuilds the site automatically.

## Custom domain

The `CNAME` file pins the site to `asylumdx.com`. DNS is configured at the
registrar (Namecheap) — see the A/AAAA records pointing at GitHub Pages and the
`www` CNAME.
