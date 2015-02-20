## Overview
-  implementations
-  plugins
-  getting help / community
  -    xn
  -    google group
  -    meetups
- presentations and examples

## Working with Graph Elements
-  Getting elements from the graph
-  Vertices
-  Edges and edge labels

## Graph Traversals with Pacer Routes
- Using Pacer to explore your data
 -  tweaking options to make Pacer friendlier
   -  columns, vertex_name, edge_name
- Routes are built from Steps
  -   Routes are immutable
  -   Building a route does nothing (if possible)
  -   Steps are constructions of pipes
- Difference between a route and a Ruby Array
  - still Enumerable
  - lazy
- Getting an element from a route
- Alternating between vertices and edges
- Jumping straight between vertices
- Paths
  - complete or incomplete paths
- Filtering traversals
  - You are already filtering (edge labels, edge direction)
  - where statements
  - simple property filters
  - lookaheads
  - filtering with arbitrary code
  - filtering with collections or elements
  - Using `as` with `is` or `is_not` to mark and filter elements in flight.
  - Random filter
  - unique
  - filtering with path data
  - negating filters
- limit/offset or range
- Sections
  - limit within a section
  - Sorting within a section
- Using loops to handle repeating structures
- Using branches
  - Handling inconsistent data
  - going n-ways from here
  - combining with filtering
- Mapping to other types of data
- Using routes of Strings, Numbers, Arrays, and Maps
- Summarizing data
  - count
  - frequencies
    - frequency_groups
    - most_frequent
  - reduce
  - Grouping elements in traversals
- Creating a subgraph
- Exporting a traversal subgraph for visualization

## Mutating a graph
- transactions
  - bulk jobs

## Optimizing
  Building custom Pipes
  Parallel route execution

## Using Parts from your XN model in Pacer
- Applying a part to a Route
- Using multiple parts at once
- Using a part filters by that part
  - route_conditions
  - lookup
- Using an XN model
- Custom business logic within a Part.
  - the Route module
  - the Vertex module
  - the Edge module
- Using custom part modules independent of the XN API or DSL
