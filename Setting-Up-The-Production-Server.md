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

## Take down server
To stop the containers, just type:
```
make stop-production
```
and that will stop all containers, and bring down the site.

## Certs

When in an un-stable production environment for testing, use the acme staging endpoint in the caddyfile to avoid being rate limited. 

In a stable production environment use the production endpoint

For development: https://acme-staging-v02.api.letsencrypt.org/directory

For production: https://acme-v02.api.letsencrypt.org/directory

## Logs

To see logs of running containers in the production environment first type:
```
docker ps
```
This will show a list of all running containers and their container IDs

Copy the container ID of the specific container and then type:
```
 docker container logs -f <containerID>
```

so for example if you wanted to check the logs of a container with ID 12345 you would type:
```
docker container logs -f 12345
```

This will show live logs of that container.

