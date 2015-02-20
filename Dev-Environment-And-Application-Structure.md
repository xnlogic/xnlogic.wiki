## Command-line tools

| Command Name | Description |
| ------- | ----------- |
| `xn-console` | Start the IRB |
| `xn-server` | Start the local server |
| `xn-api` | Send a request to the local server and print response to the console.|
| `xn-api-auth` | Set the user/token that will be used by future calls to `xn-api` |


_Tip:_ In the console, type `xn-` and hit tab to see all available command-line tools.

**Note:** The server and IRB cannot run at the same time.    
**TODO 1:** Does this constraint apply to all graph engines? Neo4j only? Specific Neo4j version? Specific Neo4j setup (e.g. Embedded vs. Server)?    
**TODO 2:** `xn-console` and `xn-server` should check if the irb/server is already running, and print a user-friendly message, if it is.



## Environment variables

The following table lists some useful xnlogic-specific environment variables.

| Variable | Description |
| -------- | ----------- |
| `XN_APP` | The name of your application (i.e. The argument you passed to `xnlogic application`, when you first created the application). This variable is set automatically. |
| `XN_SERVER` | The address of the local API server. This variable gets set when you run the `xn-infra-admin` command, and gets used by the `xn-api` command. |
| `XN_TOKEN` | The auth token that will be used to access the local API server. This variable gets set when you run the `xn-infra-admin` command, and gets used by the `xn-api` command. |


_NOTE:_ `XN_APP` is currently `XN_CLIENT`, `XN_SERVER` is `LMSERVER` and `XN_TOKEN` is `LMTOKEN`.


## Directory Structure

The `$HOME` directory of the development VM contains the following directories/files:

 * `$XN_APP` - A directory containing your application code (mounted from the host machine).
   * `lib/$XN_APP/models.rb` - This where all of your models are defined.
   * `lib/$XN_APP/parts` - A directory containing the source files for all of your custom parts.
   * `lib/$XN_APP/permissions.rb` - This where all of your permissions are defined.
 * `xn.dev` - A directory containing various xnlogic command-line tools and useful scripts.



