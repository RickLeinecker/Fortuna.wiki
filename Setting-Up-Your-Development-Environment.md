# Introduction

Hello there!

This section of the wiki will briefly instruct how to set up your development environment for Fortuna.

**_Some General Notes:_**
* **I'll only be describing the general setup from the Windows with WSL perspective.** In the event future groups are using other utilities external to the codebase (i.e. Docker) you will need to add instructions specific to that yourselves.
* **_As always, this isn't a complete comprehensive guide to do everything._** I'll be going through things quickly as if you are familiar with them. If there are things that require a bit more detail, I'll likely be lazy and include links, or just name them out specifically so you can search for material on it yourself.

# Table of Contents
* [[Initial Setups|Setting Up Your Development Environment#Initial Setups]]
* [[Setting Up Fortuna|Setting Up Your Development Environment#Setting Up Fortuna Locally]]
* [[Running Fortuna|Setting Up Your Development Environment#Run Fortuna Locally]]
* [[Importing or Exporting Database Data|Setting Up Your Development Environment#Importing or Exporting Database Data]]

# Initial Setups

## Install Windows Sub-System For Linux

When developing Fortuna on a Windows OS environment, using WSL will provide the Linux environment required to run Fortuna.

Link to general instructions: https://docs.microsoft.com/en-us/windows/wsl/install-win10

Make sure you're using the 18.04 version when you choose what instance to install from the Microsoft Store. I'm not sure at this point how much the 20.04 version has compatibility wise, but that can be something someone can attempt to do if they want. (You can brag about that as an improvement 😆)

**_Note: From here on out, these instructions will be assuming you're running them on your WSL Instance_**

## Update Your Instance

Likely when you installed your WSL instance, it isn't exactly up to date, so just do that first before installing anything:
```
$ sudo apt update && sudo apt upgrade
```
You will be prompted to authenticate using your account password. (You'll only need to re-authenticate once in a while after the first time (in that login session) you do a command requiring `sudo`) If any confirmations also occur, confirm them.

## Install Git
The first thing really should be to install Git if it isn't already present:
```
$ sudo apt install git
```

## Install MongoDB
To install this, just follow the instructions to install MongoDB Community Edition for your version of Linux: https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/#install-mongodb-community-edition

You can just copy and paste the commands from there.

The only steps you really need to follow are **Steps 1-3, 4 (Don't do optional step)**

You can start it by typing this command:
```
$ sudo service mongod start
```

If it you get a [fail] response the first time, try it again, and see if you get an [OK] response that time. Then you can check if you can access the mongoDB shell by typing:
```
$ mongo
```

**Note:** Not sure if it will be the case for you, but when I remember this, I had to always start up mongoDB again when I turn on my machine from being (completely) off. That might resolve a problem when you try to go straight to running the project when turning on your PC if the project can't find your local db.

### Troubleshooting
You may or may not run into issues like these when initially using or trying to see the status of MongoDB. I'll link the two I ran into initially here:
* [Failed to unlink socket file](https://mkyong.com/mongodb/mongodb-failed-to-unlink-socket-file-tmpmongodb-27017/) 
* [No `/data/db` folder](https://stackoverflow.com/questions/7948789/mongod-complains-that-there-is-no-data-db-folder)

## Install Node.js

Since it's likely that versions will have changed since reading this, instructions are [here](https://github.com/nodesource/distributions/blob/master/README.md) in the NodeSource Node.js repository. This installation contains both the Node.js execution environment as well as the Node Package Manager (NPM), so you don't need to install them separately.

Just choose your OS, in this case, Ubuntu and whatever version you all chose to use. As for the Node version, you all decide on what one to use, but on the safe side, either you all go for the most recent version or the most stable version.

# Setting Up Fortuna Locally

## Bring the Fortuna Repository To Your Machine

On WSL, you can clone the repo one of two ways:

Via HTTPS (Requires GitHub credentials when prompted):
```
$ git clone https://github.com/RickLeinecker/Fortuna.git
```
Via SSH (Requires some configuration. Github Help page [here](https://help.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh).):
```
$ git clone git@github.com:RickLeinecker/Fortuna.git
```

**Random Note for those using SSH:** using SSH with Git from your WSL is **different** than from your Windows environment. In other words you need to have a SSH key specifically for your WSL instance.

Navigate into the `Fortuna/` directory and confirm all the items are present like in the repository:
```
$ cd Fortuna
```

## Put Environment Variable Settings In Local Fortuna

As you know, we store important environment variables in a `.env` file that is only accessible by direct contributors to the project. It's time to bring that file from your computer to the `Fortuna/` directory in your computer.

The most recent file should be in the project's Google Drive, under Development Files. Download that file and place it in the Fortuna/ directory of your local repository.

## Build Fortuna and Test the Express Server and MongoDB Connection

While in the `Fortuna/` directory, install the NPM packages:
```
$ npm i
```

Afterwards, build the project:
```
$ npm run build
```

Test if the Express server runs and a MongoDB connection is established.
```
$ node lib/backend/server.js
```
Press `CTRL+C` when you confirm it's running and connected.

# Run Fortuna Locally

To run the project locally you'll need two WSL windows/tabs open.

Run the development backend command on one window/tab:
```
$ npm run devserver
```

Run the front-end command on the other window/tab:
```
$ npm start
```

Your default browser should open a tab to localhost:3000 and the local site should load.

# Importing or Exporting Database Data

We used [MongoDB Compass](https://www.mongodb.com/products/compass) to Import/Export/Edit our local database as well as the one in production (See [[Site Maintenance|Site Maintenance]]).

The most recent database dumps are on the project's Google Drive.