This page details out how to setup the project and deploy the website to a server on Rackspace.

## Creating Rackspace Server
You should be able to host the website on any server with python3 installed, but one of the requirements for the class was to host the website on a Rackspace server. A guide to creating the server can be found [here](http://everett-toews.github.io/rackspace-developer-doubleplusgood/presentation/#/server). Here's a brief outline of the steps we followed:

1. Create a developer account on [Rackspace.com](http://www.rackspace.com/). New accounts get $50 credit/month for a year.
2. Log in to https://mycloud.rackspace.com.
3. Click `Create server` and choose the Ubuntu 14.04 image.
4. Choose the "General Purpose" flavor.
5. Add an ssh key.
6. Start the server.

After the server has been created:

1. Log into the server with `ssh -i .ssh/id_rsa root@my.server.ipv4.address`.
2. Run the following commands to secure the server:

    - `wget https://raw.githubusercontent.com/everett-toews/rackspace-developer-doubleplusgood/gh-pages/scripts/secure.sh`
    - `chmod u+x secure.sh`
    - `./secure.sh <non-root username>`

3. Log out and log back in as the non-root user.

## Setting up the Project