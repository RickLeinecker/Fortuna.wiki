# Introduction

Hello there!

This section of the wiki will briefly instruct how to set up your development environment for Fortuna.

**_Some General Notes:_**
* **I'll only be describing the general setup from the Windows with WSL perspective.** In the event future groups are using other utilities external to the codebase (i.e. Docker) you will need to add instructions specific to that yourselves.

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

## Log into MongoDb Atlas
Use the credentials stored in the Fortuna google drive to access the development database and the production database: https://www.mongodb.com/cloud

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

# Install Docker
1. Install docker by going to Docker Desktop for Mac and Windows | Docker or using the command-line
```
2. Make sure the proper .env files are in the frontend folder and the backend folder
```
3. Once the docker daemon is running, in the root fortuna folder type in: docker-compose up –build
```
4. Go to localhost:3000 and the site should be up and running
```

## For the Environment Variables

As you know, we store important environment variables in a `.env` file that is only accessible by direct contributors to the project. It's time to bring that file from your computer to the `Fortuna/` directory in your computer.

The most recent file should be in the project's Google Drive, under Development Files. Download that file and place it in the Fortuna/ directory of your local repository.

# Importing or Exporting Database Data

We used [MongoDB Compass](https://www.mongodb.com/products/compass) to Import/Export/Edit our local database as well as the one in production (See [[Site Maintenance|Site Maintenance]]).

The most recent database dumps are on the project's Google Drive.