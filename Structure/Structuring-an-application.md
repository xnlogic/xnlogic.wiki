An XN application is structured by combining **parts** together into **models**. By structuring an application in this way, we can still get all of
the benefits of an optimally designed class inheritance hierarchy, plus considerable flexibility to structure our data model in ways that would be
impossible with simple class inheritance. Because records can be referenced by **part**, by **multiple parts**, or by **model**, we can perform
queries across all of the relevant data to us, even if it cuts across many different types of models.

## Modelling with Parts

I will use [Lightmesh]'s datacenter management domain as the inspiration of my examples[<sup>1</sup>](#f1). First, let's look at how we can create a variety of models by
simply combining part types:

|             | Server | Blade Server | VM | Rack |
|-------------|--------|--------------|----|------|
| Server      | X | X | X |   |
| Asset       | X | X | X | X |
| Rackable    | X |   |   |   |
| Blade       |   | X |   |   | 
| VM          |   |   | X |   | 
| Rack        |   |   |   | X |

Now that we have assembled some models, let's see how we can use them. First, we can request data by specific model and get its related software:

```
get /model/blade_server/rel/software
```

That can be useful, but often you need more flexibility. For instance, to find all software running on all of the devices in our datacenter, it would
be a lot of work to get a list of all server device models, then query each one individually and finally combine the results on the client side. In
addition, we would have to be careful not to introduce a subtle bug by hard-coding the list of server model types, which may change as new types of
devices are introduced in the future. It would be better to simply query all servers for their software. By structuring your app the XN way, we can do
that easily:

```
get /is/server/rel/software
```

Using the same model, we can also look at it from other angles. Here we query for the vm host of all vms, and the decommission date for all assets:

```
get /is/vm/rel/vm_host
```

```
get /is/asset/properties/decommision_date
```

#### Model-specific logic is still possible

A common pattern that quickly emerged in the design of Lightmesh is visible in the bottom few rows of the table above. We can see that, at least for
the Blade Server, VM, and Rack models, (if we assume that there is are no variations on these types) we have created parts that contain business logic
specific to them. We thereby have access any benefits of model-specific logic without needing to have any actual logic defined on the model itself.
That is fortunate, because it is in fact impossible to define model specific logic in any other way. By forcing the logic in the system to be defined
in a consistent way, we ensure that the benefits of the XN data modelling approach are not lost in data modelling mistakes or "quick fixes" applied
outside of the regular system.

#### When must you use models?

For a part to be used in your application, it must be part of at least one model. In the API, models **must** be used when creating records. They also
must be used when running actions against records. All other operations work with either parts or models interchangeably.

#### Changing models

The API provides a simple to change the model of a record. When the model is changed, any data associated with parts that are no longer present is no
longer accessible via the API, but that data is not deleted either.



<a name="f1" />
<sub>
1. If you are using [Lightmesh], please do not use these examples as documentation for the Lightmesh API. Examples may be simplified to convey a point
   and not be precisely as implemented.
</sub>

[Lightmesh]: http://lightmesh.com

