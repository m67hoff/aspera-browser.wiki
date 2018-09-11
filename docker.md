## Install and run Docker Image
#### :wrench: Beta version: docu and setup currently under work!

todo: create docu

https://hub.docker.com/r/mhoff/asperabrowser/

### run image 
```

docker run -d -p 4400:8888 -p 44344:44344 --name asperabrowser -v asperabrowserconfig:/opt/asperabrowser/etc mhoff/asperabrowser
docker exec -it -u root asperabrowser /bin/bash # attach bash
docker logs -f  asperabrowser  # show logs
docker run --rm mhoff/asperabrowser asperabrowser -v  # show internal version

```


