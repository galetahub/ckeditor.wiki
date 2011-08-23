## Mongoid + Paperclip

In your Gemfile:

```ruby
  gem "ckeditor"
  gem 'mongoid-paperclip', :require => 'mongoid_paperclip'
```

Run ckeditor install generator for download the last [ckeditor version](http://ckeditor.com/download/releases):

```ruby
  rails generate ckeditor:install
```

Generate models for filebrowser:

```ruby
  rails generate ckeditor:models --orm=mongoid --backend=paperclip
```

Include "app/models/ckeditor" folder for autoload:

``` ruby
  config.autoload_paths += %W(#{config.root}/app/models/ckeditor)
```

## Mongoid + carrierwave
In your Gemfile:

```ruby
  gem "ckeditor"
  gem 'carrierwave-mongoid', :require => 'carrierwave/mongoid'
```

Run ckeditor install generator for download the last [ckeditor version](http://ckeditor.com/download/releases):

```ruby
  rails generate ckeditor:install
```

Generate models for filebrowser:

```ruby
  rails generate ckeditor:models --orm=mongoid --backend=carrierwave
```

Include "app/models/ckeditor" folder for autoload:

``` ruby
  config.autoload_paths += %W(#{config.root}/app/models/ckeditor)
```
