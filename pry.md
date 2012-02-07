### Useful functions for pry console

Put it on `~/.pryrc`

**Preview html from string into default browser**

```ruby
def preview_html(content)
  file = Tempfile.new([nil, '.html'])
  file.write(content)
  file.flush
  system "open #{file.path}"
end
```