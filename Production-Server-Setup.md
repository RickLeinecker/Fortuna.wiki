Welcome!

This section of the wiki deals with setting up the Fortuna project on a server for you to host on and access on the Internet. As of writing this wiki, currently v1.0 is being hosted on a **Digital Ocean droplet using using Ubuntu Linux v18.04**, so this guide is going to be more tailored towards setting up a new droplet and hosting it there. However, I feel that the more general sections will still be useful for everyone.

**_The only thing I would recommend_** is to be familiar with running commands on the Linux environment, but I'll do as much as I can to make this guide as easy as possible so that you don't necessarily need to be.

**_Some general notes:_**
* **I'll be making things as generic as possible, I feel it is pretty straightforward when it comes to what you can customize yourself when it comes to naming, passwords and other things.**
* **While I say I'll make it as easy as possible to follow, _this isn't a complete comprehensive guide to do everything_. I know myself, and as this drags on, I'll likely get lazier and less detailed. I'll put links where I can to different sites, as well as link my resources at the bottom, but some things will require a bit of searching on your part too (or within the linked resources) :)**

# Table of Contents

This page will be divided into the following sections:



## Initial Server Setup

Yes! Deployment time! Time to host the website! Exciting, right! I bet it is.

**So there are a couple of things that should be already done before going on:**
* You should have already have the Digital Ocean droplet created (typically done together with your sponsor).
  * I recommend having the initial `root` password sent via email then changing it to something good upon initial login. We will be creating a non-root account and setting up the password/SSH key authentication for that account later in this guide. 
* Have your **server's IP address** (given to you on your droplet creation).
* Have the `root` password you replace the initial `root` password (see first bullet) with.
* **A way to SSH into your server.**
  * This really depends on the environment you're developing on. So typically you'll use a command line to do this. Off the top of my head you can use the following based on your Operating System:
    * **Linux:** Search Terminal or press `CTRL+ALT+T`.
    * **macOS:** Search Terminal
    * **Windows:** You have a couple of options:
      * **Windows Subsystem for Linux (WSL):** General installation instructions [here](https://wsl-guide.kennethreitz.org/en/latest/installation.html). I'll put a tailored set of instructions in the [[Development Environment Setup|Setting Up Your Development Environment]] page of the wiki. Assuming it's installed, search `bash` or type `bash` on the command prompt.
      * **Git for Windows:** Git for Windows provides a small bash environment tailored for Git, which you can use for some Linux processes like SSH.
      * **PuTTY:** An open-source SSH client for Windows. General guide for it is [here](https://www.digitalocean.com/docs/droplets/how-to/connect-with-ssh/putty/).