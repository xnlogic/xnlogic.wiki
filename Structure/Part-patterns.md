Several patterns have emerged while building [Lightmesh] and other systems with the XN application framework.

[Lightmesh]: http://lightmesh.com

## The part is the model

The `Note` part is a good example here. A note is a note! It's self describing and needs no other parts to function. This is common for simple data
types which play a minor role in the system, and are occasionally needed for more important types in the system, as well.

## The Aspect

The part describes one aspect of the model

An example of this is the `Computer` part. Every computer has an OS, a processor architecture, RAM and a variety of other attributes or relationships,
regardless whether it's a desktop, a server, a smart watch, or whatever. This part contains lots of important information and is likely to be present
in lots of variations.

## The Quality

The part describes a feature or quality of the model. For instance, `Rackable` describes the size and type of rack the device can fit into, as well as
allowing an association to the Rack that it fits in.

## The Tag

Sometimes a part simply marks an abstract quality, or a category of the model. These parts usually have no properties or relationships. An example of
this type of part is `Virtual`. which is included in VMs, Virtual Switches, Virtual Interfaces, etc.

## The Relator

These parts are just present to enable something to be related to the model. That something usually is not in any way descriptive of the model itself,
and these parts are often marked `not_descriptive!`. A good example is the `HasNotes` part.

## The Component

Sometimes a model may have some component or characteristic that repeats. For instance, a router or network switch may have many `Port`s, each of
which can be configured differently. Even though the ports are part of the device, it makes sense to model them as related records.

## The Sometimes-Component

When modelling variations of a device for instance, sometimes one device will integrate several components, while another keeps them separate. For
example some stereo systems are fully integrated, while others are composed of a separate amplifier, CD player, etc. The `Amplifier` part may be
included in either type of model without modification.

## The Lockdown

If some pieces of information in a part are more sensitive than the rest of the information in the same part, it makes sense to split that into 2
parts so that the two parts can be assigned different security permissions. For instance, the `Asset` part originally included information like model
and serial number as well as cost and procurement information. That forced us to restrict access to the asset part. When we extracted a `Financial`
part from it, we were able to keep tight control over the sensitive financial information, while making the necessary asset information available to
all who needed it.


