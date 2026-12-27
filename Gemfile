# frozen_string_literal: true

source "https://rubygems.org"

# The ASD-STAN (the ASD standardization body) flavor lives in the combined `relaton` gem (Relaton::AsdStan).
# No release carries it yet: use git main until the next release does, then
# switch to `gem "relaton", "~> 3.1", ">= 3.1.XX"`.
gem "relaton",
    git: "https://github.com/relaton/relaton.git",
    branch: "main"

# Pubid reads the designations and the index-v2 rows.
gem "pubid", "~> 2.0", ">= 2.0.99"

# relaton-fetch is the producer side: the shared crawler.yml (relaton/support)
# runs `bundle exec relaton-fetch asd-stan` while this Gemfile names the gem.
gem "relaton-fetch", git: "https://github.com/relaton/relaton-fetch.git", branch: "main"

# Pin psych: 5.3.0 breaks the YAML round-trip that check_data.rb depends on
# (key ordering / quoting). Same pin as relaton-data-cen.
gem "psych", "~> 5.2.6"

# check_data.rb prints a line diff on a round-trip mismatch.
gem "diff-lcs", "~> 1.5"

gem "rake", "~> 13.0"

group :test do
  gem "rspec", "~> 3.13"
end
