XN uses some simple conventions together with Ruby's standard modules to structure your application.

First, your Parts must be defined within a namespace module. I'll use [Lightmesh] as an example throughout the documentation, so in our example we
need to define each part within a Lightmesh module:

```ruby
module Lightmesh
  # ... part definition ...
end
```

It is not a good idea to put anything else into this `Lightmesh` namespace, because pacer-model uses the contents of the namespace for name
resolution, and each additional non-domain-model class or module defined there is another potential hard-to-debug name conflict.

Each Part definition will be another module inside the namespace module.  If we are defining the `Asset` part, our definition will look like this:

```ruby
module Lightmesh
  module Asset
    pacer_vertex

    # ...
  end
end
```

All of the XN DSL declarations would be made within that Asset module, but there is further structure available. We can define methods that will
appear either on individual vertices (individual records), or on collections of them - often called `routes`. We will get into how and when to use
these methods as we get deeper into the documentation, but let this be their first brief appearance.

```ruby
module Lightmesh
  module Asset
    pacer_vertex

    # ... dsl declarations ...

    module Vertex
      # Methods defined here will be present on every Asset vertex
    end

    module Route
      # Methods defined here will be present on every route which produces
      # Asset vertices, as well as on every individual Asset vertex. If a
      # method with the same name is also in the Vertex module, the method 
      # defined here will be used only for the route, while the one defined
      # in the Vertex module will override it on individual vertices.
    end
  end
end
```

[Lightmesh]: http://lightmesh.com
