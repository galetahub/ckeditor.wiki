Note: PaperClip requires ImageMagic. Consult PaperClip page for installation details.

## ActiveRecord + Paperclip
In your Gemfile:
```ruby
  gem "ckeditor"
  gem "paperclip"
```

Run ckeditor install generator for download the last [ckeditor version](http://ckeditor.com/download/releases):
```ruby
  rails generate ckeditor:install
```

Your can install specific version of ckeditor:

```ruby
  rails generate ckeditor:install --version=3.6.1
```

Generate models for filebrowser:
```ruby
  rails generate ckeditor:models --orm=active_record
```

Include "app/models/ckeditor" folder for autoload:
``` ruby
  config.autoload_paths += %W(#{config.root}/app/models/ckeditor)
```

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
  rails generate ckeditor:models --orm=mongoid
```

Include "app/models/ckeditor" folder for autoload:
``` ruby
  config.autoload_paths += %W(#{config.root}/app/models/ckeditor)
```