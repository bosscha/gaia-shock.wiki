# Docker

Using the [Docker](docker.com) container technology **Extra** and subsequent scripts can be accessed.

If you want to recreate the docker image the [Dockerfile](https://github.com/bosscha/gaia-shock/tree/master/scripts/Dockerfile) is provided.

Alternatively the docker image can be retrieved using:
```
docker push bosscha/gaia
```

Here are some examples to use the docker images from the [aliases](https://github.com/bosscha/gaia-shock/tree/master/scripts/alias.sh) provided
```
getgaia -f "M23" --resolv --rad 1.5
extra ./M23-1.5deg.vot --tail -o
```
**Note** : some issues possible with privileges...