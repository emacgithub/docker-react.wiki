## Prod container
Create a container with an `nginx` web server to handle request response calls and serve up our index.js and main.js files.  `nginx` replaces our bundled react dev server we have in our Dev container we created locally
[[images/docker-react-prod-1.png]]

## Multi-Step Docker Build
[[images/docker-react-build-1.png]]
We will create a multi-step docker build that has a build phase and a run phase.  
* The build phase will build the production files using node as the base image and npm to install the files
* The run phase will use nginx as the base image to serve up the javascript files.
* The build phase will be discarded when done

## Create production Dockerfile
   * [Dockerfile](https://github.com/emacgithub/docker-react/blob/master/frontend/Dockerfile)
     * Read the comments in the file to understand how it works
## Build the production image
   * `docker build .`
## Start up the container on port 8080.  Nginx default port is 80
   * `docker run -p 8080:80 <IMAGE_ID>`
## Hit the url and see the react app
   * `localhost:8080`
