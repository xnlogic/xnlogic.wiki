## xnlogic Parts vs Pacer extensions

Pacer extensions are a simple, yet powerful - They are Ruby modules containing functionality (properties, methods, and traversals) that can be attached (i.e. mixed-in) to graph elements. xnlogic parts take this concept one step further.

 * Conveniently declare properties and relations of a part.
   For more details see [[DSL-intro]].
 * Declare property validation rules, and/or define custom validation.
 * Declare which methods are available through the REST API.     
   For example, we can restrict which properties can be used for filtering via the REST API. 
   This can prevent remote clients from performing searches on non-indexed properties.
 * Declare cloning strategy (e.g. when cloning a vertex, should we also clone its neighbourhood?)

## General Design Philosophy

xnlogic has a consistent design philosophy throughout the framework - xnlogic doesn't restrict your capabilities, but it requires you to explicitly expose functionality to remote clients.
