# Introduction

Welcome!

This section of the wiki deals with setting up the Fortuna project on a server for you to host on and access on the Internet. As of writing this wiki, currently v1.0 is being hosted on a **Digital Ocean droplet using using Ubuntu Linux v18.04**, so this guide is going to be more tailored towards setting up a new droplet with that Linux distro and hosting it there. However, I feel that the more general sections will still be useful for everyone.

**_The only thing I would recommend_** is to be familiar with running commands on the Linux environment, but I'll do as much as I can to make this guide as easy as possible so that you don't necessarily need to be.

**_Some general notes:_**
* **I'll be making things as generic as possible, I feel it is pretty straightforward when it comes to what you can customize yourself when it comes to naming, passwords and other things.**
* **While I say I'll make it as easy as possible to follow, _this isn't a complete comprehensive guide to do everything_. I know myself, and as this drags on, I'll likely get lazier and less detailed. I'll put links where I can to different sites, as well as link my resources at the bottom, but some things will require a bit of searching on your part too (or within the linked resources) :)**

# Table of Contents

This page will be divided into the following sections:



# Initial Server Setup

Yes! Deployment time! Time to host the website! Exciting, right! I bet it is.

**So there are a couple of things that should be already done before going on:**
* You should have already have the Digital Ocean droplet created (typically done together with your sponsor).
  * I recommend having the initial `root` password sent via email then changing it to something good upon initial login. We will be creating a non-root account and setting up the password/SSH key authentication for that account later in this guide. 
* Have your **server's IP address** (given to you on your droplet creation).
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

If you are not already connected to the server, using your console environment (depending on OS), use the following command (substitute `SERVER_IP` with your server's IP address):
```
$ ssh root@SERVER_IP
```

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
$ ssh derp@SERVER_IP
```

If you make the initial connection, you should be prompted with your password. Enter that and you should be logged in. Remember if you run a `COMMAND` that requires superuser privileges you type `sudo` before it like this:
```
$ sudo COMMAND
```

With this, you shouldn't need to be logged in as `root` to do any more things, and later commands will be written as if you're logged in as `derp`. Close the terminal where you're logged in as `root`, and continue on as `derp` unless specified otherwise. Keep a strong password for `root` in handy just in case anything bad happens to `derp`.

## (Optional): Set Up Login To New User Using SSH Authentication

This is optional as you can continue on this guide with a password login, but a recommendation that I would put out is to setup your SSH connection with the `derp` account using SSH authentication. It's just an extra layer of security so that even if your `derp` password is leaked, the server will still restrict SSH connections to the `derp` account. 

As this process is an optional step, I'll just link a general guide to it [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-1804).

### With that, you have completed the initial server set up! Praise the Sun! \O/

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

### With that the general production environment is set up! Huzzah!!!! 🍻 