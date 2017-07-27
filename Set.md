Set is a plain old set of unique elements. Inserting an already present element will not change the set at all. 
Let's see via example of set
```ruby
set = CollectionUtils::Set.new([1,2,3,4,5,6,2,3,6,4,2])
set.get_values #[1,2,3,4,5,6]
```

you can also define it like this
```ruby
set = CollectionUtils::Set.new()
```
and later **insert** elements in the set using

```ruby
set.insert(1)
```

Remove the element to using **delete**

```ruby
set = CollectionUtils::Set.new()
set.insert(1)
set.insert(2)
set.insert(3)
set.insert(4)
set.delete(2) #set will become [1,3,4]
```
A custom element is added into set based upon the values of all the instance_variables. For example

```ruby
class A
 attr_accessor :value, :size
 
 def initialize(value, size)
  @size = size
  @value = value
 end
end


set = CollectionUtils::Set.new()
set.insert(A.new(1,1))
set.insert(A.new(2,1))
set.insert(A.new(1,2))
set.insert(A.new(3,1))
set.insert(A.new(1,1))
set.get_values # [#<A:0x000000023e6ac8 @size=1, @value=1>,
#<A:0x000000023cf5a8 @size=1, @value=2>, 
#<A:0x000000023d5db8 @size=2, @value=1>, 
#<A:0x000000023dfd90 @size=1, @value=3>]
set.size #4
```

Get a random value from set using **get**
```ruby
set = CollectionUtils::Set.new([1,2,3,4,5,6,2,3,6,4,2])
set.get #3
set.get #3
set.get #5
set.get #4
```

Use **size** and **is_empty?** to check size of set
```ruby
set = CollectionUtils::Set.new([1,2])
set.size #2
set.is_empty? #false
set.delete(1)
set.delete(2)
set.is_empty? #true
```

You can also perform **intersection**, **union** and **difference** on two sets
```ruby
set1 = CollectionUtils::Set.new([1,2,3,4,5,6])
set2 = CollectionUtils::Set.new([3,4,5,6,7,8])
#union
(set1 + set2).get_values #[1,2,3,4,5,6,7,8]
#intersection
(set1 & set2).get_values #[3,4,5,6]
#difference
(set1 - set2).get_values #[1,2]
```