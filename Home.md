Welcome to the docker-lamp wiki!

Start the containers:

    docker-compose up -d

Checking for used ports:

    lsof -i :<PORT_NUMBER>

Stop the containers:

    docker-compose stop

Destroying the containers:

    docker-compose down [-v]

  Flag `-v` will destroy the shared volumes

Checking the logs:

    docker-compose logs -f <CONTAINER_NAME>