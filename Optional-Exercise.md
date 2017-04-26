    cd ~/eResearch2017-workshop/minio

    more docker-compose.yaml

    docker stack deploy --compose-file=docker-compose.yaml minio_stack

    docker service ls

    docker service ps minio_stack_minio9901

### Browse to http://hostname.domainname:8991

#### Log in using MINIO_ACCESS_KEY: AKIAIOSFODNN7EXAMPLE,
    MINIO_SECRET_KEY: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
