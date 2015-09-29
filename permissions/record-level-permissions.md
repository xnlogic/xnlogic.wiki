Record-level permissions provide more granularity than role-based permissions.

For example, consider the following scenario (in some hypothetical application) - An author should _not_ be allowed to update/delete someone else's articles.

The scenario above cannot be supported by role-based permission - An author may or may not have `:update` and `:delete` permissions to an article. The permission is determined based on the article's properties and relations (not just its type).

#### Example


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

 * The code is written in the `FullArticle` part definition.
 * `api_security_routes :only_my_articles` indicates that we want to apply record-level permissions to results containing `FullArticle` parts.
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
