The following models are defined automatically by the XN framework.     
_Notice:_ Models are defined under the `PacerModel::Model` namespace, and parts are defined under the `PacerModel::Extensions` namespace.

| Model | Parts |
| ----- | ----- |
| `user_account`       | [`M`](#m), [`Record`](#record), [`Permission`](#permission), [`User`](#user) |
| `security_group`     | [`M`](#m), [`Record`](#record), [`Permission`](#permission), [`Group`](#group) |
| `security_token`     | [`M`](#m), [`Record`](#record), [`Token`](#token) |
| `part`               | [`M`](#m), [`Record`](#record), [`Part`](#part) |
| `from_relationship`  | [`M`](#m), [`Record`](#record), `Relationship`, `IncomingRelationship` |
| `to_relationship`    | [`M`](#m), [`Record`](#record), `Relationship`, `OutgoingRelationship` |
| `transaction_detail` | [`M`](#m), [`Record`](#record), `TransactionDetail` |
| `job_result`         | [`M`](#m), [`Record`](#record), `Job` |


## Parts

#### `M`

Contains information about the containing model object.

| Module: | PacerModel::Extensions::M | 
|-------|----|
| __Properties:__ | `model_name` |

 * Common to all model objects in the graph.

#### `Record`

| Module: | PacerModel::Extensions::Record  |  |
|-------|----|--------|
| __Properties:__ | `name`, `description`, `created_at` | |
| __Relations:__ | `cloned_from` | To one `Record` |
| | `clones` | From many `Record`s |
| | `external_record` | From many `ExternalRecord`s |

 * Common functionality across every model in the system.

#### `Permission`

| Module: | PacerModel::Extensions::Permission  |  |
|-------|----|--------|
| __Properties:__ | `locked` | |
| __Relations:__ | `create_access`, `read_access`, `update_access`, `delete_access`, `action_access` | To many `Part`s |
| | `inherit_create`, `inherit_read`, `inherit_update`, `inherit_delete`, `inherit_action` | To many `Permission`s |

#### `User`

| Module: | PacerModel::Extensions::User | | 
|-------|----|--------|
| __Properties:__ | `name`, `email` | |
| __Relations:__ | `tokens` | From many `Token`s |
| | `transaction_details` | To many `TransactionDetail`s |


#### `Group`

| Module: | PacerModel::Extensions::Group | | 
|-------|----|--------|
| __Properties:__ | `key`, `name` | |


#### `Token`

| Module: | PacerModel::Extensions::Token | |  
|-------|----|--------|
| __Properties:__ | `client_name`, `token_value`, `expires` | |
| __Relations:__ | `user` | To one `User` |

#### `Part`

| Module: | PacerModel::Extensions::Part | |
|-------|----|--------|
| __Properties:__ | `name`, `path`, `key`, `missing` | |
| __Relations:__ | `create_access`, `read_access`, `update_access`, `delete_access`, `action_access` | From many `Permission`s |




