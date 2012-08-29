### Contextualize to an object

```ruby
def with(object, &block)
  object.instance_eval(&block)
end
```

Example:

```ruby
a = '1234'

with a do
  with to_i do
    puts self + 1
  end
end
```