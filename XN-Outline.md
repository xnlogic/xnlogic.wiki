XN DSL Documentation

## Structuring an Application
### Models
  - Simple compositions. They give meaning to groups of parts.
  - No Inheritance
  - They are what you create
  - Actions only work on them


### Parts
  - Composable building blocks of business logic
  - what if I don't need separate parts?
  - Often 1:1 correspondence between parts and models, but not always.
  - The core of the domain often has intricacies that models or simple inheritance don't capture
  - Common patterns:
    - Note
        A part that fully describes a model. The simplest example.
    - Computer
        A part that clearly describes one aspect of a model, but is likely to be present in variations
    - Rackable
        A feature or quality of a thing being modelled
    - Virtual
        A part that has no properties or relationships. Acts like a tag.
    - HasNotes -> Notes (switch ports, etc)
        A part that manages the relationship between the model and some other model
        It carries no further information about the model.
        The HasNotes part can be added to any model.
    - Networked -> Interfaces
        Interfaces could be considered to be part of a server, but here it makes sense to model it separately.
        Interfaces are separately configurable.
        Every device that is networked will have at least one interface to the network. Some have hundreds.
    - SwitchController
        A part that is sometimes integral and sometimes a component.
        Part of a small switch or in a switch module for a larger standalone switch.
        We can model the real world structure underlying the design of the devices.
    - Asset, Financial
        Break a single concept into 2 parts to allow more fine-grained permissions


  - Aside: Ruby Modules
      what are they?
      why do we use them instead of Classes like a normal app?

### intro to xn-gem-template
    A bare bones app, based on an existing xn application. You can add whatever additional dependencies you like.


## The DSL
###  Parts should be in a devoted 'namespace' module.
  - PM does structured namespace resolution.
  - Namespace must be registered. There is one registered by default in the xn-gem-template
  - Don't put anything else in this namespace.

###  Each part is just a Ruby Module. We turn the module into a part with the pacer_vertex command.
  - pacer_vertex
      the only option you usually need for this is `doc: "A documentation string"`

  - property
    - name
    - type: :text | :select | :date | :boolean | :numeric | :object
    - -- optional:
    - doc: 'Documentation string for the property'
    - filter: true (default false)
        Generate a standard property filter for the API for this property
    - index: true (default false)
        If set, this property will be indexed in both the live and the history graphs
    - on_clone: :ignore | :template
    - special options for :select type
        options: ['Option Strings'], limit_to_list: true
    - default: DEFAULT_VALUE
    - read_only: true (default false)
    - label: "Property Label"
        Useful if the label needs to be more descriptive than the actual property name which will otherwise be transformed into a default label.
    - unit: 'Unit Name'
    - allow_blank: false (default true)
        This basically specifies that the property is optional
    - on_change :method_name
        method_name is called with no arguments, but defined on the vertex (so self is available)


### Relationships:

|      | from      | to      |
|------|-----------|---------|
| one  | from_one  | to_one  |
| many | from_many | to_many |

  Should be used in pairs. Pairs may be constructed in any combination.

     -  :PartName | Namespace::PartName
          Symbol version is most often used - necessary because of inherent reference circularity / load order problems.
          Name will be used to automatically generate rel accessors and route methods, etc.
          Pluralization is used where appropriate.
     -  -- optional:
     -  to:
     -  from:
     -  doc: "Doc string for the rel"
     -  filter: true
          enable filtering by this rel via the api
     -  on_clone: :link | :ignore | :clone | :template
     -  edge_label: :some_edge_label | nil
          nil -> read only rel (requires edge_labels to be set)
     -  edge_labels: [:a_label, :another_label]
          The rel may have any one of the given rels.
          When a rel is created, this is ignored.
     -  default: proc { |inst| rels }
     -  -- validations:
     -  optional: false | required: true
          for one rels only. Default is optional
     -  min: <number> | :property_name
          inclusive
     -  max: see min
          inclusive
     -  -- obscure:
     -  clone_when: proc { |instance| true }
     -  match: :property_name | { :this_property_name => :other_property_name }
          to be valid, the property in this record must match the property on the other record


###  display :name, &block
      A read-only calculated property that recomputed each time it is read.
      The code that produces this property should be very fast and have no side-effects.
      The display will be included any time the properties of the part are rendered.
####    display_name &block
      Works the same as any display property. For the special built-in display_name present in all records.

###    traversal
####   route_traversal :name, return_parts: :PartName | Namespace::PartName | [:PartName, :AnotherPartName], &block
   -  return_parts:
   -  args: [{name: :text | :select | :date | :boolean | :numeric | :object | <custom type name> | :PartName | Namespace::PartName | <property definition options> }
             , ...]
        args are ordered. Type can be any custom or system-defined type or a part name.
        If using full property definition options, a map of type, default, label and allow_blank can be used.
   -  read_access, create_access, update_access, delete_access, action_access
        <permission-name>: :PartName | [ part names ... ]
        Specify extra permissions 
   -  doc:

### document
### report :name, &block

###  job
      An action that can be applied to a collection of records matching a traversal.
      For argument details, see 'action'
###  action
      An action that causes work to be done against an individual record.

   -  guard: :guard_method_name
   -  guard_method
        def guard_method_name(errors)
          errors.add :field, "Error message" if self.problem
        end
   -  doc:
   -  args: see route_traversal args.
   -  &block
        optional block of code.
        If a block is present, the action is executed within the request and the result is its return value
        If no block is present, the job is put onto a message queue together with arguments and details about the record(s) it was called against.


###  validate :validation_function
      takes no arguments, defined on Vertex. Add errors to self.errors(:property, "Error message")

### categorical!
### cloneable! not_cloneable!
### sensitive!
### not_descriptive!



Writing business logic
  module Vertex
  module Route
  module Edge

  see network/has_switch_ports
  as
  graph.app
  app.as_model
  app finders
    app.create
    ...

Handling data model changes in production


Transactions
  Entirely handled for you by the framework for processes within the scope of an API request.
  Intermediate commits in large jobs

Migrations and Data Loading
  Handling transactions
  Renaming Parts
  Removing Parts
  Splitting Records
  Merging Records
  Bulk updating properties or relationships

Built-in parts (source)
  Record
  Job
    RecordJob / ValueJob
  If you are using the permissions module
    User
    Group
    Permission

Using the History Graph
  Getting data from the history graph
  Pacer::Temporal
    Moving around in time the history graph

Static helper methods in Ruby

How to load your code or parts
Where to put things in your project
  how to load dependencies in order

How to work with your app in the console
  app = PM['appname']
  app.graph
  app.history_graph
  GemName.reload!





