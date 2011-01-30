# Using Jasmine in a Ruby Web Project

(For Rails projects, see [[A Rails Project]])

If you are working on a Ruby web project, or any other web project where Ruby is welcome and available, the Jasmine Ruby gem provides a small server and a configuration scheme so that your source and spec files are loaded automatically.

```sh
$ gem install jasmine
$ jasmine init
$ rake jasmine:ci
```
If your Ruby project is using [Bundler](http://gembundler.com), feel free to add

```ruby
gem 'jasmine'
```
to your `Gemfile`.

Find out more at [[Using the Jasmine Gem]]