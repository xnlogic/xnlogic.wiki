xnlogic supports all four types of relations: One-to-one, one-to-many, many-to-one and many-to-many. For example:

| From | Part | To   | Part  |  |
|:----:|:----:|:----:|:-----:|:--------:|
| One  | `Student`  | One  | `StudentAccount`   | <img width="100%" src="img/one_to_one.png" /> |
| One  | `Student`  | Many | `LibraryBookLoan`s | <img width="100%" src="img/one_to_many.png" /> |
| Many | `Student`s | One  | `Faculty`          | <img width="100%" src="img/many_to_one.png" /> |
| Many | `Student`s | Many | `Course`s          | <img width="100%" src="img/many_to_many.png" /> |

Let's see how we define, and use, these relations in xnlogic.

### Step 1 - Define the models

In `lib/$XN_APP/models.rb`, make sure that the `client_models` hash contains the following entries:

```ruby
    student: [Student],
    course: [Course],
    faculty: [Faculty],
    student_account: [StudentAccount],
    library_book_loan: [LibraryBookLoan]
```

### Step 2 - Define the parts

In `lib/$XN_APP/parts/xn_ex1.rb`, define the following parts:

```ruby
  module Student
    xn_part
    
    to_one :StudentAccount   # 1-to-1
    to_many :LibraryBookLoan # 1-to-many
    to_one :Faculty          # many-to-1
    to_many :Course          # many-to-many
  end

  module StudentAccount
  	xn_part
  	from_one :Student
  end

  module LibraryBookLoan
  	xn_part
  	from_one :Student
  end

  module Faculty
  	xn_part
  	from_many :Student
  end

  module Course
    xn_part
    from_many :Student
  end
```

### Step 3 - Create some data

We already have students and courses created, from the previous example. 
Let's create some more data by pasting the following code in the IRB:

```ruby
graph.transaction do
  app.create M::Faculty, {name: 'Arts'}
  app.create M::Faculty, {name: 'Engineering'}

  app.create M::StudentAccount, {balance: 0}
  app.create M::StudentAccount, {balance: 0}
  app.create M::StudentAccount, {balance: -2500}

  app.create M::LibraryBookLoan, {title: 'Advanced Data Structures'}
  app.create M::LibraryBookLoan, {title: 'The Metamorphosis'}
  app.create M::LibraryBookLoan, {title: 'War and Peace'}

end
```

### Step 4 - Test in the IRB

Let's start with to-one relations. In this case, xnlogic generates property methods that allow you to create, read, update or delete a relation. For example, a `Student` has a relation to one `StudentAccount`. Therefore, xnlogic makes sure that every vertex, extended by the `Student` part, will have a `student_account` property.

Let's try it in the IRB:

```ruby
jruby-1.7.16 :073 > accounts = graph.v(M::StudentAccount).to_a
 => [#<V[124] 124>, #<V[123] 123>, #<V[122] 122>] 

jruby-1.7.16 :074 > sam = graph.v(M::Student, name: 'Sam').first

jruby-1.7.16 :077 > sam.student_account
 => nil 

# Create
jruby-1.7.16 :079 > graph.transaction do
jruby-1.7.16 :080 >     sam.student_account= accounts[0]
jruby-1.7.16 :081?> end

# Read
jruby-1.7.16 :082 > sam.student_account
 => #<V[124] 124> 

# Update
jruby-1.7.16 :083 > graph.transaction do
jruby-1.7.16 :084 >     sam.student_account= accounts[1]
jruby-1.7.16 :085?> end

jruby-1.7.16 :086 > sam.student_account
 => #<V[123] 123> 

# Delete
jruby-1.7.16 :087 > graph.transaction do
jruby-1.7.16 :088 >     sam.student_account = nil
jruby-1.7.16 :089?> end


jruby-1.7.16 :090 > sam.student_account
 => nil 
```

Similarly, we can access/modify from-one relations:

```ruby
jruby-1.7.16 :118 > graph.transaction do
jruby-1.7.16 :119 >     sam.student_account = accounts[0]
jruby-1.7.16 :120?> end

jruby-1.7.16 :121 > accounts[0].student
 => #<V[73] Sam> 

jruby-1.7.16 :122 > sam.student_account
 => #<V[124] 124> 

jruby-1.7.16 :125 > graph.transaction do
jruby-1.7.16 :126 >     accounts[0].student = nil
jruby-1.7.16 :127?> end

jruby-1.7.16 :128 > sam.student_account
 => nil 

jruby-1.7.16 :136 > accounts[0].student
 => nil
```

With to-many relations, xnlogic generates property method for reading the relations, as well as `add_X` and `remove_X` methods. Notice that, since this is a to-many relation, xnlogic applies plural inflection to the names of the generated methods. For example, a `Student` has an `add_courses` method, that is used to add 1 or more relations to a `Course`. For more details, see the [note on plural inflection](#note-on-plural-inflection).

Let's see an example:

```ruby
jruby-1.7.16 :101 > sam.courses
#<V[74] Economics 101>
Total: 1

jruby-1.7.16 :102 > graph_theory = graph.v(M::Course, name: 'Graph Theory').first

jruby-1.7.16 :103 > sam.add_courses(graph_theory)
#<E[255]:73-course-76>
jruby-1.7.16 :104 > sam.courses
#<V[74] Economics 101> #<V[76] Graph Theory> 
Total: 2

jruby-1.7.16 :105 > sam.remove_courses(graph_theory)
jruby-1.7.16 :106 > sam.courses
#<V[74] Economics 101>
Total: 1

# Add relations to multiple courses
jruby-1.7.16 :107 > sam.add_courses(graph.v(M::Course))
jruby-1.7.16 :108 > sam.courses
#<V[74] Economics 101> #<V[76] Graph Theory>  #<V[75] Advanced Math>
Total: 3

# Notice that no duplicate connections are created.
jruby-1.7.16 :109 > sam.add_courses(graph.v(M::Course))
jruby-1.7.16 :110 > sam.courses
#<V[74] Economics 101> #<V[76] Graph Theory>  #<V[75] Advanced Math> 

# Remove multiple relations
jruby-1.7.16 :111 > sam.remove_courses(sam.courses)

jruby-1.7.16 :112 > sam.courses
Total: 0
```

From-many relations are accessed/modified in the same manner:

```ruby
jruby-1.7.16 :151 > graph_theory.add_students(graph.v(M::Student))

jruby-1.7.16 :159 > graph_theory.students
#<V[73] Sam>      #<V[72] Michelle> #<V[71] Johnny>  
Total: 3

jruby-1.7.16 :160 > graph_theory.remove_students(graph_theory.students)

jruby-1.7.16 :161 > graph_theory.students
Total: 0
```

Notice that xnlogic will not let you create an invalid relation. For example, you cannot set the `student_account` relation of a `Student` to be the _Graph Theory_ `Course`.
```ruby
jruby-1.7.16 :162 > sam.student_account = graph_theory
PacerModel::RelationshipTypeError: Object must be a StudentAccount
```

### Routes vs. Single Vertices

Relations are defined for both vertices and routes. For example, the `courses` method is defined for each student, as well as a route of students:

```ruby
jruby-1.7.16 :150 > g.v(M::Student).first.courses
#<V[76] Graph Theory>

jruby-1.7.16 :151 > g.v(M::Student).courses
#<V[76] Graph Theory>  #<V[75] Advanced Math> #<V[74] Economics 101>
```

_Gotcha:_ When following a to-one-relation from a route of vertices, don't forget to apply plural inflection. For example:
```ruby
# A student has a relation to one student account
jruby-1.7.16 :152 > g.v(M::Student).first.student_account

# A route can contain multiple students, therefore, we can have multiple related student-accounts.
jruby-1.7.16 :153 > g.v(M::Student).student_accounts
```

### Summary

 * Define from/to one/many relations between parts.
 * Methods for basic operations (create, read, update, delete) are generated automatically.
 * By default, the name of a relation is the name of the related part (converted from CamelCase to underscore_separated).
 * When dealing with to/from many relations, [plural inflection](#note-on-plural-inflection) is applied to the relation name by default.
 * Creating/updating a relation is type checked.


### Note on plural inflection

xnlogic uses the `ActiveSupport::Inflector` plugin to apply plural inflection to relation names, when appropriate. In most cases, this results in a cleaner, more developer-friendly API. In some cases, though, you may want to override this default behaviour.

You can disable plural inflection by including the following code in your part definition.
```ruby
ActiveSupport::Inflector.inflections do |inflect|
    inflect.uncountable 'the_name_of_the_relation'
end
```



