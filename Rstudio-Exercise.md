## Welcome to the Docker container tutorial wiki!

### For these exercises we would be utilizing a single Virtual Machine to introduce the power of Docker 

    ssh vm-ip-address

The student-ids to use for this tutorial are student01, student02, student03 ...

**Replace 99 with the two digits fron your student id.**

### Change to the rstudio directory
    cd ~/eResearch2017-workshop/rstudio 

### Build the docker image based on the content of the Dockerfile
    docker build -t student99/rstudio:workshop .

### Instructor will demonstrate pushing an image to Docker Hub
    docker build -t heinedej/rstudio:workshop .
    docker login
    docker push heinedej/rstudio:workshop .