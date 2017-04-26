## Welcome to the Docker container tutorial wiki!

### For these exercises we would be utilizing a single Virtual Machine to introduce the power of Docker 

    ssh vm-ip-address

The student-ids to use for this tutorial are student01, student02, student03 ...

**Replace 99 with the two digits fron your student id.**

### Clone the GitHub repository
    git clone https://github.com/heinedej/eResearch2017-workshop.git

### Change to the rstudio directory
    cd ~/eResearch2017-workshop/rstudio 

### Build the docker image based on the content of the Dockerfile
    docker build -t student99/rstudio:workshop .

    Cancel process after a few seconds as it will run a very long time.

### Instructor will demonstrate pushing an image to Docker Hub
    docker build -t heinedej/rstudio:live .
    docker login
    docker push heinedej/rstudio:live .

### Start the Rstudio container
    docker run -d --name student99 -p 8799:8787 -e ROOT=TRUE heinedej/rstudio:workshop

### Navigate to http://vm-ip-address:8799 and login using rstudio:rstudio

### Load and execute some of the R scripts to generate output