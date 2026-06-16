### what is docker?
#### Docker is a tool that lets you package your application and everything it needs (code, libraries, settings) into a single unit called a container. This makes it easy to run your application on any machine without worrying about compatibility issues.

## for ignoring the env file or node_module file we create .dockerignore file
### Why use Docker?
#### 1. Portability: Docker containers can run on any machine that has Docker installed, regardless of the underlying operating system or hardware.
#### 2. Consistency: Docker ensures that your application runs the same way in development, testing, and production environments, reducing the chances of bugs and issues.
#### 3. Isolation: Each Docker container runs in its own isolated environment, which means that you can run multiple applications on the same machine without them interfering with each other.

### The Problem Docker Solves
#### Before Docker, developers often faced issues with "it works on my machine" when trying to run applications on different environments. This was because of differences in software versions, configurations, and dependencies. Docker solves this problem by providing a consistent environment for your application, ensuring that it runs the same way everywhere.


### Dockerfile 
#### A Dockerfile is a text file that contains instructions for building a Docker image. It specifies the base image to use, the commands to run, and the files to include in the image. Docker files are used to automate the process of creating Docker images. (Docker file contains instructions to build a Docker image, such as which base image to use, what commands to run, and which files to include.)

# images are immutable (they cannot be changed once they are created) but we can create a new image from an existing image by making changes to the existing image and then creating a new image from it. this is called layering in docker. each instruction in the dockerfile creates a new layer in the image. when we make changes to the image, only the layers that are changed will be updated, and the rest of the layers will remain unchanged. this makes it easy to create new images from existing images without having to rebuild the entire image from scratch.

### What is an Image in Docker?
#### An image is a lightweight, standalone, and executable package that includes everything needed to run a piece of software, including the code, runtime, libraries, environment variables, and configuration files. Images are used to create Docker containers.
##### codebase,dependencies,node,os this are all part of the image.
##### an image have more then one container if traffic is high we can create more container from the same image to handle the load.

### What is a Container in Docker?
#### A container is a runtime instance of a Docker image. It is a lightweight, standalone, and executable package that includes everything needed to run a piece of software, including the code, runtime, libraries, environment variables, and configuration files. Containers are created from Docker images and can be started, stopped, moved, and deleted. (Container are the running instances of Docker images. They are isolated from each other and the host system, allowing you to run multiple applications on the same machine without conflicts.)

### Docker Hub
#### Docker Hub is a cloud-based registry service that allows you to store and share Docker images. It provides a central repository for Docker images, making it easy to find and use pre-built images for your applications. You can also create and share your own images on Docker Hub.



## STEP 1
### Docker Execution flow
#### create a backend folder and add server.js file in it. that file contains the express server code and its dependencies. we need CODE,DEPENDENCIES,NODE,OS for creating an image now we have a server and dependencies in the server.js file OS in by default our system and node that we already have in our system

## STEP 2
### Create a Dockerfile
#### In the backend folder create a file named Dockerfile (without any extension) and add the following code to it. this code will tell docker how to build our image.
```Dockerfile
# Use an official Node.js runtime as a parent image
 FROM node:20-alpine
 # for create an image we need OS,RUNTIME,DEPENDENCIES,CODE
 # node : 20 - alpine this line gives us both OS and RUNTIME
 |      |      |
 |      |      └── OS base (Alpine Linux)
 |      └───────── Node.js version 20
 └──────────────── The software/runtime environment for our application
 for dependencies we dont have to add node_modules in dockerfile because we will use npm install command to install dependencies in the container and for code we will copy our server.js file in the container using COPY command. we have(package.json file for dependencies and server.js file for code) so we will copy both files in the container and then run npm install command to install dependencies in the container.

 # now we have Dependencies but we don't have node_modules folder because we will run npm install command in the container to install dependencies. so we will copy package.json and package-lock.json file in the container and then run npm install command to install dependencies in the container. 
 # COPY command is used to copy files from the host machine to the container. it takes two arguments, first is the source file/directory and second is the destination file/directory in the container. in our case we will copy package.json and package-lock.json file from the host machine to the container.
COPY ./package.json .
COPY ./package-lock.json .

# Install any needed packages specified in package.json
## this command will run in the container and install dependencies in the container
RUN npm install 

# Copy the rest of the application code to the container right now in this project i have only one file which is server.js but in real world project we have many files and directories so we can copy all files and directories in the container using COPY command. in our case we will copy server.js file in the container.

# copy entire folder and add inside image
COPY . .  
    or 
COPY ./server.js  

# Tell Docker to run the application when the container starts. this command will run in the container and start the server.
CMD ["node", "server.js"]


# now we have a dockerfile that contains instrunctions to build an image.  -t == Tag
docker build . -t <image_name>
docker build -t <image_name> .
```
### we have created  an image from dockerfile now we can run a container from that image using the following command.
```bash
# this command will run a container from the image we created and start the server in the container. -d == detached mode (run the container in the background)
 docker run -p 8080:3000 <image_name>
 docker run <image_name>
 docker run demo-image
 # this command will show all the running containers in our system. we can see our container is running and it is using the image we created.
 docker ps
 # if u want to stop the container you can use the following command. first you need to get the container id using docker ps command and then use the following command to stop the container.
 docker stop <container_id>
```

