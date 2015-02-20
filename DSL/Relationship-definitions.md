Relationships in XN are represented as edges in the graph.     
Since edges are directed, we need to specify the direction of the relation. We can specify four types of relations:
 * One to one
 * One to Many
 * Many to one
 * Many to Many

## Basic Example

```
module User
  # ...
  to_many :Message
end

module Message
  # ...
  from_one :User
end
```

In the example above, we declared a one-to-many relation between Users and Messages.
Note that we must declare the related part as a symbol, to avoid circular dependencies.
Let's see how we might use this relation.

Get a single user's messages
```
g.v(User).first.messages
```

Get a single message's user
```
g.v(Message).first.user
```

Before we move on, let's see exactly what happened here.
 * In the `User` module, we have declared `to_many :Message`.
 * XN automatically extends the `User` part (i.e. every vertex that is wrapped with a `User` extension) with a `messages` method.
   * The name of the method is determined by converting the related part's name to lower-case (and changing CamelCase to underscore_separated_words)
   * Notice that, since a user has a relation to many messages, XN defines the method `messages` and not `message`.
 * On the other hand, since a message has a relation to one user, XN extends the `Message` part with a `user` method.

We can follow relations from a route (i.e. collection of elements), not just a single element.    
For example, getting messages from all users.
```
g.v(User).messages
```
Or, getting users from all messages
```
g.v(Message).users
```

#### Plural inflection

Notice that in the second example, we use the plural version `users`, instead of `user`. That is because `g.v(Message)` is a route, that possibly contains multiple messages, so we expect to get a 

The table below summarizes the way XN uses relation definition to extend elements and routes.

| Relation | Method Name (for a vertex) | Method Name (for a route) |
| -------- | -------------------------- | ------------------------- |
| `to_many :RelatedPart` | `related_parts` | `related_parts` | 
| `to_one :RelatedPart` | `related_part` | `related_parts` | 


## Named Relations

What if we want to have different relations between users and messages?     
For example, we want to maintain a relation between a user and the messages they posted, 
but we may also want to maintain a relation between a user and the messages they liked.     
As you might expect, XN lets you define a name for each relation.

Let's update our example ...
```
module User
  # ...
  to_many :Message, to: :posted
  to_many :Message, to: :liked
  
end

module Message
  # ...
  from_one :User, to: :posted
  from_many :Message, to: :liked
end
```

The `to` argument is used by XN to match the to-relation with the corresponding from-relation.

In this case, we do not want XN to inflect plural form on the generated method names, so we can do the following:
```
ActiveSupport::Inflector.inflections do |inflect|
    inflect.uncountable 'posted'
    inflect.uncountable 'liked'
end
```

Let's see how we can use our named relations.
```
# Get a single user
u = g.v(User).first
# Get all messages posted by u
u.posted
# Get all users who liked a message that was posted by u
u.posted.liked.uniq
# Get all of the message that they posted
u.posted.liked.uniq.posted
```

There is one problem with the code above - Using the same name for the from-relation and the to-relation is not ideal. Let's fix this problem.

```
module User
  # ...
  to_many :Message, to: :posted
  to_many :Message, to: :liked
  
end

module Message
  # ...
  from_one :User, to: :posted, from: posted_by
  from_many :Message, to: :liked, from: liked_by
end
```

Notice that XN still needs to be able to match a to-relation with the corresponding from-relation, and it uses the `to` argument for that. The `from` argument is just a convenient alias.     
With this change, our example from before becomes
```
u.posted.liked_by.uniq.posted
```
Here are a few other example.
```
# Messages that were liked by someone who liked one of u's posts
u.posted.liked_by.uniq.liked
# Messages that were liked by someone who posted a message that u likes
u.liked.posted_by.liked
# Users who liked a message that u likes
u.liked.liked_by.uniq
```
