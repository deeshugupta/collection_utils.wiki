Queue follows FIFO methodology and provides various methods to access the values. Only the two elements of a queue are accessible, the one which is recently **enqueued** and the one which can be **dequeued**
Using CollectionUtils we can define a queue in this way

```ruby
queue = CollectionUtils::Queue.new([1,2 ,"stack is awesome"])
```

you can also define it like this
```ruby
queue = CollectionUtils::Queue.new()
```
and later **enqueue** elements in the queue using

```ruby
queue.enqueue(1)
```

Remove the element to using **dequeue()**

```ruby
queue = CollectionUtils::Queue.new()
queue.enqueue(1)
queue.enqueue(2)
queue.enqueue(3)
front_element  = queue.dequeue() #front_element will be 1 and queue will be [2,3]
```
See the front element without removing it using **front**

```ruby
queue = CollectionUtils::Queue.new([1,2,3])
front_element  = queue.front() #front_element will be 1 and queue will be [1,2,3]
```
We can also see the recently added element using **rear**
```ruby
queue = CollectionUtils::Queue.new([1,2,3])
rear_element  = queue.rear() #rear_element will be 3 and queue will be [1,2,3]
```
