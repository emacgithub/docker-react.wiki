## Create a react app. This creates a react app in the a new folder called frontend
  * `npx create-react-app frontend`
     * This creates a react app in the directory you are located in

## Run default react tests
  * `npm run test`

## Create a production version of our default app
  * `npm run build`
     * This will take all of our react files and compile it down into one compact javascript file
     * It creates a build directory.  Inside the build directory is an `index.html` file and inside `build/static/js` is the JavaScript production file.  We will be taking those two files and deploy to AWS

## Start development environment
  * `npm start`
     * This will launch the default react app locally on `localhost:3000`

## Create two docker containers.  One for development and one for production

[[images/docker-react-3.png]]

## Create Dev docker file
  * [Dockerfile.dev](https://github.com/emacgithub/docker-react/blob/master/frontend/Dockerfile.dev)

## Build Docker dev image
  * `docker build -f Dockerfile.dev` .

## Delete node_modules directory locally or use .dockerignore and put node_modules in it

## Run the docker image
   * `docker run -it -p 3000:3000 CONTAINER_ID`
      * This command will make it so you have to rebuild the image everytime you make code changes

## Have code changes reflect in the container by using Volumes
   * `docker run -it -p 3000:3000 -v /apps/node_modules -v ${PWD}:/app -e CHOKIDAR_USEPOLLING=true <IMAGE ID>`
      * `-v /apps/node_modules` says use the node_modules in the container not outside the container
      * `$(pwd):/apps` says map the present working directory into the container's /apps folder so file changes 
will pick up
      * `-e CHOKIDAR_USEPOLLING=true` is needed for react to pick up the file changes and update the browser

## Make a change to a file and see it reflected in the browser
   * Goto `localhost:3000`
   * Open up `App.js` and change the text that displays on the screen and save file
   * Go to `localhost:3000` and see the change reflect

## Use docker compose instead of the long docker run command
   * Instead of `docker run -it -p 3000:3000 -v /apps/node_modules -v ${PWD}:/app -e CHOKIDAR_USEPOLLING=true <IMAGE ID>`
   * Use [docker-compose.yml](https://github.com/emacgithub/docker-react/blob/master/frontend/docker-compose.yml) to encapsulate all that 
   * Run `docker-compose up`
   * Run this if changes aren't picking up after docker-compose.yml changes `docker-compose down && docker-compose up --build`