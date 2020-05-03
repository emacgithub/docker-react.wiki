# Rebuild image every time
  * Make a change to a test file and rebuild the image and run the test
## Build image 
  * `docker build -f Dockerfile.dev .`
## Run tests in the container
  * `docker run -it <IMAGE_ID> npm run test`
    * This overrides the `CMD ["npm", "run", "start"]` in the Dockerfile.dev

# Run an exec command on the running container and override the CMD to run the tests
  * build the image or use existing one
    * `docker build -f Dockerfile.dev .` 
  * Start up the container
    * `docker-compose up` 
  * Get the container id
    * `docker ps`
  * Override the container's npm run start command with npm run test in a separate process
  * `docker exec -it <CONTAINER_ID> npm run test` 
  * Now you can interactively update and change tests