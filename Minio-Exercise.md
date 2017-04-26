## Welcome to the Docker container tutorial wiki!

### For these exercises we would be utilizing a single Virtual Machine to introduce the power of Docker 

    ssh vm-ip-address

### Since we login using a single certificate to login 
    sudo su - student99
    docker run -ti centos bash
    yum list
    exit
    docker run -ti opensuse bash
    zypper ls
    exit
    docker run -ti alpine sh
    apk stats
    exit
    
The student-ids to use for this tutorial are student01, student02, student03 ...

**Replace 99 with the two digits fron your student id.**


## NB! The next four steps up to and including 'Install Docker and extra packages' have already been completed and are for information only.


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


## Exercise 1 - Create a volume and run Minio

### Create Docker volume 
    docker volume create student99

### Examine the detail of the newly created volume
    docker volume inspect student99

### Start the Minio container
    docker run -d --name student99 -v student99:/export -p8991:9000 minio/minio server /export

### Obtain the AccessKey and SecretKey to log onto Minio
    docker logs student99

### Log onto Minio server using the dynamic IP address
    http://vm-ip-address:8991/

### Use a s3cmd container to list and create contents
Copy the s3cfg file to home directory and name it .s3cfg

    cp ~/eResearch2017-workshop/minio/s3cfg ~/.s3cfg

### Use the s3cmd container to list buckets and contents
    docker run -ti -v ~/.s3cfg:/root/.s3cfg garland/docker-s3cmd s3cmd ls s3://
    docker run -ti -v ~/.s3cfg:/root/.s3cfg garland/docker-s3cmd s3cmd ls s3://bucket1

### Use the s3cmd container to create content
    docker run -ti -v ~/.s3cfg:/root/.s3cfg garland/docker-s3cmd s3cmd mb s3://bucket2
    
