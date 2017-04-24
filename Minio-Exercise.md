## Welcome to the Docker container tutorial wiki!

### For these exercises we would be utilizing a single Virtual Machine to introduce the power of Docker 

    ssh vm-ip-address.nip.io

The student-ids to use for this tutorial are student01, student02, student03 ...

Replace 99 with the ending two digits of the student id.


## NB! The next four steps up to and including 'Install Docker and extra packages' have already been completed and are for information only


### Add the GPG key
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

### Add an entry for the Docker repo
    sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

### Update package index
    sudo apt-get update

### Install Docker and extra packages (to support aufs)
    sudo apt-get install docker-ce linux-image-extra-$(uname -r) linux-image-extra-virtual


## Exercise 1 - Run the Minio container & front with nginx proxy

### Start the Minio container
    docker run -d --name student99 -v /home/student99:/export -e VIRTUAL_HOST=student99.vm-ip-address.nip.io -e VIRTUAL_PROTO=http minio/minio server /export 

### Start a Nginx reverse proxy to expose a port externally
    docker run -d --name proxy99 -v /var/run/docker.sock:/tmp/docker.sock:ro -p 9099:80 -e VIRTUAL_PORT=9000 jwilder/nginx-proxy

### Obtain the AccessKey and SecretKey to log onto Minio
    docker logs student99

### Log onto Minio server using the dynamic IP address
    http://student99.154.114.10.182.nip.io:9099/
