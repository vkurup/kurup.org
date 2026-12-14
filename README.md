# kurup.com

Source for my website at [https://kurup.com/](https://kurup.com/), built with
[Hugo](https://gohugo.io/) and the [Hugo-Octopress](https://themes.gohugo.io/hugo-octopress/)
theme (it used to be an Octopress site). Plans are in [ROADMAP.md](ROADMAP.md).

## Writing a post

1. In Emacs, create `content/post/YYYY-MM-DD-slug.markdown` with front matter like:

   ```yaml
   ---
   date: 2026-12-12T14:12:00
   title: Mandatory AI Post
   categories:
   - blog
   ---
   ```

2. Preview at http://localhost:1313: `hugo server`
   Photos go in `static/images/`. Run `bin/shrink-images FILE` on them first
   (1600 px max, metadata and GPS removed).
3. Publish: commit and `git push`. Pushing to `master` builds and deploys the site
   (`.github/workflows/pages.yml`, Hugo version pinned there). Anything pushed goes live,
   so don't commit unfinished posts.
4. Optional: toot about it, then `M-x vk/blog-set-mastodon` with the toot URL and push
   again. The post footer then links to the Mastodon discussion.

## Setup on a new machine

    git config core.hooksPath .githooks

This turns on the pre-commit hook, which refuses images over 500 KB, other files over
5 MB, and photos with GPS data (`bin/check-file-sizes`; the deploy runs the same check).
Once a big file is committed it stays in git history, so the hook is the real guard.

## Hosting

- GitHub Pages serves this repo at `kurup.com` (custom domain set in the repo's Pages
  settings and `static/CNAME`; the domain is verified on the vkurup account).
- DNS for kurup.com is on Cloudflare, pointing straight at GitHub (not proxied);
  `www.kurup.com` is a CNAME to `vkurup.github.io`.
- `kurup.org` and `www.kurup.org` are proxied by Cloudflare, and a redirect rule sends
  them to the same path on kurup.com (301).
