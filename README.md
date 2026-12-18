# abanuelo.github.io

A minimal Jekyll site that GitHub Pages builds on every push to `main`.

## Writing a post

- **In the browser:** open [pagescms.org](https://pagescms.org), sign in with GitHub and choose this repo. You get a post editor with image uploads (config: `.pages.yml`).
- **In GitHub:** press `.` on the repo to open github.dev, then add `_posts/YYYY-MM-DD-slug.md`.
- **Locally:** see `_drafts/example-post.md` for front matter, images, captions and code blocks.

Images go in `assets/img/posts/`.

## Preview locally

```sh
bundle install
bundle exec jekyll serve --drafts   # http://localhost:4000
```
