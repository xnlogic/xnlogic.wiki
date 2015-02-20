In previous examples, we defined a relation between students and courses. But, what if we need to maintain _different types of relations_ between students and courses?     
For example, we might want to keep track of all courses that a student is currently enrolled in, as well as courses that a student has completed.

<br />
![Named Relations, diagram 1](img/named_relations1.png)
<br />

### Naming a relation using the `to` attribute

Let's edit the `Student` and `Course` parts in `lib/$XN_APP/parts/xn_ex1.rb`:
```ruby
  module Student
    xn_part

    to_many :Course, to: :enrolled_in
    to_many :Course, to: :completed

  end

  module Course
    xn_part

    from_many :Student, to: :enrolled_in
    from_many :Student, to: :completed

  end
```

There are a number of things to notice here:
 * We specify a relation's name using the `to` attribute.
 * The value of the `to` attribute is a symbol.
 * The value of the `to` attribute of both, the from-relation and to-relation, must match.

OK, so let's create some named relations:
```ruby
jruby-1.7.16 :066 > sam = g.v(Student, name: 'Sam').first
jruby-1.7.16 :067 > johnny = g.v(Student, name: 'Johnny').first
jruby-1.7.16 :068 > graph_theory = g.v(Course, name: 'Graph Theory').first

jruby-1.7.16 :069 > sam.add_enrolled_in(graph_theory)
jruby-1.7.16 :070 > johnny.add_completed(graph_theory)
```

We can now access the `enrolled_in` and `completed` relations of Sam and Johnny:
```ruby
jruby-1.7.16 :071 > sam.enrolled_in
#<V[76] Graph Theory>

jruby-1.7.16 :072 > sam.completed
Total: 0

jruby-1.7.16 :073 > johnny.enrolled_in
Total: 0

jruby-1.7.16 :074 > johnny.completed
#<V[76] Graph Theory>
```

Let's see which students are enrolled in the Graph Theory course:
```ruby
jruby-1.7.16 :075 > graph_theory.enrolled_in
NoMethodError: undefined method `enrolled_in' for #<V[76]>
```

What happened here? Is it possible that the relation has only been defined in one direction?

Well ... a relation's `to` attribute is used for two things:
 1. To match between from-relations and to-relations.      
 2. To name the relation, but only in the "to direction".


### Naming the the `from` direction of a relation

If we want to traverse the relation in the "from direction" as well, we need to let xnlogic know about it, and explicitly specify a name for the traversal method:
```ruby
  module Student
    xn_part

    to_many :Course, to: :enrolled_in
    to_many :Course, to: :completed

  end

  module Course
    xn_part

    from_many :Student, to: :enrolled_in , from: :enrolled
    from_many :Student, to: :completed   , from: :completed

  end
```

Let's reload the code and give it a try:
```ruby
jruby-1.7.16 :078 > graph_theory.enrolled
#<V[73] Sam>

jruby-1.7.16 :079 > graph_theory.completed
#<V[71] Johnny>
```

## Summary

 * We can give relations names.
 * We specify the name of the relation (in the to-direction), using the `to` attribute.
 * The value of the `to` attribute is used to match between to and from relations.
 * We can specify a name for the from-direction of the relation, using the `from` attribute.
