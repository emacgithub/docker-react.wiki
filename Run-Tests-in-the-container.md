# Build image 
  * `docker build -f Dockerfile.dev .`
# Run tests in the container
  * `docker run -it <IMAGE_ID> npm run test`
    * This overrides the `CMD ["npm", "run", "start"]` in the Dockerfile.dev