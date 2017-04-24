``## Welcome to the Docker container tutorial wiki!

### For these exercises we would be utilizing a single Virtual Machine to introduce the power of Docker 

    **ssh vm-ip-address.nip.io**

The student-ids to use for this tutorial are student01, student02, student03 ...

Replace _XX_ with the ending two digits of the student id.


## NB! The next four steps up to and including 'Install Docker and extra packages' have already been completed and are for information only


### Add the GPG key
    sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D

### Add an entry for the Docker repo
    sudo echo "deb https://apt.dockerproject.org/repo ubuntu-xenial main" | sudo tee /etc/apt/sources.list.d/docker.list

### Update package index
    sudo apt-get update

### Install Docker and extra packages (to support aufs)
    sudo apt install docker-engine linux-image-extra-$(uname -r) linux-image-extra-virtual


## Exercise 1 - Run the Minio container & front with nginx proxy

### Start the Minio container
    docker run -d --name <_student-id_> -p <_80XX_>:9000 -v /home/<_student-id_>:/export -e VIRTUAL_HOST=<_student-id_>.<_vm-ip-address_>.nip.io -e VIRTUAL_PROTO=http minio/minio server /export 

### Start a Nginx reverse proxy to expose a port externally
    docker run -d --name <_proxyXX_> -v /var/run/docker.sock:/tmp/docker.sock:ro --link <_student-id_> -p <_90XX_>:80 -e VIRTUAL_PORT=<_80XX_> jwilder/nginx-proxy

### Obtain the AccessKey and SecretKey to log onto Minio
    docker logs <_student-id_>

### Log onto Minio server using the dynamic IP address
    http://<_student-id_>.154.114.10.182.nip.io:<_90XX_>/
