The **xnlogic** DSL is a domain specific language that allows you to define a sophisticated graph database backed data model with a set of simple
declarations.

Before getting started with the DSL, you need to [[create a project gem|Create-a-project-gem]] and
[[get a development workspace|Development-workspace]]. You should also understand the way an
[[XN applications are structured|Structuring-an-application]] around **Parts**, which are combined into **Models**.

#### Some notes on naming:

- The XN DSL predates the formation of xnlogic the company. As such, we are in the habit of referring to it as `pacer-model`. We will
  try to be consistent about calling it the XN DSL, but if we mention pacer-model, now you know what we're talking about!
- A `Record` is represented in the graph by a `Vertex` (sometimes called a `Node`). 
- A `Relationship` is represented in the graph by an `Edge`.
- A collection of results within a `graph traversal` may also be called a `Route`.

<a name="modules" />
## Module Structure

XN uses some simple conventions together with Ruby's standard modules to structure your application. Your parts must be defined within a
namespace module. Within each part module, you can define Vertex and Route modules. ([[continue reading|Module-structure]])

<a name="pacer_vertex" />
## Defining a Part

To define a part, use the `pacer_vertex` declaration. This declaration must be the first DSL-related
declaration in the part because it is required to activate the DSL and effectively turn a standard Ruby module
into a XN DSL part definition.

The following declaration alone is enough to create a simple part that acts as a tag, marking a model as
having some quality:

```ruby
module Asset
  pacer_vertex doc: "Describe to API consumers what this part is for"
end
```

<a name="property" />
## Property definitions

Most property definitions are very simple declarations. Below are some typical property definitions. For a
complete listing of property definition options, [[click here|Property-definitions]].

```ruby
property :name, type: :text, index: true
property :age, type: :numeric, filter: true
property :gender, type: :select, options: ['Female', 'Male'],
         limit_to_list: true
```

Using a property in business logic (`age` and `birth_year`):

```ruby
self.age = current_year - self.birth_year unless self.age
```

<a name="relationships" />
## Relationship definitions

When relationships are created in the graph, they are created as edges in the graph. Edges are always
directional, so when we talk about them, we say they go **from** one record, **to** another record. Another
way to say that is that they go **out** of one record (from), and **in** to another (to). Each edge goes from
exactly one record to exactly one other record, but a **relationship** may encompass zero, one or many edges
between records. In the XN DSL, we can define one relationships and many relationships in either direction:

|     | from      | to      |
|-----|-----------|---------|
|one  | [[from_one|Relationship-definitions#from_one]]  | [[to_one|Relationship-definitions#to_one]]  |
|many | [[from_many|Relationship-definitions#from_many]] | [[to_many|Relationship-definitions#to_many]] |

For a complete listing of relationship definition options, [[click here|Relationship-definitions]].

<a name="relationship-pairs" />
#### Relationship pairs

An important characteristic of edges in a graph is that they can be traversed either forward or in reverse.
That means that when you define a relationship `A -> B` in part A, you should also make a corresponding
definition `B <- A` in part B.  Note that the edge points from A to B in both instances. Likewise, when
defining a corresponding relationship, it must be reversed in relationship to its pair. For example, here we
define a from-one-to-many relationship, `HasNotes -> Note`:

```ruby
module HasNotes
  # ...
  to_many :Note
end
```

```ruby
module Note
  # ...
  from_one :HasNotes
end
```

<a name="displays" />
## Display properties

Display properties are simple, computed, read-only properties that are recalculated each time a record's
properties are rendered by the API. Display properties should be very fast computations that result in a small
amount of data. They should be free of side-effects and do not run within a transaction.

A good candidate for a display property is one that changes over time. For instance, the age example above
could be improved with a display:

```ruby
display :age do
  current_year - self.birth_year if self.birth_year
end
```

#### Display name - a special display property

Display name is treated like a title for a record. It is rendered even in the most compact API results view
for a record.

```ruby
display_name do
  "#{ self.first_name } #{ self.last_name }"
end
```

For larger resultsets, or more computationally expensive methods, see [Documents and Reports](#documents)

<a name="traversals" />
## Traversals

Traversals are like calculated, read-only relationships. They allow you to create arbitrarily complex
traversals within your application, using the full power of [Pacer][pacer] and [Pacer-Neo4j][pacer-neo4j], as
well as the [[history graph|History-graph-API]].

Traversal definitions are usually very simple, but there are options for passing arguments to them, as well as
for specifying special permission requirements for users to be allowed to run them. For details, 
[[click here|Traversal-definitions]].

Traversals do not generate any methods like relationship or property definitions, so it is considered best
practice to define a method corresponding to a traversal and simply call it from the traversal definition:

```ruby
route_traversal :all_software_behind_firewall, return_parts: :Software do
  all_software_behind_firewall
end

module Route
  def all_software_behind_firewall
    protected_devices.software
  end
end
```

There are two types of traversal: `route_traversal`, which traverses from a collection to another collection,
and `traversal`, which traverses from a single record to a collection.

<a name="documents" />
<a name="reports" />
## Documents and Reports

Documents and reports are a way to create arbitrary response documents via the API. Any serializable
response may be created by a document or report and will be returned to the client without any further change
than being serialized as specified by the request (default is JSON).

Documents and reports do not run in a transaction, and should not have any side effects.

Documents and reports only differ in that a `document` is tied to an individual record, while a `report` is
generated for any collection of records. That means that for a `document`, `self` is a vertex, while for a
`report`, `self` is a route object. They otherwise are defined and function identically.

For details on how to define arguments or set special permissions, [[click here|Method-arguments]].

```ruby
document :switch_configuration do
  generate_switch_configuration
end
```

For very expensive or long running requests, an action or job that is queued and executed independently of the
API server may be more appropriate. See the [[actions and jobs section|DSL-intro#actions]].

<a name="actions" />
<a name="jobs" />
## Actions and Jobs

Actions and jobs are for doing arbitrary work on the API server or on a machine that listens to the API
server's back-end message queues. When they complete, they can return either arbitrary data in the same way a
document or report does, or they can return a collection of records from the graph.

If your action or job requires arguments, special permissions, or guards to validate and prevent actions from
being run in a bad state, [[click here|Method-arguments]] for details.

#### Defining an action or job for the message queue

Despite the sophisticated functionality of defining a job that is offloaded to back end infrastructure,
defining an action like this is very simple. In the basic case, you can simply do this:

```ruby
action :deploy_vm
```

Calling this action via the API will return a `job` record that the system uses to track the status of the out
of process work. Once the work finishes, the job record will also be updated with the results of the job. A
job record can be requested from the API in the same way as any other record. For instance:

```
get /is/job/id/9393
```

#### Defining an action or job to run within the request

Alternatively, a simple or fast running action can be defined in the business logic gem itself. This is useful
for specialized record manipulation within the graph, or for other situations where processing time should be
short and not rely on external data or services.

```ruby
action(:next_available_ip,
       return_parts: :IP,
       guard: :guard_next_avail_ip
       ) do |context|
  allocate_next_ip!
end
```

The first argument to an action block is the request context. The [[request context|Request-context]] provides
access to the current application instance `context.app` as well as several other useful properties and methods.

<a name="validations" />
## Validations

Simple validations like :min and :max, :required or :optional are built in to property and relationship
definitions. To go beyond those, custom validations can be defined on a part as follows:

```ruby
validate :validate_all_caps_name

module Vertex
  def validate_all_caps_name
    if self.name != self.name.upcase
      self.errors.add :name, "should be all caps"
    end
  end
end
```

<a name="declarations" />
## Other Declarations

#### Categorical parts

By marking a part as `categorical!`, the API metadata will group parts that are used together with this part
in models as being members of a the category defined by this part. Categorical parts typically don't have any
properties or relationship defined on them, though there is no actual restriction or differnce between
categorical and regular parts.

#### Sensitive parts

Parts may be marked as `sensitive!`, which means that any record that has a sensitive part won't appear in
results if a user does not have read permissions for that sensitive part, even if they have read permissions
for other parts present on the record.

An example in Lightmesh is the `IP` type. IPs include the `HasNotes` part which most users have read access
to, however because the IP is sensitive, a request for `/is/has_notes` will not include any IPs or other
sensitive parts unless the current user has access to those sensitive parts.


#### Non-descriptive parts

Some parts, like `Record` don't give any information about what a record actually is. Those parts can be
marked as `not_descriptive!` which prevents users from requesting them without additional parts being included
in the request. That means that a request like `/is/record` will fail, while `/is/record,asset` will succeed,
because the asset part is descriptive enough to enable the API to respond to the request.

#### Cloning

Parts may be marked as either `cloneable!` or `not_cloneable!`. See the [[cloning section|Cloning]] for
details.





[pacer]: https://github.com/pangloss/pacer
[pacer-neo4j]: https://github.com/pangloss/pacer-neo4j
