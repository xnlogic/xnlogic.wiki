On the VM, start the server:

```
➜  ~  xn-server
```

You should see the following output (with `YOUR_APP` replaced by your application's name):

```
Recreating YOUR_APP_admin_1...
Recreating YOUR_APP_datomicfree_1...
Recreating YOUR_APP_api_1...
Recreating YOUR_APP_auth_1...
Recreating YOUR_APP_dev_1...
Initiated server boot for dev

Use the docker-compose tool from the ~/YOUR_APP directory to
manage your running containers.

Key commands:
  docker-compose ps       - show running containers
  docker-compose stop dev - shut down the dev server
  docker-compose logs dev - show the dev log
  docker-compose logs     - show all container logs

       Name                      Command               State                    Ports
-------------------------------------------------------------------------------------------------------
YOUR_APP_admin_1         /bin/sh -c puma -b tcp://0 ...   Up      80/tcp
YOUR_APP_api_1           /entrypoint.sh                   Up      8080/tcp
YOUR_APP_auth_1          /app/script/entrypoint.sh        Up      80/tcp
YOUR_APP_datomicfree_1   /bin/sh -c /usr/share/dato ...   Up      4334/tcp, 4335/tcp, 4336/tcp
YOUR_APP_dev_1           /bin/sh -c dockerize -temp ...   Up      0.0.0.0:443->443/tcp, 0.0.0.0:80->80/tcp
```

 > __TIP:__ Don't forget to `cd ~/YOUR_APP` before running `docker-compose` commands. 


You can now open your web browser (on the host machine) at one of the following addresses:
 * [http://192.168.168.168](http://192.168.168.168) - __TODO:__ What is this page?
 * [http://192.168.168.168/users](http://192.168.168.168/users) - User management web application. __TODO:__ Where are the email/pass configured?      
   If this is the first time you are running your application, you probably want to start here and create a new user.


----

## Containers

The different components of the XN framework run inside Docker containers.

| Name | Description |
| ---- | ----------- |
| `api`     | API server |
| `datomic` | History Graph (Datomic) | 
| `admin`   | XN application, responsible for authorization |
| `auth`    | Ruby application, used for authentication |
| `dev`     | __TODO:__ What exactly is in this container? |


### Running commands inside a container

In some cases, you may want to run a command inside one of the containers. 
You can do that from the VM.

 - Syntax

   ```
   on CONTAINER_NAME COMMAND
   ```
 - Example:

   ```
   on api bundle update
   ```
   (running `bundle update` on the `api` container)


## Scripts

Your XN application contains a `script` folder with a number of useful scripts:

 * `script/server`      
   * Start/restart the API server.
   * This command will start/restart all 5 containers.
   * The `xn-server` command is an alias to this script.
 * `script/console`     
   * Start an interactive XN console.
   * This will command will start a new `api` container, and start the `datomic` container (in case it wasn't already started). 
   * The `xn-console` command is an alias to this script.   
 * `script/bundle`
   * Rebuild all dependencies for your application API application (both Ruby and Java dependencies).
   * Useful for periodic minor updates.
   * To rebuild dependencies from scratch, remove the `vendor/bundle` and `vendor/jars` directory, then run `script/build api` instead of this command.
 * `script/version`
   * An internal tool used by scripts to get the version number from your application. You can update your version number in `lib/YOUR_APP/version.rb`
 * `script/build [CONTAINER-NAME]`
   * See your docker-compose.yml file for container names. The default containers that can be built are api, nginx, and auth.
   * Build the specified container.
   * If the container is currently running, it will be stopped.
   * If no container is specified, then the api containers will be built.
