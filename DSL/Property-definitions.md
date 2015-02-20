XN allows you declare properties for each part you create. Here is the simplest example of a property declaration:
```
module User
    # ...
    property :name, type: :text
end
```

You can get/set the property's value as follows:
```
# Get the value
g.v(User).first.name
# Set the value
g.v(User).first.name = 'John'
```

Notice that the property method is defined for vertices, not routes. Therefore, the following command will result in an __error__.
```
g.v(User).name
```

## Property Types

As you saw, in the example above, a property is declared with a type. The following property types are recognized by XN
 * `:text`
 * `:numeric`
 * `:boolean`
 * `:select`
 * `:date`
 * `:date_time`
 * `:object`

## Filter

In Pacer, you can always filter results based on property value. For example:
```
g.v(name: 'John')
```

In XN, you need to explicitly declare which properties can be used for filtering via the REST API.
You do that by specifying the `filter: true` option on a property. For example:
```
module User
    # ...
    property :name, type: :text, filter: true
end
```

## Additional Options

 * The `allow_blank: false` will be used by XN to prevent a remote client from creating/updating a model object with a missing/blank property.