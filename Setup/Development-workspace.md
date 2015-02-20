To simplify support, enhance security and provide a consistent development environment across desktop platforms, XN Logic provides a development VM
that comes preconfigured.

## Starting the Development Server

## Running in the IRB Console

Because embedded Neo4j graph databases can't be opened by more than one process at a time, the IRB console can not be run while the Development Server
is running.

...

#### Reloading code after making changes

#### Limitations of code reloading



## Testing


## Troubleshooting

#### Hung console on exit

When exiting console, sometimes it will give a message like `Terminating 2 actors` and just hang. Bypassing this problem is a simple 2 step process:
First, press `Ctrl+z`. You should now see the following:

```
^Z
[1]+  Stopped                 bundle exec irb -r gemname
```
The 1 in square brackets is the process number. The command below may need to be edited to reflect a different process number. If we send it the
TERMinate message twice using the `kill` utility, it will cleanly shut down the process:

```bash
kill -TERM %1; kill -TERM %1
```

Wait a moment and just press enter again, and you should see:

```
[1]+  Exit 143                bundle exec irb -r gemname
```
