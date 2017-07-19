Stack follows LIFO methodology and provides various methods to access the values. Only the top element of a stack is accessible. 
Using CollectionUtils we can define a stack in this way

```ruby
stack = CollectionUtils::Stack.new([1,2 ,"stack is awesome"])
```

you can also define it like this
```ruby
stack = CollectionUtils::Stack.new()
```
and later push elements in the stack using

```ruby
stack.push(1)
```

