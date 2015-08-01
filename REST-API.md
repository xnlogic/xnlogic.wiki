xnlogic automatically creates a REST API that allows you to access and manipulate the graph.
The API allows you to utilize the power and flexibility of the underlying [Pacer](https://github.com/pangloss/pacer) library, from a remote HTTP client.

In this section, we will present different Ruby commands, and their equivalent API calls.

In addition to this page, see our [API docs on zenDesk](https://lightmesh.zendesk.com/forums/22153896-Tips-Tricks).

OK, let's start ...

## Getting Vertices

The most basic operation you might want to do is query the graph.
Specifically, you would like to query for model objects (i.e. vertices).

You can query for vertices by model, by part, or by multiple parts.

| Query by | Pacer | xnlogic REST API |
| -------- |-------|-------------|
| Model    | `g.v(M::iPhone)`   | `GET /model/iphone` |
| Part     | `g.v(TouchScreen)` | `GET /is/touch_screen` |
| Parts    | `g.v(TouchScreen,Speaker)` | `GET /is/touch_screen,Speaker` |


All of the queries above return a route of model objects (i.e. collection of vertices).

 * We use URL's that start with `/model/` to filter by model, and `/is/` to filter by part(s).
   * `GET /model/iphone` returns all `iPhone` model objects (i.e. vertices).
   * `GET /is/touch_screen` returns all model objects that have a `TouchScreen` part.
     The objects could be of different models (e.g. `Tablet` or `SmartWatch`).
   * `GET /is/touch_screen,Speaker` returns all model objects that have both a `TouchScreen` and `Speaker` parts.
 * The vertices in the result are extended with functionality from the various parts.
   * `GET /model/iphone` returns vertices extended with all the parts that make up an `iPhone` model.
   * `GET /is/touch_screen` returns vertices extended with the `TouchScreen` part only.
   * `GET /is/touch_screen,speaker` returns vertices extended with the `TouchScreen` and `Speaker` parts.
 * Notice the naming convention - In Ruby, parts and module names use [CamelCase](http://en.wikipedia.org/wiki/CamelCase). In the REST API, we use lower-case letters only, and separate words with underscore.


## Vertices vs. Routes

Remember that graph queries return a route (i.e. a collection of graph elements).
You can get a single vertex (or a range of vertices) out of the result.

| Pacer | xnlogic REST API |
|-------|-------------|
| `g.v(M::SomeModel).first` | `GET /model/some_model/first` |
| `g.v(M::SomeModel)[2..7]` | `GET /model/some_model?offset=2&limit=6` |
| `g.v(M::SomeModel)[2..7].first` | `GET /model/some_model/first?offset=2&limit=6` |


## Properties

Get all properties (can be applied to both vertices and routes).

| Pacer | xnlogic REST API |
|-------|-------------|
| `g.v(M::SomeModel).properties` | `GET /model/some_model/properties` |


Get a single property (can be applied to both vertices and routes).

| Pacer | xnlogic REST API |
|-------|-------------|
| `g.v(M::SomeModel)[:prop_name]` | `GET /model/some_model/property/prop_name` |


Filter result by property value.

| Pacer | xnlogic REST API |
|-------|-------------|
| `g.v(M::SomeModel, name: 'Ben')` | `GET /model/some_model/filter/name?name=Ben` |


## Creating Data

You can create model objects using `PUT` requests. The properties of the model object are sent as a JSON object.

To create a `M::Person` model object with the name `Charlie` and gender `Male`, you can make the following request.
```
PUT /model/person
  {"name"   : "Charlie", 
   "gender" : "Male"}
```

Notice that you can only create models, not parts (makes sense ... you cannot create a part of a vertex in a graph).

## Deleting A Model Object

You can issue a `DELETE` request, in order to delete a model object.
```
DELETE '/model/person/first'
```
Notice that you can only delete a model, not a part (makes sense ... you cannot delete a part of a vertex in a graph).

## Updating Objects

Updates are done by sending a JSON object (containing properties to update), using `PATCH` request.

You can update the properties of a model object.
```
PATCH /model/person/first
  {"name" : "John Doe"}
```

You can update the properties of a model object.
```
PATCH /is/some_part/first
  {"prop_name" : "prop_value", "some_other_property" : null}
```


## Traversing Edges/Relations

Say we have the following XN parts defined.
```
module User
    pacer_vertex
    # ...
    to_many :Message
end

module Message
    pacer_vertex
    # ...
    from_one :User
end
```

We can get messages that belong to some user.
```
GET /is/user/first/rel/messages
```
Because the relation between User and Message is one-to-many, we must use the plural `messages`, instead of `message`. ([read more](Relationship-definitions#plural-inflection))      

We can also get the author of a message.
```
GET /is/message/first/rel/user
```

## Custom Traversals

XN allows you to expose [custom traversal](DSL-intro#traversals) via the REST API.

If the `User` part defines a `traversal` called `suggested_messages`, we could make the following API call.
```
GET /is/user/first/traversal/suggested_messages
```
If the `User` part defines a `route_traversal` with the same name, we could get get all suggested messages (across all users) with the following API call.
```
GET /is/user/to/suggested_messages
```
And, we probably want to get a unique set of messages (i.e. no repetitions).
```
GET /is/user/to/suggested_messages/unique
```


## Getting Metadata

Since your domain might be large and complex, it's important that its structure is easily discoverable.     
The REST API provides this discoverability through two forms of inline metadata.

### Simple autocomplete-style metadata

If you perform a get request against an incomplete URL, the API will return the options you have available:

```
get /is/networked/rel              #=> list of all relationships from the networked type
[ 'clones', 'external_records', 'import_records', 'cloned_from', 'cluster', 'systems', 'interfaces', 'physical_zone' ]

get /is                            #=> list of all available parts
...
get /is/networked,asset/rel        #=> list of all relationships from the asset or networked types
...
```

In addition to `/rel` and `/is`, any of the following request types will return a list of available options: `/model`, `/filters`, `/to`, `/traversal`, `/action`, `/job`, `/document`, `/report`.


### Full metadata

The full metadata request returns detailed information about the type or model the request resolves to. The response consists of a map of the following keys:

```
  doc:
    A short description of the purpose of each part.

  properties:
    All properties with type, unit, part defined in, and label.

  relationships:
    All relationships with direction, cardinality, edge label, part defined in,
    type of related data, name of reverse relationship from the other type back
    to this, cloning rule, and validations.
    
  displays:
    A list of calculated (display only) properties, with which part they are
    defined in and documentation about them.

  filters:
    All available filters, with their available arguments, documentation, filter
    type, and which part they are defined in

  methods: 
    All traversals, actions, jobs, documents and reports defined. Includes type,
    result type, arguments, documentation, and part defined in.

  models:
    A list of other models that this combination of parts could describe.

  parts: All parts this type has.

  non_descriptive_parts:
    Parts this type has whose presence does not give any information about what
    this type is for.

  descriptive_parts: Opposite of non-descriptive parts

  sibling_parts:
    Parts which this type does not have, but similar models do have.

  categorical_parts:
    Parts which don't have any properties. They are used for categorizing
    records of this type.

  category_parts:
    The parts in this type mapped to which category they fall in.

  create_access: Do you have create access?

  delete_access: Do you have delete access?

  update_access: Do you have update access?
```

#### Metadata for models

```
get /model/cloud_vm/metadata
```

#### Metadata for parts

```
get /is/networked/metadata
get /is/asset,networked/metadata
```