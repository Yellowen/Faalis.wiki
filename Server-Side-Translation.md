Add this gems in your gemfile
```
gem "fast_gettext", :group => :development
gem "ruby_parser", :group => :development
gem 'gettext_i18n_rails'
```


now require this in  Rakefile
`
require 'gettext_i18n_rails/tasks'
`
With this command you can add new language
`rake gettext:add_language[XX]
`
and then should use find and pack strings by this commands :
`
rake gettext:find


rake gettext:pack
`

