## Role Based Permission

Role based permission in XN works as follows:

 1. Define part groups
    - A part group is just a set of XN parts 
    - Groups have meaningful names (meaningful in your domain)
 2. Define role groups
    - Formally, a role group maps a `<role-group-name, permission-type>` pair to a set of parts.      
      The mapping indicates that `role-group-name` has `permission-type` to the set of parts

To make sense of it, let's start with a simple hypothetical example.      
Role-based permissions are defined in `APP-HOME/lib/APP-NAME/permissions.rb`.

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

 * For each role group, we create a method that defines its permission.
   * The method has the same name as the group
   * Takes 1 argument, `access`.
   * The `access` argument is a symbol, can be one of `:create_access`, `:read_access`, `:update_access`, `:delete_access` and `:action_access`.
   * Returns a set of parts.             
     The role group (that we are defining) has `access` permission to all parts in the set.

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


#### Tips for role based permission

 * Permissions are additive - A user can be associated with multiple role groups.
   * The user inherits all permissions of all groups.
   * If you run into many cases where a user needs only a subset of a certain role group, it is a sign that this role group should be broken into multiple, more granular role groups.
 * Groups can inherit permissions from one another.
  
   