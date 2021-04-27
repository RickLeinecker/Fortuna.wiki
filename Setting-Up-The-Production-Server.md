# Deployment

## For now, we have made a special branch named deploy25 for deployment only. Do not delete this branch!

Once all pull requests have been merged into the master branch, checkout to deploy25 using:
```
git checkout deploy25
```

Then in the root Fortuna project folder, type:
```
make copy-files
```
These files will then be copied over to the droplet that hosts the site (credentials for the droplet are in the project google drive)

After the files have fully been copied over, ssh into the droplet by typing:
```
make ssh
```

Once in the droplet, build the docker images by typing:
```
make build-production
```

Once the images have built, type:
```
make run-production
```

The site should now be live.

## Note:
For now you will see the logs for the containers after running the images so you will need to just close the terminal instead of pressing ctrl+c to get back to your own terminal. The -d flag needs to be added in the right place within the docker command in the make file. Leaving this note up for now until its added. After its added, you can just type ```exit``` in the droplet to exit the droplet.


