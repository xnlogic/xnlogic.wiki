XN leverages on its rich [data modeling](Data-Modeling) capabilities to create a flexible user & permission management system.

 * Allows you to define groups and users.
 * Granular control over access permissions - Different permissions are granted to users/groups, by part.
 * Built using xnlogic models and parts, which means that it is easily extensible.
 * Tested and used in production environments.

## Basic Concepts

The basic concepts are fairly simple:
 * There are 5 _permission_ types: `create`, `read`, `update`, `delete` and `action`.
 * Permissions are granted to _users_ and/or _groups_, per _part_.
 * This allows us to flexibly define _who_ (user/group) gets _which_ permission to _what_ part.
 * Also, users/groups can inherit permissions from other users/groups.

![XN Model High-Level Diagram](https://dl.dropboxusercontent.com/s/ahssf9s06k2e4tk/XN_model_high_level.png)

### Permission Types

The following table describes the five different permission types.

| Type | From | To   | Description |
| ---- | ---- | ---- | ----------- |
| `create` | user/group | part | The user/group can create that part. _NOTE:_ Parts can only be created as part of a model object. In order to create a model object, a user must have `create` permission to _all_ of the model's parts. |
| `read` | user/group | part | The user/group can read that part of any model object. |
| `update` | user/group | part | The user/group can update that part of any model object. |
| `delete` | user/group | part | TODO: Needs clarification |
| `action` | user/group | part | Allows the user/group to run actions that are defined in that part. |


### The Internals

 * `UserAccount` and `SecurityGroup` are the only two models that have a `Permission` part.
 * The `Permission` part's relations store the permission model (i.e. _who_ has _which_ permission to _what_ part).
 * The following relations (from `Permission` to `Part`s) define "_who_ has _which_ permission to _what_ part":
   * `create_access`, `read_access`, `update_access`, `delete_access` and `action_access`
 * The following relations (from `Permission` to other `Permission`s) define permission inheritance:
   * `inherit_create`, `inherit_read`, `inherit_update`, `inherit_delete` and `inherit_action` relations.

![XN Model More Detailed](https://dl.dropboxusercontent.com/s/sx56zihxvqe7tuz/XN_model_more_details.png)

The following table summarizes how these relations are used to define the permission model:

| From Model | Relation | To Model | Description |
| --------- | -------- | ------- | ----------- |
| UserAccount / SecurityGroup  | `<TYPE>_access` | Part | The user/group has `<TYPE>` permission to the part. |
| UserAccount / SecurityGroup | `inherit_<TYPE>` | UserAccount / SecurityGroup | The first (i.e. from) user/group inherits all `<TYPE>` permissions from the second (i.e. to) user/group.|

