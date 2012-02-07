### Working with requires and files

Require relative to current file path:
```ruby
require File.expand_path("../../bin", __FILE__)
```

Add path to load path ($LOAD_PATH) so we can require files in a folder:
```ruby
$:.unshift('path/to/files')
```

Get the filename, extension and dirname:
```ruby
File.basename("/home/gumby/work/ruby.rb") #=> "ruby.rb"
File.extname("a/b/d/test.rb")             #=> ".rb"
File.dirname("/home/gumby/work/ruby.rb")  #=> "/home/gumby/work"
```