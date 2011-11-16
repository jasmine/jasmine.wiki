# Using Jasmine in a Rails Project

## For Rails 2 Projects

Install the Jasmine gem, add example specs to your project, and run them:

```sh
$ gem install jasmine
$ script/generate jasmine
$ rake spec
```

## For Rails 3 Projects

Add Jasmine to your Gemfile:

```ruby
gem "jasmine"
```

Then update your gems, add example specs to your project, and run them:
```sh
$ bundle install
$ bundle exec jasmine init
```

Better Rails 3/RSpec 2 support is on master, but has not yet been released.

Find out more at [[Using the Jasmine Gem]] (TODO) or https://github.com/pivotal/jasmine-gem