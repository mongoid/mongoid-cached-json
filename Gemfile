source 'https://rubygems.org'

gemspec

version = ENV['MONGOID_VERSION'] || '9'
gem 'bigdecimal' if RUBY_VERSION >= '3.4'
gem 'logger' if RUBY_VERSION >= '3.4'
gem 'mongoid', version =~ /\A\d+\z/ ? "~> #{version}.0" : version

group :development do
  if RUBY_VERSION >= '2.7'
    gem 'danger'
    gem 'danger-changelog', require: false
    gem 'danger-pr-comment', require: false
  end
  if RUBY_VERSION >= '3.3'
    gem 'dalli', '~> 5.0'
  elsif RUBY_VERSION >= '3.0'
    gem 'dalli', '~> 3.0'
  else
    gem 'dalli', '~> 2.6'
  end
  gem 'rake'
  gem 'rdoc', RUBY_VERSION >= '3.0' ? '>= 6' : '~> 4.2'
  gem 'yard', '~> 0.6'
end

group :test do
  gem 'mongoid-compatibility'
  gem 'rspec', '~> 3.1'
  gem 'simplecov', RUBY_VERSION >= '3.3' ? '~> 1.3' : '~> 0.22' if ENV['COVERAGE'] == 'true'
end

group :development, :test do
  if RUBY_ENGINE == 'ruby' && Gem::Version.new(RUBY_VERSION) >= Gem::Version.new('3.3')
    gem 'commonmarker', '~> 2.10', require: false
    gem 'rubocop', '~> 1.92'
    gem 'rubocop-md', '~> 3.0', require: false
    gem 'rubocop-prose', '~> 0.2', require: false
    gem 'rubocop-rake', '~> 0.7', require: false
    gem 'rubocop-spellcheck', '~> 0.2', require: false
    gem 'rubocop-yaml', '~> 0.1.0', require: false
    gem 'ruby-gem-release', '0.12.0', require: false
  end
end
