## Let’s go ahead and install Node.js
Let’s proceed with an installation of the latest version of Node at the moment which is Node 8.9.1.

    $ curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -

Now that we have added the NodeSource package repository, we can move on and install Node.js!

    $ sudo apt install nodejs

We can then test and see what version of Node we are running and launch the Node REPL:

    $ node -v
    v8.9.1
    $ node
    > 1 + 3
    4

