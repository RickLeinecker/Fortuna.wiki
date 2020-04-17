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

## Maintaining The Server Database

Similar to maintaining your local database with MongoDB Compass, you can maintain the server database with it as well. Users with SSH access to the server can create an SSH tunnel from a local port on their computer to the port for the database.

In your bash console environment on your computer you run this command to do this (using `derp` example from Production Guide):
```
$ ssh -L LOCAL_PORT:localhost:DB_PORT derp@derp.com -f -N
```
Where `LOCAL_PORT` is an arbitrarily selected port on your computer, and `DB_PORT` is the port where your MongoDB is set up for on the server. The default port is `27017`.

Once that's done, you can connect to the DB on the server by making a connection in MongoDB Compass like this. In this example, `LOCAL_PORT` is `4321`:
![image](https://user-images.githubusercontent.com/24559442/79169977-f621fb80-7dbb-11ea-8097-9ab716a081ef.png)