xnlogic allows us to model our data, without the limitations of traditional class hierarchy trees.
The basic concept behind this flexible data model is simple:
 * _Model Objects_ correspond to vertices in the graph.
 * _Model Types_ and are defined as a list of _parts_.
 * _Parts_ (aka extensions) are Ruby modules that define domain-specific functionality.

<br />
<br />
![Data Modeling Diagram](img/data_modeling1.png)
<br />
<br />


In this section, we will go through detailed examples that will teach you how to model your data with xnlogic. We will also mention various technical subtleties and gotchas, hoping to help speed up your development process. 

Before you dive into data modeling with xnlogic, you should have basic familiarity with [Pacer](https://github.com/pangloss/pacer/wiki). Pacer is the underlying library that provides us with efficient graph traversal and an extensible object model. In fact, xnlogic parts can be viewed as "[Pacer Extensions](https://github.com/pangloss/pacer/wiki/Pacer-extensions) on steroids".

----

_NOTE:_ We are currently in the process of updating our documentation. Until we complete the process, you might find some of the old documentation (which might be slightly out of date) useful:
 * [[DSL intro]]
 * [[Structuring an application]]
 * [[Part patterns]]
