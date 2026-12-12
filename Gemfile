source "https://rubygems.org"

# Build locally with:  bundle install && bundle exec jekyll serve
# The site is built and deployed by .github/workflows/pages.yml.

gem "jekyll", "~> 4.4"

# The minima theme files are kept in this repo (_layouts, _includes, _sass),
# so no theme gem is needed.

group :jekyll_plugins do
  gem "jekyll-feed"
  gem "jekyll-seo-tag"
  gem "jekyll-sitemap"
  gem "jekyll-paginate"
end

# Needed for `jekyll serve` on Ruby 3+
gem "webrick"

# No longer bundled with Ruby 3.4+, still required by Liquid 4
gem "bigdecimal"

# Link checking (used by the CI workflow): bundle exec htmlproofer _site --disable-external
group :test do
  gem "html-proofer", "~> 5.0"
end
