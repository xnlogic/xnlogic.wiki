In previous sections, we have defined relations between parts. In this section, we will learn how to define properties in a part.

Before we jump into it, let's revisit some [code from a previous example](Data-Modeling,-Relations#step-3---create-some-data). Specifically, notice the following line:
```ruby
    app.create M::StudentAccount, {balance: -2500}
```

We created all our `StudentAccount`s with a `balance` property.
Therefore, you might expect `graph.v(M::StudentAccount).first.properties` to contain the key `balance`.
Let's try it in the IRB

```ruby
jruby-1.7.16 :023 > graph.v(M::StudentAccount).first.properties
 => {"created_at"=>2015-01-15 15:46:58 UTC, "model_name"=>"student_account"}
```

As we can see, the `balance` property is missing.     
In fact, when you create model objects using xnlogic, the default behaviour is to discard properties that are not defined.

So, let's define the `balance` property in the `StudentAccount` part:
```ruby
module StudentAccount
    xn_part

    property :balance, type: :numeric

    from_one :Student
end
```

After reloading the code, let's re-create our student accounts by running the following code in the IRB:
```ruby
graph.transaction do
  graph.v(M::StudentAccount).delete!
  
  app.create M::StudentAccount, {balance: 0}
  app.create M::StudentAccount, {balance: 0}
  app.create M::StudentAccount, {balance: -2500}

end
```

And now, let's test things again:
```ruby
jruby-1.7.16 :048 > student_account = graph.v(M::StudentAccount).first

jruby-1.7.16 :049 > student_account.balance
 => 0 

jruby-1.7.16 :050 > graph.transaction do
jruby-1.7.16 :051 >     student_account.balance = 42
jruby-1.7.16 :052?>   end

jruby-1.7.16 :053 > student_account.balance
 => 42 
```

We can notice two things that have changed:
 1. The `balance` property was saved (in the underlying vertex).
 2. xnlogic generated methods to get/set the `balance` property.


You may have noticed that we defined the `balance` property to be of type `:numeric`.
What will happen if we try to assign it something that is not a number?
```ruby
jruby-1.7.16 :054 > graph.transaction do
jruby-1.7.16 :055 >     student_account.balance = "Not numeric"
jruby-1.7.16 :056?>   end

jruby-1.7.16 :057 > student_account.balance
 => nil 
```

As you can see, xnlogic will not assign a value of incorrect type, it will simply assign the property with `nil`. You may find this behaviour odd, but it will make sense later when we introduce the notion of _actions_. The idea is that operations that change the graph must be defined in an action, and an action can be rolled back if someone tries to set invalid data.

