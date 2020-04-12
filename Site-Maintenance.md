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