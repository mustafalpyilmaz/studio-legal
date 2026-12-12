# The build of malpystudio.com. Cloudflare Workers Builds runs bundle install, then bundle exec jekyll build, from these pins.
source "https://rubygems.org"

gem "jekyll", "4.4.1"
gem "kramdown-parser-gfm", "1.1.0"
# Liquid needs bigdecimal, which Ruby 3.4 and later no longer ship by default.
gem "bigdecimal", "~> 3.1"

group :jekyll_plugins do
  gem "jekyll-sitemap", "1.4.0"
  # A page without a layout: line gets the default layout, as GitHub Pages gave it.
  gem "jekyll-default-layout", "0.1.5"
  # A markdown page without front matter is still built, as GitHub Pages did.
  gem "jekyll-optional-front-matter", "0.3.2"
end
