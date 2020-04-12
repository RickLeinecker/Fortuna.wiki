# Introduction

Welcome!

This section of the wiki deals with setting up the Fortuna project on a server for you to host on and access on the Internet. As of writing this wiki, currently v1.0 is being hosted on a **Digital Ocean droplet using using Ubuntu Linux v18.04**, so this guide is going to be more tailored towards setting up a new droplet with that Linux distro and hosting it there. However, I feel that the more general sections will still be useful for everyone.

**_The only thing I would recommend_** is to be familiar with running commands on the Linux environment, but I'll do as much as I can to make this guide as easy as possible so that you don't necessarily need to be.

**_Some general notes:_**
* **I'll be making things as generic as possible, I feel it is pretty straightforward when it comes to what you can customize yourself when it comes to naming, passwords and other things.**
* **While I say I'll make it as easy as possible to follow, _this isn't a complete comprehensive guide to do everything_. I know myself, and as this drags on, I'll likely get lazier and less detailed. I'll put links where I can to different sites, as well as link my resources at the bottom, but some things will require a bit of searching on your part too (or within the linked resources) :)**

# Table of Contents

This page will be divided into the following sections:
* [[Initial Server Setup|Setting Up The Production Server#Initial Server Setup]]
* [[Setting Up Production Environment|Setting Up The Production Server#Setting Up Production Environment]]
* [[Building Fortuna On The Server|Setting Up The Production Server#Building Fortuna On the Server]]
* [[Serving Fortuna|Setting Up The Production Server#Serving Fortuna]]
* [[Maintenance|Setting Up The Production Server#Maintenance]]

# Initial Server Setup

Yes! Deployment time! Time to host the website! Exciting, right! I bet it is.

**So there are a couple of things that should be already done before going on to the initial server setup:**
* You should have already have the Digital Ocean droplet created (typically done together with your sponsor).
  * I recommend having the initial `root` password sent via email then changing it to something good upon initial login. We will be creating a non-root account and setting up the password/SSH key authentication for that account later in this guide. 
* Have your **server's IP address** (given to you on your droplet creation).
* A domain name that redirects to your server's IP address.
* Have the `root` password you replace the initial `root` password (see first bullet) with.
* **A way to SSH into your server.**
  * This really depends on the environment you're developing on. So typically you'll use a console environment to do this. Off the top of my head you can use the following based on your Operating System:
    * **Linux:** Search Terminal or press `CTRL+ALT+T`.
    * **macOS:** Search Terminal
    * **Windows:** You have a couple of options:
      * **Windows Subsystem for Linux (WSL):** General installation instructions [here](https://wsl-guide.kennethreitz.org/en/latest/installation.html). I'll put a tailored set of instructions in the [[Development Environment Setup|Setting Up Your Development Environment]] page of the wiki. Assuming it's installed, search `bash` or type `bash` on the command prompt.
      * **Git for Windows:** Git for Windows provides a small bash environment tailored for Git, which you can use for some Linux processes like SSH.
      * **PuTTY:** An open-source SSH client for Windows. General guide for it is [here](https://www.digitalocean.com/docs/droplets/how-to/connect-with-ssh/putty/).

## Logging In As `root`

**Note:** From here on out, I'll be typing commands in the form `$ COMMAND`, all you'll need to do is type out `COMMAND`. `$` is there to just represent the terminal.  

To log onto the server, you need to have the **server's IP address**. Depending on if you're logging on for the first time, you'll also need the **initial root password** or **the one you updated it to**.

If you are not already connected to the server, using your console environment (depending on OS), use the following command:
```
$ ssh root@SERVER_IP_OR_DOMAIN_NAME
```
Replace `SERVER_IP_OR_DOMAIN_NAME` with your server's IP address, or if you have a domain name (e.g. domain.com) that redirects to your server's IP address, you can use that instead.

If a warning appears about host authenticity appears, just accept it. The connection will then ask for your password for the `root` account. Use that to login. If this is the first time you're logging into the server (i.e. maybe using the initial `root` password from the email) you may be prompted to change the `root` password.

## Create a New User

The first thing we should do now is make a non-root user to use for any future logins. It's not that using `root` directly is bad, it's just that with it's unrestricted nature, you might do something unintentionally while configuring the server that might break the droplet. Don't worry, we'll give it all the necessary `root` powers to do things that might need any escalated privileges.

This guide will use the account named `derp`, but you can use whatever you want. So create your new user like this:
```
$ adduser derp
```

You will be prompted with a few questions, like setting its password and whatnot. Fill out any additional information as you please, but really the most important thing is setting a strong password for it.

## Endowing the New User With `root` Powers

Now that you have your `derp` user, you might need to do some tasks that require escalated privileges. So to enable your user to do so, we will set up `derp` as a "superuser". To do so, we will add `derp` to the **sudo** group. This will allow `derp` to use the `sudo` command before any command that requires superuser privileges.

As the `root` user, use the following command to bless `derp` with the powers of Greysku- I mean, `root`:
```
$ usermod -aG sudo derp
```

**Note:** From this point on, until the sections where I explicitly say you're logged in as `derp`, I'll be writing commands assuming you're still on `root`. If you already logged on `derp`, you can run them by just placing `sudo` before the commands.

## Setting Up a Basic Firewall

Ubuntu 18.04 servers use `ufw` to set up a firewall so that only certain connections are allowed in and out.

You can see what applications are available to be registered to the firewall by typing:
```
$ ufw app list
```

Starting out you'll get likely get this result:
```
Available applications:
  OpenSSH
```

So we need to allow OpenSSH on the firewall to allow any SSH connections in the future after enabling the firewall. Do this by typing:
```
$ ufw allow OpenSSH
```

Lastly, enable the firewall by typing:
```
$ ufw enable
```
If there are any prompts asking for confirmation, confirm them.

You can see that OpenSSH is allowed on the firewall by typing:
```
$ ufw status
```

And you'll get something similar to this:
```
Status: active

To                         Action      From
--                         ------      ----
OpenSSH                    ALLOW       Anywhere
OpenSSH (v6)               ALLOW       Anywhere (v6)
```
Alright! Now time to attempt to SSH as `derp`!

## SSH To The Server As Your New User

This should be familiar at this point (if not, shame on you 😞). Open up a new terminal and attempt to SSH to the server as `derp`:
```
$ ssh derp@SERVER_IP_OR_DOMAIN_NAME
```

If you make the initial connection, you should be prompted with your password. Enter that and you should be logged in. Remember if you run a `COMMAND` that requires superuser privileges you type `sudo` before it like this:
```
$ sudo COMMAND
```

With this, you shouldn't need to be logged in as `root` to do any more things, and later commands will be written as if you're logged in as `derp`. Close the terminal where you're logged in as `root`, and continue on as `derp` unless specified otherwise. Keep a strong password for `root` in handy just in case anything bad happens to `derp`.

## (Optional): Set Up Login To New User Using SSH Authentication

This is optional as you can continue on this guide with a password login, but a recommendation that I would put out is to setup your SSH connection with the `derp` account using SSH authentication. It's just an extra layer of security so that even if your `derp` password is leaked, the server will still restrict SSH connections to the `derp` account. 

As this process is an optional step, I'll just link a general guide to it [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-1804).

_**With that, you have completed the initial server set up! Praise the Sun!**_ **\O/**

# Setting Up Production Environment

Now that your server is set up, we need to configure the server's environment to support building the Fortuna project. As of v1.0 this project is utilizes the MERN stack (MongoDB, Express.js, React, and Node.js). We'll also need to get the repository itself from Github. So the initial things that we need to get started will be:
* MongoDB
* Node.js
* Git

## Prep Steps

Before installing anything new, it's always a good thing to make sure the server is updated with the latest general and security updates. You can do this by typing:
```
$ sudo apt update && sudo apt upgrade
``` 
You will be prompted to authenticate using your account password. (You'll only need to re-authenticate once in a while after the first time (in that login session) you do a command requiring `sudo`) If any confirmations also occur, confirm them.

It's recommended to do this whenever you log in to the server. Sounds tedious/annoying right? Don't worry, I'll have steps later to set up automatic updates for the server, you lazy couch potato. 😝

## Installing Git

The first thing really should be to install Git if it isn't already present:
```
sudo apt install git
```
Accept any confirmations that might occur. Quick and easy instructions, right? Trust me, the next one is a bit longer than this.

## Installing MongoDB

The following instructions are shortened from the guide [here](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/) from MongoDB's website.

Import the public key for MongoDB so the `apt` package manager can use it:
```
$ wget -qO - https://www.mongodb.org/static/pgp/server-4.2.asc | sudo apt-key add -
```

**If you run into an error where the server whines that `gnupg` isn't installed**, install `gnupg` below, then try the above command again:
```
$ sudo apt install gnupg
```

Run this command to add the repository list for MongoDB:
```
$ echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.2.list
```

Then update the local package database:
```
$ sudo apt update
```

Then install MongoDB with this command. the `-y` tag skips asking for your confirmation to install:
```
$ sudo apt install -y mongodb-org
```

After MongoDB is installed, you can start the `mongod` process (yeah I know not `mongodb`, go figure):
```
$ sudo systemctl start mongod
```

**If for some reason it failed with the following prompt:**
```
Failed to start mongod.service: Unit mongod.service not found.
```
Run this command, then try the above command again:
```
$ sudo systemctl daemon-reload
```

Quickly verify that MongoDB is running:
```
$ sudo systemctl status mongod
```
You should see in the output that is says that it is running.

At this point, whenever the server restarts, you'll need to manually turn on the MongoDB server. This is annoying, so enable it to start up on its own on reboot:
```
$ sudo systemctl enable mongod
```

Finally, confirm that you can access the `mongo` shell:
```
$ mongo
```
Press `CTRL+C` to exit the shell.

### Troubleshooting
You may or may not run into issues like these when initially using or trying to see the status of MongoDB. I'll link the two I ran into initially here:
* [Failed to unlink socket file](https://mkyong.com/mongodb/mongodb-failed-to-unlink-socket-file-tmpmongodb-27017/) 
* [No `/data/db` folder](https://stackoverflow.com/questions/7948789/mongod-complains-that-there-is-no-data-db-folder)

## Installing Node.js

Instructions here are simplified from the ones [here](https://github.com/nodesource/distributions/blob/master/README.md) in the NodeSource Node.js repository. This installation contains both the Node.js execution environment as well as the Node Package Manager (NPM), so you don't need to install them separately.

Grab the installation file from NodeSource (as of this Wiki entry, v13.x is the most recent, use whatever major update is the most recent from NodeSource):
```
$ curl -sL https://deb.nodesource.com/setup_13.x | sudo -E bash -
```

If for some reason you don't have `curl`, install `curl`, then do the above line again:
```
$ sudo apt install curl
```

Install Node.js:
```
sudo apt install nodejs
```
Accept any confirmations if they come up.

Install Build-Essential Tools. Typically this is an optional thing to do, but some NPM packages in Fortuna require this to install correctly:
```
sudo apt install -y build-essential
```

Lastly, confirm that Node.js and NPM are installed by checking their versions:
```
$ node -v
```
If `node` didn't work, try `nodejs`, forgot which one to use. 🤷 
```
$ npm -v
```

_**With that the general production environment is set up! Huzzah!!!!**_ 🍻 

# Building Fortuna On the Server

Now that the supporting environment has been laid out, it's time to bring the repository to the server!

## Bring the Fortuna Repository Onto the Server

When logged in as `derp` and in your `/home/derp` directory, you can bring the repository in one of two ways:

Via HTTPS (Requires GitHub credentials when prompted):
```
$ git clone https://github.com/RickLeinecker/Fortuna.git
```
Via SSH (Requires some configuration. Github Help page [here](https://help.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh).):
```
$ git clone git@github.com:RickLeinecker/Fortuna.git
```

Navigate into the `Fortuna/` directory and confirm all the items are present like in the repository:
```
$ cd Fortuna
```

## Upload Environment Variable Settings Into Server

As you know, we store important environment variables in a `.env` file that is only accessible by direct contributors to the project. It's time to upload that file from your computer to the `Fortuna/` directory in the server.

Open a new console environment (like one you would use to SSH to the server) and run the following command:
```
$ scp -r /path/to/.env derp@SERVER_IP_OR_DOMAIN_NAME:/home/derp/Fortuna
```
`/path/to/.env` is the file path to wherever your `.env` file is on your computer.

Once you send the file over, confirm that the file is in the `Fortuna/` directory on the other console that's logged onto `derp` and in the `/home/derp/Fortuna` directory:
```
$ ls -alF
```
Close the console you used to `scp` the file if you see it's on the server.

## Build Fortuna and Test the Express Server and MongoDB Connection

While in the `Fortuna/` directory, install the NPM packages:
```
$ npm i
```

Afterwards, build the project:
```
$ npm run build
```

Then build the compacted version of the front-end:
```
$ npm run deploy
```

Test if the Express server runs and a MongoDB connection is established.
```
$ node lib/backend/server.js
```
Press `CTRL+C` when you confirm it's running and connected.

_**Woooooo Fortuna is built and runs! We're almost there!!!**_

# Serving Fortuna

Now that Fortuna is built and the back-end is connecting and running correctly, it's time to configure the server to serve Fortuna as a fully fledged website!

## Installing the Nginx Reverse Proxy

Fortuna uses Nginx as a reverse proxy when hosting. It serves as that extra layer of obfuscation so that externally you don't know exactly where the front-end and back-end are being accessed. These installation instructions are a simplified version of the ones [here](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-18-04).

Update the local package index and install Nginx. Note the separate `$` mean do these as separate command entries.
```
$ sudo apt update
$ sudo apt install nginx
```

When you install Nginx, you can see new firewall profiles are available when look at the list again:
```
$ sudo ufw app list
```
You then see:
```
Available applications:
  Nginx Full
  Nginx HTTP
  Nginx HTTPS
  OpenSSH
```

Adjust the firewall to initially accept HTTP traffic:
```
$ sudo ufw allow 'Nginx HTTP'
```

If you check the status of `ufw`:
```
$ sudo ufw status
```
You'll see it's applied:
```
Status: active

To                         Action      From
--                         ------      ----
OpenSSH                    ALLOW       Anywhere                  
Nginx HTTP                 ALLOW       Anywhere                  
OpenSSH (v6)               ALLOW       Anywhere (v6)             
Nginx HTTP (v6)            ALLOW       Anywhere (v6)
```

Confirm Nginx is running:
```
$ sudo systemctl status nginx
```
You should see something like this:
```
● nginx.service - A high performance web server and a reverse proxy server
   Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
   Active: active (running) since Fri 2018-04-20 16:08:19 UTC; 3 days ago
     Docs: man:nginx(8)
 Main PID: 2369 (nginx)
    Tasks: 2 (limit: 1153)
   CGroup: /system.slice/nginx.service
           ├─2369 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
           └─2380 nginx: worker process
```

Now if you go to this URL in a browser:
```
http://SERVER_IP
```
You should see the default Nginx landing page
![Nginx Landing Page](https://cdn.wp.nginx.com/wp-content/uploads/2014/01/welcome-screen-e1450116630667.png)

### Set Up Server Block

Now we set up a server block for our domain. You should have a domain name that redirects to the server's IP at this point. The steps here will be using a fake domain called `derp.com`, so be sure to replace these instances with the domain name you are using.

First make a directory for `derp.com` as follows:
```
$ sudo mkdir -p /var/www/derp.com/html
```

Next assign ownership of the directory with the `$USER` environment variable:
```
$ sudo chown -R $USER:$USER /var/www/derp.com/html
```

Create a sample `index.html` page using `nano` or your desired console editor.
```
$ nano /var/www/derp.com/html/index.html
```

Add the following sample code into this file:
```html
<html>
    <head>
        <title>Welcome to derp.com!</title>
    </head>
    <body>
        <h1>Success!  The derp.com server block is working!</h1>
    </body>
</html>
```
Save and close the file when you are finished.

Create a new configuration file for the domain:
```
$ sudo nano /etc/nginx/sites-available/derp.com
```

Paste the following configuration block. It's similar to the default one:
```
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        root /var/www/derp.com/html;
        index index.html index.htm index.nginx-debian.html;

        server_name derp.com www.derp.com;

        location / {
                try_files $uri $uri/ =404;
        }
}
```
Be sure you've been updating all the `derp.com`s with your domain name.

With the `default_server` settings in the config file, our server block will interfere with the default one. Therefore, delete the current default symbolic link:
```
$ sudo rm /etc/nginx/sites-enabled/default
```

Now enable our configuration by making a link to `sites-enabled`:
```
$ sudo ln -s /etc/nginx/sites-available/derp.com /etc/nginx/sites-enabled/
```

To avoid a possible hash bucket memory problem, go this file:
```
$ sudo nano /etc/nginx/nginx.conf
```
And remove the `#` from this line:
```
...
http {
    ...
    server_names_hash_bucket_size 64;
    ...
}
...
```
Save and close the file when you are finished.

Next, test to see if there are any errors in any Nginx config files:
```
$ sudo nginx -t
```
Fix any files that cause any errors.

Lastly, restart Nginx:
```
$ sudo systemctl restart nginx
```

Now when you go to:
```
http://derp.com
```
You'll see the HTML from the file you made earlier.

### Secure Nginx with Let's Encrypt SSL Certificate

This will enable us to encrypt our traffic with HTTPS and have that nice 🔒 or Verified indication for our site in browsers. Instructions are simplified from [here](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-18-04). Certbot will give our site our first certificate and automatically renew it when needed.

Add the repository for Certbot:
```
$ sudo add-apt-repository ppa:certbot/certbot
```
Accept any confirmations that come up.

Install Certbot's Nginx package:
```
$ sudo apt install python-certbot-nginx
```

Ensure the server block file for `derp.com` has the right server_name's:
```
$ sudo nano /etc/nginx/sites-available/derp.com
```
Check the `server_name` field for `derp.com` and `www.derp.com`.

Now, update the firewall to allow HTTPS traffic. We have to remove the the rule for HTTP traffic and add the new rule:
```
$ sudo ufw allow 'Nginx Full'
$ sudo ufw delete 'Nginx HTTP'
```

When you check the status:
```
$ sudo ufw status
```
It should look like this now:
```
Status: active

To                         Action      From
--                         ------      ----
OpenSSH                    ALLOW       Anywhere
Nginx Full                 ALLOW       Anywhere
OpenSSH (v6)               ALLOW       Anywhere (v6)
Nginx Full (v6)            ALLOW       Anywhere (v6)
```

Now it's time to get our certificate! Use Certbot with its Nginx plugin for all names we want to certificate to be valid for. In this case they are `derp.com` and `www.derp.com`:
```
$ sudo certbot --nginx -d derp.com -d www.derp.com
```
If this is the first time you're running `certbot`, you'll be asked to enter an email address and agree to the TOS. After `certbot` runs some challenges to confirm that you are who you are, you will be asked to configure your HTTPS settings:
```
Please choose whether or not to redirect HTTP traffic to HTTPS, removing HTTP access.
-------------------------------------------------------------------------------
1: No redirect - Make no further changes to the webserver configuration.
2: Redirect - Make all requests redirect to secure HTTPS access. Choose this for
new sites, or if you're confident your site works on HTTPS. You can undo this
change by editing your web server's configuration.
-------------------------------------------------------------------------------
Select the appropriate number [1-2] then [enter] (press 'c' to cancel):
```
Choose `2` to redirect all traffic to HTTPS and Press `ENTER`.

Your certificates will then be downloaded, installed, and loaded. You can try to reload your website now at:
```
https://derp.com 
OR
https://www.derp.com
```
And you should run into the HTML that you made earlier. You'll also should see the beautiful, pristine 🔒 signifying a secure website. 😭

Lastly, we need to check if the auto renewal of `certbot` works:
```
sudo certbot renew --dry-run
```
Confirm it completes successfully.

## Serving Fortuna Through the Nginx Reverse Proxy

So now that we have the reverse proxy set up, for what it's worth, technically there is a wall between Fortuna and the dark, dank meme that is the Internet. So now in order to have us interact with it, we have to have Fortuna interact with Nginx and it'll interact with the Internet in Fortuna's stead.

So to do this, we need the help of two more NPM packages, which will be installed globally:
* serve
* pm2

`pm2` is a process manager for Node.js processes that make it easy for them to be enabled on startup, while `serve` works hand in hand with the compact build made by `npm run deploy` so that the front-end is served. 

So what will happen is that running `/home/derp/Fortuna/lib/backend/server.js` and `serve -s /home/derp/Fortuna/build` will be packed into a `pm2` process that is then enabled on startup with `systemctl`. Then we'll need to do a final edit to the Nginx server block to enable the `pm2` process to interact with the Internet. 

Let's get started!

Install the `pm2`and `serve` NPM packages globally:
```
$ sudo npm i -g pm2
$ sudo npm i -g serve
```
You may be asked for your password for `derp`, as this is an escalated command.

**Note:** I forgot if the `pm2` commands required `sudo`, so if they do, you know what to do.

If you aren't in the `Fortuna` directory, go to it now:
```
$ cd ~/Fortuna
```

Lets first use `pm2 start` to run `server.js` in the background.
```
$ pm2 start lib/backend/server.js
```
This adds the Express application to the PM2 process list and it will look similar to this:
```
[PM2] Spawning PM2 daemon with pm2_home=/home/derp/.pm2
[PM2] PM2 Successfully daemonized
[PM2] Starting /home/derp/Fortuna/lib/backend/server.js in fork_mode (1 instance)
[PM2] Done.
┌──────────┬────┬──────┬──────┬────────┬─────────┬────────┬─────┬───────────┬───────┬──────────┐
│ App name │ id │ mode │ pid  │ status │ restart │ uptime │ cpu │ mem       │ user  │ watching │
├──────────┼────┼──────┼──────┼────────┼─────────┼────────┼─────┼───────────┼───────┼──────────┤
│ server   │ 0  │ fork │ 1338 │ online │ 0       │ 0s     │ 0%  │ 23.0 MB   │ derp  │ disabled │
└──────────┴────┴──────┴──────┴────────┴─────────┴────────┴─────┴───────────┴───────┴──────────┘
 Use `pm2 show <id|name>` to get more details about an app
```

Now we add our compact React front-end in the `build/` directory that we made **_centuries ago_**:
```
$ pm2 serve -s build/
```
This will be added below the server listing as a second process.

Applications running under PM2 will be restarted automatically if it crashes or is killed. However it would be nice if this group of processes can start on a reboot. We can do this by using:
```
$ pm2 startup systemd
```

You'll get something similar to this (copied this from an example):
```
[PM2] Init System found: systemd
[PM2] To setup the Startup Script, copy/paste the following command:
sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup systemd -u sammy --hp /home/sammy
```
What you'll need to do is take that last line with the `sudo` and run that line. It'll look different in your case. This creates a process that you can reference in `systemctl` called `pm2-derp`, where `derp` is instead your user's name.

Lastly, save the PM2 process list and the environments with it:
```
$ pm2 save
```

You have now created a systemd unit that runs a `pm2` instance for your user on boot. This `pm2` instance then runs `/home/derp/Fortuna/lib/backend/server.js` and `serve -s /home/derp/Fortuna/build/`.

Ensure that the process is enabled to start on its own on reboot:
```
$ sudo systemctl enable pm2-derp
```
Also ensure that it's running correctly:
```
$ sudo systemctl status pm2-derp
```
Confirm it's running without errors.

The last thing we need to do is configure the Nginx server block to use the `pm2` processes. Go to the server block file:
```
$ sudo nano /etc/nginx/sites-available/derp.com
```
Your file will look similar to below, but it got changed a bit due to implementing `certbot`, but the general structure is the same:
```
server {
        root /var/www/derp.com/html;

        index index.html index.htm index.nginx-debian.html;

        server_name derp.com www.fortunacombat.com;

        location / {
                try_files $uri $uri/ =404;
        }

    listen [::]:443 ssl ipv6only=on; # managed by Certbot
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/fortunacombat.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/fortunacombat.com/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
}

server {
    if ($host = www.derp.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    if ($host = derp.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


        listen 80 default_server;
        listen [::]:80 default_server;

        server_name derp.com www.derp.com;
    return 404; # managed by Certbot
}
```
You'll have to add to the file. I'll explain the things you add:
```
upstream react_upstream {
        server 127.0.0.1:5000;
        keepalive 64;
}
```
This defines the place where the `server` PM2 process is serving the compact React front-end.
```
        location / {
                # try_files $uri $uri/ =404;
                proxy_pass http://react_upstream/;
        }

        location /api {
                proxy_pass: http://localhost:API_PORT
        }
```
Here we comment out the `try_files` line so it doesn't try to send the HTML we made **_even more centuries ago_** as a response to going to our domain on the browser. We replace this with a `proxy_pass` that goes to the `react_upstream` which is serving the React front-end. We also add another `location` for anything that hits `derp.com/api` to get forwarded to `localhost:API_PORT`. `API_PORT` in this case is the number version of the similarly named environment variable in the `.env` file.

As a result the whole file with edits should look like this or similar: 
```
upstream react_upstream {
        server 127.0.0.1:5000;
        keepalive 64;
}
server {
        root /var/www/derp.com/html;

        index index.html index.htm index.nginx-debian.html;

        server_name derp.com www.fortunacombat.com;

        location / {
                # try_files $uri $uri/ =404;
                proxy_pass http://react_upstream/;
        }

        location /api {
                proxy_pass: http://localhost:API_PORT
        }

    listen [::]:443 ssl ipv6only=on; # managed by Certbot
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/fortunacombat.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/fortunacombat.com/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
}

server {
    if ($host = www.derp.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    if ($host = derp.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


        listen 80 default_server;
        listen [::]:80 default_server;

        server_name derp.com www.derp.com;
    return 404; # managed by Certbot
}
```
Save the file then exit `nano`.

Check if any configurations have errors:
```
$ sudo nginx -t
```
Confirm that it passes.

Lastly, reload the `nginx` service:
```
$ sudo systemctl reload nginx
```

Now, confirm when you go to either:
```
derp.com
OR
www.derp.com
```
That you can see the served Fortuna front-end and you can interact with the site.

_**If you're able to: Congratulations! You've successfully set up the server and deployed Fortuna!**_

# Maintenence

This section just has a couple of things that I've included/or wanted to include when it comes to maintaining the server.

## Automatic Updates

With v1.0 on the droplet, currently there is automatic updates for the server that happen on a daily basis. The guide I followed for that is [here](https://libre-software.net/ubuntu-automatic-updates/).

## General Repository Updates

Something that I regret is not being able to include some automated update of the repository on the server. I've looked into it and it seems pretty straightforward. So I'm sure it's possible.

I was going to do something similar to [this](https://medium.com/better-programming/how-to-automatically-deploy-from-github-to-server-using-webhook-79f837dcc4f4), but as it's nearing the end of the semester it wouldn't really be important to do.

## Site Maintenance Page

Yeah I know, it's pretty random, but hey, if you're doing some sort of full scale updating of the application, you don't want people to hit the application right? Also you'd rather have something more professional than some Nginx error page when it's not available. 

So remember the `index.html` you had for the server block in `/var/www/derp.com/html`? This is the time to use it! Customize it as you wish to express how maintenancey (yeah I know it isn't a word) your site is being! Then to get things rolling you do the following steps:

1. Update the `derp.com` server block. Uncomment the line for trying files and comment the line for the `react_upstream`:
```
...
server {
        ...
        try_files $uri $uri/ =404;  <== Remove the comment from this line
        #proxy_pass http://react_upstream/; <== Comment this line       
}
...
```

2. Stop the PM2 process that is serving the `react_upstream` and the Express API server/MongoDB connection.
```
$ sudo systemctl stop pm2-derp
```

3. Check the Nginx configs for any errors, then reload Nginx:
```
$ sudo nginx -t
$ sudo systemctl reload nginx
```

Lastly, go to:
```
derp.com
OR
www.derp.com
```
And confirm the `index.html` is being hit. That's all! Then just remember to do the reverse when bringing the site back up after updating it!