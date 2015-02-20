xnlogic allows you to get a snapshot of your data at any point in time. 
And it does it efficiently!

 * Built on top of the [Datomic](http://www.datomic.com/) database.
 * Integrates with external big-data stores to support analytics on large-scale systems.


## The History Graph

We can get a reference to the history graph from the application.
```ruby
jruby-1.7.16 :098 > hg = app.history_graph
```

Since the history graph is just like any other Pacer graph, we can query it as usual:
```ruby
jruby-1.7.16 :099 > sam = hg.v(M::Student, name: 'Sam').first
 => #<V[73] Sam> 
```

## The `Pacer::Temporal` extension

In order to view historic data, we will need to extend vertices with the `Pacer::Temporal` extension:
```ruby
jruby-1.7.16 :100 > sam = hg.v(M::Student, Pacer::Temporal, name: 'Sam').first
 => #<V[73] Sam> 
```

`Pacer::Temporal` extends vertices with the following methods:
 * `transaction`
 * `previous_transaction`
 * `next_transaction`
 * `first_transaction`
 
All of these methods return a transaction object (or nil). 
Let's see how we can use these transaction objects to access historic data.


## Accessing historic data

The following queries indicate that the last transaction to affect Sam occurred on Jan 14 2015 at 2:04 pm. We can also see that Sam is currently not enrolled in any courses.

```ruby
jruby-1.7.16 :106 > sam.transaction
 => #<McFly [2015-01-14 14:04:07 -0500] CLIENT_NAME>

jruby-1.7.16 :112 > sam.courses
Total: 0
```

Using `previous_transaction` we can see that, on January 14 2015 at 2:13 pm, Sam was enrolled in the Graph Theory course:
```ruby
jruby-1.7.16 :113 > t = sam.previous_transaction
 => #<McFly [2015-01-14 14:03:09 -0500] CLIENT_NAME> 

jruby-1.7.16 :114 > sam.at_time(t.time).courses
#<V[76] Graph Theory>
Total: 1
```

Notice that the `at_time` method can be applied to a single vertex, as well as a route of vertices:
```ruby
jruby-1.7.16 :130 > hg.v(M::Student, Pacer::Temporal).at_time(t.time)
#<V[71] Johnny>   #<V[73] Sam>      #<V[72] Michelle>
```
