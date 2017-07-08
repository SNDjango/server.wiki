## Installing SNDjango Docker container

### Prerequisites
Installed [Docker Engine](https://docs.docker.com/engine/installation/)


### Installation
Simply run the docker container we provide:  
`docker run -d --name=sndjango_core -p 8800:80 sndjango/sndjangocore`

The site should now be accessible through `localhost:8800`

### Rebuilding the image
Using the instructions above docker will download the image from [the docker hub](https://hub.docker.com/r/sndjango/sndjangocore/).  
If you want to build the image locally you can use the Dockerfile provided in this repository in the docker directory.
1. Navigate to the project root.  
2. `docker build -t sndjango/sndrebuild -f docker/Dockerfile .`