As mentioned in other sections, XN follows a consistent design philosophy.
 * Pacer (the underlying library) allows you to extend the functionality of elements, by defining methods in the `Vertex`, `Edge` or `Route` module.
 * XN allows us to expose the added functionality to the API.

## Extending Vertices/Routes With Traversal (Pacer)

The following part extends vertices and routes with the friends of_friends query.
```
module User
    # ...

    to_many :User, to: :friends
    from_many :User, to: :friends

    module Vertex
        def single_fof()
            self.friends.friends
        end
    end

    module Route
        def fof()
            self.friends.friends.uniq
        end
    end
end
```

With the extension/part, defined above, we can do the following:
```
# Get the friends of friends of a single user
g.v(User).first.fof
# Get the friends of friends of a collection of users
g.v(User).fof
```

## Exposing the traversal to the API

In order to be able to use the `fof` query from the API, we must explicitly expose it to the API.

```
module User
    # ...

    to_many :User, to: :friends
    from_many :User, to: :friends

    # Expose single_fof to the API (for a route)
    route_traversal :fof, return_parts: :User do
        single_fof
    end

    # Expose fof to the API (for a single vertex)
    traversal :single_fof, return_parts: :User do
        fof
    end

    module Vertex
        def single_fof()
            self.friends.friends
        end
    end

    module Route
        def fof()
            self.friends.friends.uniq
        end
    end
end
```

The example above shows us how to expose vertex/route extension methods to the API.
The syntax (for vertices) is:
```
traversal :name_of_api_method, return_parts: :NameOfPart do
    # Block of code (usually, just calling the appropriate Vertex method)
end
```
When extending the functionality of a Route, we declare a `route_traversal`, instead of `traversal`.

With the code above, we can now perform the `single_fof` or `fof` queries using the REST API:
```
# Get the friends of friends of a single user
GET is/user/first/traversal/single_fof
# Get the friends of friends of a collection of users
GET is/user/to/fof
# Route traversals also work for single elements
GET is/user/first/to/fof

```
