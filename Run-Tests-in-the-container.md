# Rebuild image every time
  * Make a change to a test file and rebuild the image and run the test
## Build image 
  * `docker build -f Dockerfile.dev .`
## Run tests in the container
  * `docker run -it <IMAGE_ID> npm run test`
    * This overrides the `CMD ["npm", "run", "start"]` in the Dockerfile.dev

# Run an exec command on the running container and override the CMD to run the tests
  * Pro is that you can interact with test runner this way.  Con is you have to run the exec command every time
  * build the image or use existing one
    * `docker build -f Dockerfile.dev .` 
  * Start up the container
    * `docker-compose up` 
  * Get the container id
    * `docker ps`
  * Override the container's npm run start command with npm run test in a separate process
  * `docker exec -it <CONTAINER_ID> npm run test` 
  * Now you can interactively update and change tests

# Create a test container in docker-compose.yml
  * Pro is you don't have to run the docker exec command every time. Con you lose the ability to have interactive mode
  * Update the [docker-compose.yml](https://github.com/emacgithub/docker-react/blob/master/frontend/docker-compose.yml) to have another service called test.  It has everything that the web service has except a different CMD.  
 * Rebuild and restart docker compose file
   * `docker-compose up --build`
 * The output will show two container starting up `web` and test` and the `test logs will show results of test cases