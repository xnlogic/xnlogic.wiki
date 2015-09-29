Role-based permissions allow you to define who (user or group) is allowed to do
what (create/read/update/delete/action) with elements of a given part.

Role-based permissions work as follows:

 1. Define part groups
    - Group related parts, and give them a meaningful name
 2. Define role groups (aka security groups)
    - Users can be associated with these groups.
 3. Associate role groups with part groups.
    That is, define which permissions (create/read/update/delete/action) a role group has to which parts.

The various groups and the association between them are all defined in `APP-HOME/lib/APP-NAME/permissions.rb`.
These concepts are best explained using a simple example ...

#### Step 1 - Define Part Groups

```ruby
# ...

module PartGroups

    def free_content
      Set [MyApp::ArticleSummary, MyApp::UserComment]
    end

    def paid_content
      Set [MyApp::FullArticle]
    end

    def confidential
      Set [MyApp::UserPersonalInfo]
    end

    # ...
end
```

#### Step 2 - Define Role Groups

```ruby
# ...
class RoleBasedPermissions
    # ...

    def groups
      # Map group name to human-readable group name.
      {
        guest:  'Guest',
        user:   'Registered User',
        author: 'Author',
        admin:  'Site Admin'
      }
    end

    # ...

```

#### Step 3 - Associate Roles Groups With Part Groups

```ruby
# ...
class RoleBasedPermissions
    # ...

    # Guests can read free content, but nothing else
    def guest(access)
      if access == :read_access
        free_content                 # `free_content` is one of the part group we defined
      else
        []
      end
    end

    # Registered users can read free and paid content.
    def user(access)
      if access == :read_access
        free_content + paid_content
      else
        []
      end
    end

    # Authors can create, read and update both types of content, free and paid.
    def author(access)
      case access
      when :read_access, :create_access, :update_access
        free_content + paid_content
      else
        []
      end
    end

    # Admins have all permissions to free, paid and confidential content.
    def admin(access)
      free_content + paid_content + confidential
    end

end
```

Let's break it down:

For each role group, we created a method that defines its permission.
 * The method has the same name as the group
 * It takes 1 argument, `access`.
   * The `access` argument is a symbol, can be one of `:create_access`, `:read_access`, `:update_access`, `:delete_access` and `:action_access`.
 * It returns a set of parts.



#### Additional Tips

 * Permissions are additive - A user can be associated with multiple role groups.
   * The user inherits all permissions of all groups.
   * If you run into many cases where a user needs only a subset of a certain role group, it is a sign that this role group should be broken into multiple, more granular role groups.
 * Groups can inherit permissions from one another.
