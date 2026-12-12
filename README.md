# The Cybersecurity Librarian Blog

Source for [The Cybersecurity Librarian](https://cyberlibrarian.ca/). These are my notes on how to write, preview and publish the site. If you're here to read the blog, go to the site.

## How it works

- The site is built with [Jekyll](https://jekyllrb.com/) 4 and the [minima](https://github.com/jekyll/minima) theme.
- The theme files are kept in this repo (`_layouts`, `_includes`, `_sass/minima`, `assets/css/style.scss`), so changes upstream never affect the site. My own customizations are `_layouts/home.html`, `_layouts/post.html`, `_includes/header.html` and `_includes/custom-head.html`.
- Every push to `master` runs `.github/workflows/pages.yml`, which builds the site, checks internal links and images, and deploys to GitHub Pages. Pull requests get the same build and check, but are not deployed.
- The custom domain is set in **Settings → Pages**, and the Pages source is **GitHub Actions**.

## Where things live

| Folder | What goes there |
| --- | --- |
| `_posts/` | Published posts, named `YYYY-MM-DD-title.md` |
| `_drafts/` | Work in progress, named `title.md` (no date). Not published. |
| `_pages/` | Standalone pages (Learning, Detection Engineering Notes, etc.). Set `permalink:` in the front matter. |
| `assets/images/` | Images. Keep them under ~1 MB; large screenshots can be compressed first. |
| `_config.yml` | Site title, menu (`header_pages`), social links (`minima.social_links`) |

## Write a post

1. Create `_drafts/my-post.md`:

   ```yaml
   ---
   title: "My post title"
   categories: [Blog]
   tags: [DFIR, CTI]
   image: assets/images/my-thumbnail.png   # optional thumbnail on the home page
   summary: One or two sentences for the home page.  # optional, otherwise the first paragraph is used
   ---
   ```

2. Preview it (see below) with `--drafts`.
3. To publish, move it to `_posts/` and add the date to the file name, for example `_posts/2026-12-12-my-post.md`. Commit and push to `master`. The site updates in about a minute.

The URL is `/<category>/<year>/<month>/<day>/<file-name>.html`, so a post in `[Blog]` lands under `/blog/...`.

## Preview locally

Needs Ruby (version in `.ruby-version`) and Bundler.

```sh
bundle install
bundle exec jekyll serve --drafts --livereload
```

Then open <http://localhost:4000>. To run the same link check as CI:

```sh
bundle exec jekyll build && bundle exec htmlproofer _site --disable-external --no-enforce-https
```

If editing on GitHub's website instead, open a pull request: the workflow builds it and reports any broken links before you merge.

## Updates

Dependabot opens a pull request once a month when Jekyll, a plugin or a GitHub Action has an update. If its build check is green, merge it. If it fails, the error is in the workflow log.

To update the minima theme files, copy the changed files from [jekyll/minima](https://github.com/jekyll/minima) into the same paths here and compare the result locally. The theme's license is in `LICENSE-minima.txt`.
