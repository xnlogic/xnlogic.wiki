XN allows you to define two types of permissions:

 1. [Role-based permissions](#role-based-permission)
    * Define role groups and associate them with parts to indicate access permissions.
    * Users are associated with role groups and inherit their permissions.
    * The permission is set at the type-level.        
      That is, users of _role X_ have permissions to elements with _part Y_.
 2. [Record-level permissions](#record-level-permissions)
    * Results (i.e. routes) are passed through a custom filter method.
    * The permission is set at the record-level.
      That is, we filter an element based on its properties and relations.



## Role-Based Permission

Role-based permissions in XN work as follows:

 1. Define part groups - Sets of parts with a meaningful names.
 2. Define role groups - Sets of meaningful role names
 3. Associate role groups with part groups           
    Define which permissions (create/read/update/delete/action) a role group has to which part groups.

The various groups and the association between them are all defined in `APP-HOME/lib/APP-NAME/permissions.rb`.        

These concepts can best be explained using a simple hypothetical example ...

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


#### Tips for role-based permission

 * Permissions are additive - A user can be associated with multiple role groups.
   * The user inherits all permissions of all groups.
   * If you run into many cases where a user needs only a subset of a certain role group, it is a sign that this role group should be broken into multiple, more granular role groups.
 * Groups can inherit permissions from one another.
  

## Record-Level Permissions

Role-based permissions are very flexible, but they don't cover all scenarios.          
For example: An author should _not_ have `:update_access` to another author's articles.

Record-level permissions give you much more granular control - They allow you to define permissions based on an actual record (i.e. graph vertex), not just based on its type.

Continuing our hypothetical example, let's see how we would ensure that authors can only update their own articles.


```ruby
# ...
module FullArticle
    # ...

    api_security_routes :only_my_articles

    # ...

    module Route

      def only_my_articles(context)
        if context.method == :update or context.method == :delete
            self.lookahead {|article| article.author.is(context.current_user) }
        else
            self
        end
      end

    # ...
```

Let's break it down:

 * We are defining the record-level permissions for the `FullArticle` part.        
   All code changes are in the part definition.
 * `api_security_routes :only_my_articles` indicates that we want to apply record-level permission to results containing `FullArticle` parts.
   * We will filter results using a method called `only_my_articles`.
   * The API will call `only_my_articles` on a route, before returning it to the user.
 * `only_my_articles` is a route-extension method (i.e. defined in the `Route` module).
   * Takes one argument, a context object
   * `self` is a route (of `FullArticle` items)
   * Returns a route (of `FullArticle` items)
 * If you look into the `only_my_articles` method, you can see that:
   * It uses `context.method`, since we are interested in filtering only `:update` and `:delete` requests.
   * We then filter each article using a lookahead:        
     * Follow the `author` relationship (for the sake of this example, let's assume it exists)
     * Keep only those articles whose author is `context.current_user`.
