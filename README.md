###### Memo

# Local web development with DDEV servers

Web development involves servers, either as a development goal or as an example to develop clients against.

In either case easy integration as well as isolation against accidental influences are important. Using virtual machines implemented with [Containerization](https://en.wikipedia.org/wiki/Containerization_(computing)) has been made popular and efficient by [Docker](https://www.docker.com/), and [DDEV](https://ddev.com/) steps in to do the heavy lifting of Docker setups.

Note that DDEV servers are created and controlled from the command line.


## DDEV: not only PHP-based CMS

Despite advertising itself for ["PHP development environments"](https://ddev.com/#:~:text=PHP,environments), DDEV also explicitly suggests itself e.g. for [defining a Node.js server](https://docs.ddev.com/en/stable/users/quickstart/#nodejs-nodejs-web-server) (confusingly listed under ["CMS Quickstarts"](https://docs.ddev.com/en/stable/users/quickstart/)). In fact you can use for any kind of [web server](https://en.wikipedia.org/wiki/Web_server).



## Working directory, config directory, root directory, and server: Creating, starting and maintaining

A DDEV server consists, so to say, of a working directory containing a root directory that will be served and a config directory that defines the kind of server to use, and the server itself as that what lives in Docker containers and images.

You begin with creating a working directory, then in this create the config directory and the root directory, and, given these, start the server, i.e. instruct DDEV to (re)create and start a Docker environment according to your config directory to serve your root directory. Note that the config directory is always named ".ddev" and will be created automatically by DDEV's "config" command (see [below](#create-server)).

You do not have to touch the Docker environment by yourself at any point.

Maintaining served contents happens in your defined root directory. Changing the server configuration or even deleting the server has no influence on your contents in the root directory or your working directory in general. Deleting the server also does not mean to delete the config directory, deleting the server just means to delete the Docker environment created by DDEV according to your config directory. You can create the same server again with this config directory.

Note that possible SQL databases are part of the server, not of your working directory. Therefore DDEV will prompt you to dump databases before deleting a server. Be aware that DDEV is not meant for real data storage, databases in DDEV are rather meant to simulate real storage servers for developing code that accesses such real servers.

DDEV has no option to delete your working directory what makes some sense, but also means that you have to be aware to not delete a directory that may contain active DDEV config and root directories.



## Create a "plain" PHP server

PHP is not only the most widespread kind of server to implement CMS and E-Commerce  but also an easy solution for dedicated testing backends, so starting with a "bare bones" HTTP with PHP makes sense - so much sense that DDEV's [config type](https://docs.ddev.com/en/stable/users/configuration/config/#type) "php" is just an alias for a "generic" server ([see below](#create-a-generic-server)), i.e. any type of server created by DDEV will contain PHP.



## Create a generic server

A generic server is unopionated regarding what and how to do with it, but contains many standard tools that usually come into play sooner or later, e.g.

  * Git
  * SSH
  * Apache
  * Nginx
  * PHP
  * Composer
  * Node.js
  * npm
  * yarn

### Create server

> Note: Check first if a working directory with the same name already exists, DDEV may overwrite the contained config directory

*Line separation with "\\" for clarity, "\\" is understood by the command line*

* With defaults = **including SQL database**
  ```
    working_directory="ddev-test"
    root_directory="public"
    server=$working_directory
    mkdir $working_directory
    cd $working_directory
    ddev config \
      --project-name $server \
      --project-type generic \
      --docroot $root_directory
  ```

* **Without SQL database**
  ```
    working_directory="ddev-test"
    root_directory="public"
    server=$working_directory
    mkdir $working_directory
    cd $working_directory
    ddev config \
      --project-name $server \
      --project-type generic \
      --docroot $root_directory \
      --omit-containers db
  ```

### Check server list

Check if the server was added successfully to DDEV's server list  (initial "STATUS" is "stopped"):

  * by "list" command
    ```
      ddev list
    ```

  * in DDEV's [interactive terminal dashboard.](https://docs.ddev.com/en/stable/users/usage/cli/#interactive-dashboard)
    ```
      ddev
    ```



## Start / stop a server

Every server registered in DDEV's list ([see above](#check-server-list)) can be started from anywhere on the system

  * by "start" command
    ```
      server="ddev-test"
      ddev start $server
    ```

  * in DDEV's [interactive terminal dashboard](https://docs.ddev.com/en/stable/users/usage/cli/#interactive-dashboard) by "s" or by "l" directly launched into a browser
    ```
      ddev
    ```

and on the same way stopped

  * by "stop" command
    ```
      server="ddev-test"
      ddev stop $server
    ```

  * in DDEV's [interactive terminal dashboard.](https://docs.ddev.com/en/stable/users/usage/cli/#interactive-dashboard)
    ```
      ddev
    ```


## Working with DDEV servers

Principally like this:
  * Go to [the defined root directory](#create-server)
  * Manipulate content like
    ```
      echo "A simplest test" > index.html
    ```

DDEV offers a SSH to enter a [known server](#check-server-list) from anywhere and work inside of it:

  * ```
      server="ddev-test"
      ddev ssh $server
    ```

Inside SSH you work with the tooling and environment available in the server
  * ```
      echo "DDEV server $(hostname) supporting $(git --version)"
      # e.g. => `DDEV server ddev-test-web supporting git version 2.47.3`
    ```

and outside SSH you work with the tooling and environment available on your machine
  * ```
      echo "Machine $(hostname) supporting $(git --version)"
      # e.g. => `Machine joedoe-dev supporting git version 2.43.0`
    ```

but stuff created in the file system is available identically inside and outside SSH
  * ```
      echo "DDEV server $(hostname): last Git commit: $(git log --oneline -1)"
      # e.g. => `DDEV server ddev-test-web: last Git commit: 3835715 wip`
    ```
  * ```
      echo "Machine $(hostname): last Git commit: $(git log --oneline -1)"
      # e.g. => `Machine joedoe-dev: last Git commit: 3835715 wip`
    ```




## Deleting DDEV servers

> See above: [Working directory, config directory, root directory, and server](#working-directory-config-directory-root-directory-and-server-creating-starting-and-maintaining)


### server

Working directory, config directory, root directory keep untouched

  * Without saving dumps for given SQL databases
  ```
    server="ddev-test"
    ddev delete -O $server
  ```
  * With saving dumps for given SQL databases in the config directory (i.e. ".ddev/db_snapshots/")
  ```
    server="ddev-test"
    ddev delete $server
  ```

### root directory

  * Should be deleted [together with the whole working directory](#working-directory)
  * Not to confuse with resetting the root directory by deleting its contents


### config directory

  * Should be deleted [together with the whole working directory](#working-directory)
  * To change config just overwrite it by "ddev config" ([see above](#create-server))
  * **Be aware that the config directory may contain database dumps** ([see above](#server))


### working directory

  * **[delete server first](#server)**
  * use [gio](https://man.archlinux.org/man/gio.1) or something comparable to safely move to trash instead of erroneously delete wrong stuff
    ```
      working_directory="ddev-test"
      gio trash $working_directory
    ```

