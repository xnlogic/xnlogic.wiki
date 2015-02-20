Before we list everything you can define in a xnlogic part, it could be helpful to have a better understanding of the xnlogic stack.

 * [Property graphs](https://github.com/tinkerpop/blueprints/wiki/Property-Graph-Model) allow us to store properties within vertices (and edges).
 * [Pacer extensions](https://github.com/pangloss/pacer/wiki/Pacer-extensions) allow us to attach methods to vertices, edges, and [routes](https://github.com/pangloss/pacer/wiki/Routes).
 * xnlogic parts are Pacer extensions with "extra goodies baked in".
   * Mapping extension methods to the xnlogic REST API.
   * Property validation.
   * Authorization.
   * Transactions.


----

In terms of the code, this is what a typical Pacer extension looks like:
```ruby
module TheExtensionName

    module Vertex
        # Methods that will extend individual vertices ...
    end

    module Route
        # Methods that will extend a route of vertices ...
    end
end
```

_Side Note:_ You may have noticed that Pacer extensions can be applied to both vertices and edges, yet we keep focusing on vertices. This is because, in xnlogic, we only use vertices to explicitly store data. Edges are used to automatically maintain relations by the xnlogic framework.

----

In order to "convert" your Pacer extension into a xnlogic part, you need to add the `xn_part` statement:
```ruby
module ThePartName
    xn_part

    module Vertex
        # Methods that will extend individual vertices ...
    end

    module Route
        # Methods that will extend a route of vertices ...
    end
end
```

Next, let's see what else we can define inside a part ...

### Properties

Properties are defined with a type. The xnlogic framework will generate getter and setter methods, with type checking.
```ruby
property :property_name, type: :text
property :some_other_property, type: :numeric
```

We can also define display properties, which are essentially getter methods.



