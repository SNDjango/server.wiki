## Installing SNDjango Docker container

### Prerequisites
Installed [Docker Engine](https://docs.docker.com/engine/installation/)


### Installation
First download and start the container:  
`docker run -d --name=sndjango_core -p 8800:80 sndjango/sndjangocore`  

Run the setup script:  
`docker exec -it sndjango_core /root/install/setup.sh`  

The site should now be accessible through `localhost:8800`

### Rebuilding the image
Using the instructions above docker will download the image from [the docker hub](https://hub.docker.com/r/sndjango/sndjangocore/).  
If you want to build the image locally you can use the Dockerfile provided in this repository in the docker directory.
1. Navigate to the docker directory.  
2. `docker build --no-cache=true -t resndjango/sndjangocore .`
3. `docker run -d --name=re_sndjango_core -p 8800:80 resndjango/sndjangocore`  
4. `docker exec -it re_sndjango_core /root/install/setup.sh`