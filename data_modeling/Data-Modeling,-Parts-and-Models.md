In this section, we will go over the basics of xnlogic data-model, parts and models.

 * _Parts_ (aka _extensions_) are Ruby modules containing your custom xnlogic application code.
 * _Model objects_ correspond to vertices in the graph, and get extended by various _Parts_.
 * The _Parts_ that can extend a given _model object_ are determined by the _model's type_ (aka _model name_).
 * Each _model type_ is defined as an array of _Parts_ (i.e. parts types).
 * The order in the array determines override behaviour.

Let's go straight to an example

### Step 1 - Our data model

We will use the following over-simplified data model:
 * 2 model types: `SmartPhone` and `Laptop`.
 * 3 part types: `Screen`, `Battery` and `GPS`.
 * A `SmartPhone` has the following parts: `Screen`, `Battery` and `GPS`.
 * A `Laptop` has the following parts: `Screen` and `Battery`.

### Step 2 - Define the models

In `lib/$XN_APP/models.rb`, add the following entries to the `client_models` hash.
```ruby
    smart_phone: [Screen,Battery,GPS],
    laptop:      [Screen,Battery]
```

### Step 3 - Define the parts

We will define the following parts:
```ruby
  module Screen
    xn_part
    property :touch_screen, type: :boolean
  end

  module Battery
    xn_part
  end

  module GPS
    xn_part
  end
```

### Step 4 - Create some data

Before we can try a few things, we'll need to create some data.
We can paste the following code snippet in the IRB.
```ruby
graph.transaction do
    app.create(M::SmartPhone , {name: 'iPhone 6', touch_screen: true})
    app.create(M::SmartPhone , {name: 'Galaxy Note', touch_screen: true})
    app.create(M::Laptop , {name: 'Thinkpad'})
    app.create(M::Laptop , {name: 'Macbook Pro'})
    app.create(M::Laptop , {name: 'Acer', touch_screen: true})
end
```

### Step 5 - Test in the IRB

Let's try to filter based on the model.
```ruby
jruby-1.7.16 :056 > graph.v(M::Laptop)
#<V[167] Acer>        #<V[166] Macbook Pro> #<V[165] Thinkpad>   
Total: 3
 => #<V-Lucene(model_name:"laptop") ~ 3> 

jruby-1.7.16 :057 > graph.v(M::SmartPhone)
#<V[163] iPhone 6>    #<V[164] Galaxy Note>
Total: 2
 => #<V-Lucene(model_name:"smart_phone") ~ 2>
```

Notice that the output of the IRB shows you how the traversal was performed.
In this case, we can see that filtering by model is done via the (indexed) property `model_name`.

We can also filter the results by part. For example, let's get everything that has a screen.
```ruby
jruby-1.7.16 :058 > graph.v(Screen)
#<V[163]> #<V[164]> #<V[167]> #<V[166]> #<V[165]>
Total: 5
 => #<V-Lucene((model_name:"smart_phone" OR model_name:"laptop")) ~ 5 -> V> 
```

There are two things to notice here:
 * xnlogic resolves all models that contain a `Screen` parts.
 * The vertices are printed in a non-friendly way (more on that later).

For now, to make sure we can see the contents of the result, let's look at the properties of the vertices.
```ruby
jruby-1.7.16 :059 > graph.v(Screen).properties
{"touch_screen"=>true, "name"=>"iPhone 6", "created_at"=>2015-01-16 01:13:07 UTC, "model_name"=>"smart_phone"}
{"touch_screen"=>true, "name"=>"Galaxy Note", "created_at"=>2015-01-16 01:13:07 UTC, "model_name"=>"smart_phone"}
{"touch_screen"=>true, "name"=>"Acer", "created_at"=>2015-01-16 01:13:07 UTC, "model_name"=>"laptop"}
{"name"=>"Macbook Pro", "created_at"=>2015-01-16 01:13:07 UTC, "model_name"=>"laptop"}
{"name"=>"Thinkpad", "created_at"=>2015-01-16 01:13:07 UTC, "model_name"=>"laptop"}
Total: 5
 => #<V-Lucene((model_name:"smart_phone" OR model_name:"laptop")) ~ 5 -> V -> Hash-Map> 
```

We can also ask for "everything that has a touchscreen".
```ruby
jruby-1.7.16 :060 > graph.v(Screen, touch_screen: true).properties
{"touch_screen"=>true, "name"=>"iPhone 6", "created_at"=>2015-01-16 01:13:07 UTC, "model_name"=>"smart_phone"}
{"touch_screen"=>true, "name"=>"Galaxy Note", "created_at"=>2015-01-16 01:13:07 UTC, "model_name"=>"smart_phone"}
{"touch_screen"=>true, "name"=>"Acer", "created_at"=>2015-01-16 01:13:07 UTC, "model_name"=>"laptop"}
Total: 3
 => #<V-Lucene((model_name:"smart_phone" OR model_name:"laptop")) ~ 5 -> V-Property(TestApp1::Screen, touch_screen==true) -> Hash-Map> 
jruby-1.7.16 :061 > 
```

Notice that, in both of the above traversals, the result contains both `SmartPhone`s and `Laptop`s.

Next, let's search for all models/vertices that have `Screen` and `GPS` parts.
```ruby
jruby-1.7.16 :061 > graph.v(Screen,GPS).properties
{"touch_screen"=>true, "name"=>"iPhone 6", "created_at"=>2015-01-16 01:13:07 UTC, "model_name"=>"smart_phone"}
{"touch_screen"=>true, "name"=>"Galaxy Note", "created_at"=>2015-01-16 01:13:07 UTC, "model_name"=>"smart_phone"}
Total: 2
 => #<V-Lucene((model_name:"smart_phone")) ~ 2 -> V -> Hash-Map>
```

As you can see, xnlogic starts by finding all model(s) that can be extended by _both_ `Screen` _and_ `GPS`.

#### Extension, not just filter

When querying for `graph.v(Part_1, ..., Part_n)`, xnlogic does the following:
 * Gets all vertices that can be extended by `Part_1` and ... and `Part_n`.
 * Extend each vertex with `Part_1` and ... and `Part_n`.

This concept allow you, as a developer, to provide granular access to the data - You can query only the parts that a user is authorized to access.

For example:
```ruby
# Anything that has a Screen part has a touch_screen property
jruby-1.7.16 :063 > graph.v(Screen).first.touch_screen
 => true 

# Laptops have a Screen part, therefore they have a touch_screen property
jruby-1.7.16 :064 > graph.v(M::Laptop).first.touch_screen
 => true 
```

In the following query, we are extending a vertex with the `GPS` part only.
Therefore, the `touch_screen` method is not defined:
```ruby
jruby-1.7.16 :065 > graph.v(GPS).first.touch_screen
NoMethodError: undefined method `touch_screen' for #<V[163]>
```

The exact same vertex, when extended with the `Screen` part, has a `touch_screen` method:
```ruby
jruby-1.7.16 :068 > graph.vertex(163, Screen).touch_screen
 => true 
```