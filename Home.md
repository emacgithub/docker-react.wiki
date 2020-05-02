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