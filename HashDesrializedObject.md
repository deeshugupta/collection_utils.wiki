HashDeserializedObject converts a given hash to an object with hash keys as the attributes of the object.

For example

```ruby
hash = {fname: "Deepanshu", lname: "Gupta"}
obj = HashDeserializedObject.new(hash)
obj.fname #Deepanshu
obj.lname #Gupta
``` 

add attributes on the go using **insert** and get corresponding hash using **get_serialized_hash***

```ruby
hash = {fname: "Deepanshu", lname: "Gupta"}
obj = HashDeserializedObject.new(hash)
obj.fname #Deepanshu
obj.lname #Gupta
obj.insert(:address_country, "India")
obj.address_country #India
obj.get_serialized_hash #{fname: "Deepanshu", lname: "Gupta", address_country: "India"}
``` 

Instead of using **insert** you can just assign a new attribute
```ruby
obj.address_city = "Delhi"
obj.get_serialized_hash #{fname: "Deepanshu", lname: "Gupta", address_country: "India", "address_city" => "Delhi"}
```

Delete an attribute using **delete**
```ruby
obj.delete(:adddress_country)
```

Real power of **HashDeserializedObject** lies in handling nested hash. An example of elastic search would explain it clearly
```ruby
obj = HashDeserializedObject.new
obj.query.matchAll #will convert everything to snake_case
obj.get_serialized_hash #{query: {match_all: {}}}
```

Use **to_hash_deserialized_object** to convert Hash object to **HashDeserializedObject** directly
```ruby
obj = {query: {bool: {must: {match: {name: "deepanshu"}}}}}.to_hash_deserialized_object
obj.query.bool.must.match.name #deepanshu
```