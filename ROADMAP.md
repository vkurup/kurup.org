# kurup.org roadmap

Started 2026-12-12; decisions from a design review the same day. The site has 320
posts (1998–2026) built with Hugo and the Hugo-Octopress theme, served by GitHub
Pages at kurup.com, with Cloudflare in front of kurup.org.

**Order: 1 → 2 → 3 → 4 → 5** (renumbered from the first draft, which had writing
as #4 and HTML as #2). Automated deploys make every later step cheaper. Link fixes
land before HTML changes, so it's clear which change broke what.

## 1. Deployment: GitHub Actions → GitHub Pages

Decided:
- **Stay on GitHub Pages.** It's free, needs no maintenance, and doesn't depend on do1,
  whose future is open (homelab ROADMAP).
- **Serve straight from the `kurup.org` repo** with `actions/deploy-pages`. Built HTML
  never goes into git. Archive `vkurup.github.io`.
- **Pin Hugo 0.123.7** (the brookfield version, which builds cleanly). Upgrade Hugo in #4.
- Push to `master` deploys. No pull-request build check.

Tasks:
- [x] Verify `kurup.com` as a domain in GitHub account settings first, so nobody
      else can claim it while it's moving.
- [x] Add the workflow (Hugo 0.123.7 pinned, with the theme submodule).
- [x] **Domain move (a session with Vinod around to check it):** remove the
      custom domain from `vkurup.github.io`, add it to `kurup.org`, wait for the
      certificate, turn on HTTPS enforcement. Check kurup.com, www.kurup.com,
      kurup.org and a few old post URLs.
- [x] Remove `deploy.sh`.
- [x] Archive `vkurup.github.io`. Its Pages can't be turned off (it's the user site),
      so it now contains only `index.html`/`404.html` that redirect to the same path on
      kurup.com. Local `public/` and `.git/modules/public` deleted.
- [x] Delete `Dockerfile` (Hugo 0.59, unused), `dist/main.js` (untracked, unused),
      the `[blackfriday]` config block and the old archetype.
- [x] `.gitignore`: `.hugo_build.lock`, `public/`, `resources/_gen/`.
- [x] Rewrite the README: writing → preview (`hugo server`) → `git push`.

Done 2026-12-13: domain moved to the `kurup.org` repo at 03:12 UTC, with about 2 s
between removing and re-adding it. The certificate was approved immediately (the domain was
verified), HTTPS is enforced, and 40 random sitemap URLs returned 200. The `kurup.org` redirect
is now a 301 instead of a 302. The fresh build had dropped one URL; an alias on "Cory
Doctorow Rabbit Hole" keeps it.

Done: disabled the broken 2021 pre-commit hook in the `public/` submodule
(`.git/modules/public/hooks/pre-commit.disabled`), 2026-12-12.

## 2. Make writing easier (Emacs)

Decided:
- **Posts are started from Emacs only.** Pure Elisp in `~/.dotfiles/.emacs.d/init.el`
  (the "Blog (kurup.org)" section). No shell script.
- **No draft flag.** A post goes live when it's pushed, so don't commit unfinished
  posts. Revisit if that ever bites.
- Other ways to write (phone, drafts in `life/`) are for later.

Tasks:
- [x] `C-c b` → `vk/blog-new-post`: ask for the title, choose categories (read from
      existing posts' front matter each time), write
      `content/post/YYYY-MM-DD-slug.markdown` with `date`/`title`/`categories`, open it.
- [x] `vk/blog-copy-review`: copy the current book review to the clipboard as plain
      text ending in "Originally posted at <link>", for pasting into a book site
      (see #5).
- [x] Trim the category list: 26 duplicate, typo and one-off categories merged into
      bigger ones (189 → 163), old category URLs redirect (`content/categories/*/_index.md`).

Done: `vk/blog-set-mastodon` (sets the `mastodon:` front matter from a toot URL),
2026-12-12. Tested on "Mandatory AI Post".

## 3. Broken links and formatting

Decided:
- **Google-hosted images** (`lh*.googleusercontent.com`, about 46 in 7 posts, still
  loading as of 2026-12-12): download them into `static/images/<post-slug>/` and
  rewrite the links. Remove the dead `picasaweb` links that wrap them (Picasa shut
  down in 2016; every one tested returns 404).
- **Dead external links:** switch to the Wayback Machine snapshot closest to the
  post's date. **If there's no snapshot, leave the link as is.**
  - "Dead" means a 404/410 error or a domain that doesn't resolve. Timeouts and
    bot blocks (Amazon, Yahoo) go on a review list and aren't changed automatically.
  - **All `finance.yahoo.com` quote links (101)** get a Wayback snapshot from the
    post's date, even live ones, because live links show today's price.
- **Absolute `http://kurup.org/...` links (88)** become relative links, after
  checking that each target exists.
- **CI:** check internal links on every deploy (offline, fails the deploy). Check
  external links once now, and again only on request.

Tasks:
- [x] Image download script; rewrite links. (46 images, 1.7 MB, 3 posts)
- [x] External link scan → automatic Wayback rewrites + review list
      (`docs/link-review.md`). 887 unique external links: 472 OK, 282 dead, ~130 unclear.
- [x] Yahoo Finance → dated Wayback snapshots (41 of 43 quote URLs; 2 had none).
- [x] Absolute → relative internal links, plus moved old blog URLs remapped.
- [x] Formatting leftovers from the Octopress migration (raw `{% %}`, shortcodes:
      `imgcap` ×55, `gist`, `tweet`, `youtube`; unrendered HTML, code blocks).
- [x] Turn on the internal link check in the deploy workflow
      (`bin/check-internal-links`; known-dead links without snapshots in `.link-check-ignore`).

## 4. Modernize the HTML and make pages load fast

Decided:
- **Keep the Octopress look and take ownership of the theme:** copy
  `parsiya/Hugo-Octopress` (last updated 2019) into the repo, merge in `themes/vinod`,
  and drop the submodule. Modernize in place.
- **Remove Google Analytics** (Universal Analytics, dead since 2023).
- **Keep Cloudflare Web Analytics** (already in `themes/vinod/.../footer.html`;
  cookie-free). After #4, keep or drop it depending on whether it gets used.
  - Its traffic numbers include bots. The Dec 6, 2026 spike (216 visits) was a
    headless-Chrome crawler going through the 2001–2003 archive.
- **Disqus → static archive:** render the 143 real comments (46 posts, 2009–2025;
  31 on "Emacs for Python programming") under their posts as plain HTML, marked
  as archived. **Names and text only, never email addresses.** Leave out spam and
  deleted comments. Match comments to posts by URL path; unmatched ones go on a
  review list. Then remove Disqus. The export is from 2026-12-13, in `~/Downloads`
  (`vkurup-...-all.xml.gz`).
- **Sidebar:** keep GitHub; remove Twitter, Keybase and Stack Overflow; add
  Mastodon `@vkurup@mastodon.social` with `rel="me"`, from one `params.mastodon`
  setting (the account may move to a self-hosted server).
- **Speed:** prune the HTML and what each page loads.

Speed baseline (Cloudflare, Nov 12 – Dec 12, 2026; P75, may include bots):
page load **8.8 s**, First Contentful Paint **3.6 s**, LCP 1.4 s, CLS 0.
HTML weight is small (post 14 KB, home 36 KB).

Tasks:
- [x] ~~Cloudflare API token for before/after numbers~~: skipped; Lighthouse is enough.
- [x] Lighthouse baseline (mobile and desktop) on the home page and a post.
- [x] Copy the theme into the repo; fix deprecation warnings; upgrade Hugo to
      the current version and update the pin in the workflow.
- [x] Remove Google Analytics.
- [x] Archive Disqus comments, then remove Disqus.
- [x] Fonts: self-host or drop Google Fonts (Quattrocento ×2, render-blocking);
      delete unused `static/fonts` (1.5 MB PT Sans, probably unused).
- [x] Replace the Fork Awesome icon font (32 KB CSS + webfont, ~5 icons) with inline SVG.
- [x] Remove unused CSS (107 selectors; theme CSS 40 → 31 KB, 8.1 → 6.7 KB gzipped).
- [x] Sidebar/social changes above. Pinboard widget kept for now.
- [x] Review the subtitle ("Hospitalist/programmer in search of the meaning of life"): kept.
- [x] Open Graph and Twitter card tags (link previews on Mastodon).
- [x] RSS: full content, correct links, `<link rel="alternate">` in `<head>`.
- [x] Mobile layout and accessibility check.
- [x] Shrink the 14 oversized photos (34.6 MB → 4.1 MB, GPS stripped); originals
      removed from git history (master force-pushed 2026-12-13).
- [x] Guard against new big files: `bin/check-file-sizes` (images > 500 KB, other
      files > 5 MB, JPEGs with GPS) runs as a pre-commit hook and in CI;
      `bin/shrink-images` fixes photos.
- [x] Lighthouse after the changes (local, mobile):
      home perf 95 → 97, a11y 73 → 95, weight 28 MB → 640 KB;
      post perf 93 → 97, a11y 76 → 100, best practices 79 → 96, 1.2 MB → 270 KB.
- [x] Block AI training crawlers: `static/robots.txt` (a request, not enforced).
      Cloudflare's "Block AI bots" would need kurup.com proxied, which it isn't.
- [x] Decide: keep Cloudflare Web Analytics? Yes (2026-12-13).

## 5. Syndication

Decided:
- **Mastodon, by hand:** after a post is live, toot about it in your own words,
  then `M-x vk/blog-set-mastodon` with the toot URL. The post footer shows "Discuss
  this post on Mastodon" (`themes/kurup/layouts/partials/post_footer.html`). This
  replaces comments.
- **Book reviews:** paste them by hand using `vk/blog-copy-review` (#2). New
  reviews only, no backfill. **Which site is undecided:**
  - Goodreads: biggest community, and the Chrome Library Extension gives
    one-click library holds there (check whether it supports the others).
  - StoryGraph: better recommendations and stats, independent, no API.
  - BookWyrm: fediverse, could be self-hosted next to Mastodon. Decide together
    with the self-hosted Mastodon question.
- **Nothing else for now.** RSS covers feed readers.

Done: Mastodon footer link + helper, first used on "Mandatory AI Post"
(2026-12-12).

## Later / maybe

- **Email newsletter from RSS** (e.g. Buttondown) for family and friends. Start
  it only once posting is regular.
- Bluesky, using the same by-hand pattern as Mastodon, if it's ever used.
- Writing from the phone, or from drafts in `life/`.
- A self-hosted Mastodon (and BookWyrm?) server: a separate exploration.
