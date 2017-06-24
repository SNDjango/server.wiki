## Installing SNDjango Docker container

### Prerequisites
Installed [https://docs.docker.com/engine/installation/](Docker Engine)

### Installation
First download and run the container:  
`docker run -d --name=sndjango_core -p 8800:80 sndjango/sndjangocore`  

Run the setup script:  
`docker exec -it sndjango_core /root/install/setup.sh`