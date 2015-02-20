The easiest way to start developing an application with xnlogic is by using our pre-configured dev machine.

## Requirements

In order to run the dev machine image, you will need the following software installed on your machine:
 * [Vagrant](https://www.vagrantup.com/) (1.7.x and above)
 * One (or more) of the following [Vagrant providers](https://docs.vagrantup.com/v2/getting-started/providers.html):
   * [VirtualBox](https://www.virtualbox.org/) 
   * [VMWare Fusion](http://www.vmware.com/products/fusion)

_Note:_ If you test xnlogic with other providers, we would [love to hear about it](mailto:us@xnlogic.com). 

----

## First Steps

#### Step 1 - Install command-line tools

   ```sh
   ~$ gem install xnlogic
   ```

#### Step 2 - Create an application

   ```sh
   ~$ xnlogic application foo --key my_xn_user:password
   ```

This command will do the following:
 * Create a directory `foo` containing starter-code for your new xnlogic application.
 * Initialize a Git repo, rooted at `foo`.
 * Add all files in `foo` to the local repo (without committing them).

#### Step 3 - Start the dev VM

```sh
~$ cd foo
~/foo $ xnlogic up
```

#### Step 4 - Connect to the dev VM

```sh
~/foo $ xnlogic ssh
```

----

## The Common Development Process

<br />
![Common Dev Process](img/xn_dev_process.png)
<br />

Most of your development work will revolve around [modeling your data](Data-Modeling).    
Therefore, the common development process is:

 1. Make changes to the application code, on the host machine, using your favorite IDE/editor.
 2. Test the changes, on the VM, using the IRB.
 3. (Optional) Commit changes to the local repo.
 4. Repeat

Once you are done working on your data model, you can start the xnlogic server on the VM, and start interacting with data via the REST API.

For more details, see [[Dev Environment And Application Structure]]