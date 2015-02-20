Let's start with a fairly simple, textbook-style example.

 * Our data set consists of students and courses.
 * Each student can enroll in multiple courses.

<br />
<br />
![Diagram 1](img/many_to_many.png)
<br />
<br />

Let's see how we define our _Student_ and _Course_ models, as well as a many-to-many relation between students and courses.

### Step 1 - Define the models

Models are defined in `lib/$XN_APP/models.rb`, in the `client_models` hash:
 * Keys are model names (lower_case_underscore_separated).
 * Each key is associated with an array of parts (i.e. TheModuleName of each part).

For example, in a new xnlogic application, `lib/$XN_APP/models.rb` should contain:
```ruby
client_models = {
    user_account:      [PacerModel::Extensions::Permission, PacerModel::Extensions::User],
    group:             [PacerModel::Extensions::Permission, PacerModel::Extensions::Group],
    token:             [PacerModel::Extensions::Token],
    external_record:   [PacerModel::Extensions::ExternalRecord],
    data_source:       [PacerModel::Extensions::DataSource],
    import_record:     [PacerModel::Extensions::ImportRecord],
    import:            [PacerModel::Extensions::Import],

    note:              [Note]
  }
```

Edit `lib/$XN_APP/models.rb` and add the following entries to the `client_models` hash.

```ruby
    student: [Student],
    course: [Course]
```

These entries define two new models, `M::Student` and `M::Course`. Each of these models is made up of a single part.     

Next, we need to actually create the `Student` and `Course` parts.


### Step 2 - Define the parts

xnlogic parts are defined in Ruby files under the `lib/$XN_APP/parts` folder.
 * All source files in the directory will be picked up by xnlogic, regardless of their name.
 * Parts are defined as Ruby modules. 
 * Parts are defined in same namespace as your application name (InCamelCase).

For example, if your application is called `my_first_app`, then every source file in `lib/my_first_app/parts` should look like this:
```ruby
module MyFirstApp
   # Your code goes here ...
end
```

OK, let's create our `Student` and `Course` parts, in a file called `lib/$XN_APP/parts/xn_ex1.rb`.

```ruby
  module Student
    xn_part
  end

  module Course
    xn_part
  end
```

### Step 3 - Test in the IRB

We haven't defined anything useful in our `Student` and `Course` parts, but we should already be able to create and query for these model objects. Let's test it in the IRB.

__TODO:__ Quick-start with the IRB

We'll start by creating a student:
```ruby
jruby-1.7.16 :094 > app.create(M::Student, {name: 'Johnny'})
Pacer::TransactionError: Can't mutate the graph outside a transaction block
```

This is the first thing to note, any operation that mutates the graph, must occur inside a transaction.
Let's try it again:
```ruby
jruby-1.7.16 :095 > graph.transaction do
jruby-1.7.16 :096 >     app.create(M::Student, {name: 'Johnny'})
jruby-1.7.16 :097?>   end
 => #<V[71] Johnny>
```

Good, seems like the student has been created. Next, let's see how we can search for it.

We can filter results by model:
```ruby
jruby-1.7.16 :098 > graph.v(M::Student)
#<V[71] Johnny>
Total: 1
 => #<V-Lucene(model_name:"student") ~ 1> 

jruby-1.7.16 :099 > graph.v(M::Course)
Total: 0
 => #<V-Lucene(model_name:"course") ~ 0>
```

Notice that, in addition to the actual result, the output includes a description of how the query was executed. In the example above, `V-Lucene(model_name:"student")` indicates that the vertex was searched using a Lucene index on the `model_name` property.     
This detailed output is useful for optimizing heavy queries, as well as understanding some of the "magic" that xnlogic performs under the hood.

We can also filter results by part (e.g. Get all vertices that have a `Student` part):

```ruby
jruby-1.7.16 :100 > graph.v(Student)
#<V[71]>
Total: 1
 => #<V-Lucene((model_name:"student")) ~ 1 -> V> 

jruby-1.7.16 :101 > graph.v(Course)
Total: 0
 => #<V-Lucene((model_name:"course")) ~ 0 -> V>
```

If you examine the detailed output, you can deduce how xnlogic performs this search:
 1. It figures out all the models that have a `Student` part.
 2. It filters the vertices based on (the indexed) property `model_name`.

In our simplified example, the [distinction between parts and models](Part-patterns#the-part-is-the-model) is not so clear. It will become clearer as we present examples where models are composed of multiple parts. For now, let's continue with this example, and see how we can define relations between entities in our data.


### Step 4 - Define a Relation

Relations are defined on the part level. In order to define a many-to-many relation between students and courses, we need to edit `lib/$XN_APP/parts/xn_ex1.rb`:
```ruby
  module Student
    xn_part

    to_many :Course
  end

  module Course
    xn_part

    from_many :Student
  end
```

Let's reload our application code in the IRB (__TODO:__ Show the `reload!` command), and create a few students and courses.
```ruby
jruby-1.7.16 :102 > graph.transaction do
jruby-1.7.16 :103 >     app.create(M::Student, {name: 'Michelle'})
jruby-1.7.16 :104?>     app.create(M::Student, {name: 'Sam'})
jruby-1.7.16 :105?>     app.create(M::Course, {name: 'Economics 101'})
jruby-1.7.16 :106?>     app.create(M::Course, {name: 'Advanced Math'})
jruby-1.7.16 :107?>     app.create(M::Course, {name: 'Graph Theory'})
jruby-1.7.16 :108?> end
```

Next, let's find out which courses is Sam enrolled in?
```ruby
jruby-1.7.16 :109 > graph.v(Student, name: 'Sam').courses
Total: 0
```
Or, which students are enrolled in the Graph Theory course?
```ruby
jruby-1.7.16 :110 > graph.v(Course, name: 'Graph Theory').students
Total: 0
```

It is not surprising that, in both cases, the result is empty - We did not associate any students with any courses. That being said, notice that the `courses` and `students` methods were automatically generated by the xnlogic framework, based on the relation we have defined.

Let's see how we can enroll Sam in the Graph Theory course
```ruby
jruby-1.7.16 :111 > sam = graph.v(Student, name: 'Sam').first
jruby-1.7.16 :112 > gt_course = graph.v(Course, name: 'Graph Theory').first
jruby-1.7.16 :113 > sam.add_courses(gt_course)
```

We can create the relation in either direction. For example, let's enroll Johnny in the Graph Theory course as well:
```ruby
jruby-1.7.16 :114 > johnny = graph.v(Student, name: 'Johnny').first
jruby-1.7.16 :115 > gt_course.add_students(johnny)
```

Now, let's query the data again:
```ruby
jruby-1.7.16 :116 > sam.courses
#<V[76] Graph Theory>

jruby-1.7.16 :117 > johnny.courses
#<V[76] Graph Theory>

jruby-1.7.16 :118 > gt_course.students
#<V[73] Sam>    #<V[71] Johnny>
```

### Summary

 * We model our data using _models_ and _parts_.
 * Parts are Ruby modules that contain a `xn_part` statement.
 * Models are defined as an array of parts.
 * We can create model objects, using `app.create(model-class, properties)`.
 * We can query the graph and filter the result by model or part.
 * We define relations between parts, and xnlogic automatically creates convenient methods that allow us to access/modify relations between different model objects.
