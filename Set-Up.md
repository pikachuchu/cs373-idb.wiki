This page details out how to setup the project and deploy the website to a server on Rackspace.

## Creating Rackspace Server
You should be able to host the website on any server with python3 installed, but one of the requirements for the class was to host the website on a Rackspace server. A guide to creating the server can be found [here](http://everett-toews.github.io/rackspace-developer-doubleplusgood/presentation/#/server). Here's a brief outline of the steps we followed:

1. Create a developer account on [Rackspace.com](http://www.rackspace.com/). New accounts get $50 credit/month for a year.
2. Log in to https://mycloud.rackspace.com.
3. Click `Create server` and choose the Ubuntu 14.04 image.
4. Choose the `General Purpose` flavor.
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
1. Run `sudo apt-get install screen python3 python3-pip python-virtualenv` to install dependencies.
2. Clone the project with `git clone git@github.com:pikachuchu/cs373-idb.git`. Make sure to generate and add an ssh key to Github!
3. Navigate to the project directory: `cd cs373-idb`.
4. Set-up a python virtual environment with `virtualenv my-venv` followed by `source my-venv/bin/activate`.
5. Run `pip3 install flask`.

## Deploying the Website
Currently, we can only manually deploy to the website. Eventually, we should set-up an automatic deploy on commits to the master branch.

We are also using Gunicorn, a WSGI (Web Server Gateway Interface) HTTP Server that can be used to serve Flask applications. Since `app.run()` in Flask is only intended for development use, we encountered issues on connections no longer going through. [Here](http://flask.pocoo.org/docs/0.10/deploying/wsgi-standalone/) is a tutorial on how to use gunicorn.

Here are the steps for deploying the website for the first time:

1. Run `sudo ufw allow <port number>` to open up the port the website will be deployed to.
2. Start a screen session with `screen -S politician-hub-website`.
3. Run `pip3 install gunicorn`.
4. Run `sudo gunicorn -b 0.0.0.0:80 app:app`.
5. Navigate to <server-ip-address>:<port number> to view the website.
6. Detach the screen session with `Ctrl-a d`.

Here are the steps for redeploying the website:

1. Attach to the running screen session with `screen -r politician-hub-website`.
2. Kill the running app and get the latest changes with `git pull`.
3. Restart the app with `sudo gunicorn -b 0.0.0.0:80 app:app`.
4. Detach the screen session with `Ctrl-a d`.

## Setting up Namecheap Domain Name
We were able to get a free .me domain for a year from [Namecheap](https://www.namecheap.com/). After obtaining our desired domain, we had to add a DNS record to tie in the server's IP address to the domain. The address record type is A (Address), which "allows you to associate a host with an IPv4 address. The IP address that you use does not have to be on your network." (Source: [Namecheap Support](https://www.namecheap.com/support/knowledgebase/article.aspx/434/78/how-do-i-set-up-host-records-for-a-domain)). After adding the record, it took about 30 minutes for it to propagate.