In this guide you'll learn how to set up your Heroku app for deploying Swift APNS-based Docker containers.

Heroku supports deploying apps as Docker images. You need to use this system to deploy servers that send push notifications using the latest APNS HTTP/2 API, because buildpacks won't let you correctly install the required dependencies and eventually cause linker errors (😫).

Docker is a tool that enables any app and its dependencies to be packed into a self-sufficient container that you can build once and deploy anywhere (pretty convenient).

## Prerequisites

To complete this guide, you'll need:

- An active Heroku account
- An Heroku app to deploy your server to
- A Vapor project with [Vapor APNS](https://github.com/matthijs2704/vapor-apns)

## Setting up your development environment

Before you can build and deploy your Vapor server in a Docker container, you'll need to set up your Mac.

First, you'll need to install these two software:

- [Docker for Mac](https://docs.docker.com/docker-for-mac/)
- [The Heroku CLI](https://devcenter.heroku.com/articles/heroku-command-line#os-x)

Make sure Docker is running (you should see a whale in your Mac's status bar).

Then, if you haven't done it yet, log into the Heroku CLI:

```
heroku login
```

The next step is to install the Heroku Container Registry plugin:

```
heroku plugins:install heroku-container-registry
```

Finally, you'll need to log into the container registry (you don't have to enter any credentials):

```
heroku container:login
```

✅ Your Mac is now set up to build and deploy Docker images to Heroku!

## Configuring your project for the Heroku Container Runtime

Now that your Mac is set up, you'll need to configure your Vapor project for the Heroku Container Runtime.

📁 Open a terminal, and type `cd path/to/your/Vapor/project` to enter the project directory.

### 1- Specifying the port

According to [Heroku's docs](https://devcenter.heroku.com/articles/container-registry-and-runtime), any server ran into the Container runtime must listen for HTTP traffic at `$PORT`, which is set by Heroku.

As you may know, Vapor uses the `Config/servers.json` file to determine the port it should open for the server. Open this file and make sure the "port" setting of the "default" server is set to:

```
"port": "$PORT:8080"
```

This will make Vapor use the `$PORT` environment variable and fallback to 8080 if that variable is not set (which should be the case on your local machine).

Your `Config/servers.json` should look similar to this:

```json
{
	"default": {
		"port": "$PORT:8080",
		"host": "0.0.0.0",
		"securityLayer": "none"
	}
}
```

Vapor is now configured for the Heroku container runtime! It will keep using the 8080 port on your Mac, and use `$PORT` on Heroku.

### 2- Creating the required files

The last step before you can *actually* build and deploy your server in a Docker container is to create a `Dockerfile` and a `docker-compose.yml`.

These files will be used by the Docker daemon to build your container.

You can execute these commands: 

```
touch Dockerfile && touch docker-compose.yml
```

👏 You've successfully configured your server for the Heroku Container Runtime!

## Creating your container

Let's start building your container!

As mentioned earlier, two files are used by Docker to build your container: the `Dockerfile` and the `docker-compose.yml`. The former provides Docker with the instructions to build your container (pretty much like a `Makefile`). The latter is used by Heroku to create multiple dynos from your image (web, worker, ...).

### 1- Dockerfile

The `Dockerfile` is the "build manifest" of your container. This is where you set up your virtual file system, install dependencies, compile your server, etc... It's like a buildpack, except you have full control of the file system (Docker build your container with root privileges).

Let's write a `Dockerfile` for your Vapor server!

The first step is to decide which Swift APNS version to build your server image with. Choose the image tag corresponding to the Swift version you need to use in [this list](https://github.com/alexaubry/docker-swift-apns#supported-images).

Now that you've chosen the base image, add it to the `Dockerfile`:

```dockerfile
FROM aleksaubry/swift-apns:3.1.0
```

Then, we'll need to copy the Vapor project folder that's on your Mac to the container, and to set it as the working directory. I recommand that you put it in the `/app` folder:

```dockerfile
ADD ./ /app
WORKDIR /app
```

It is now required by Heroku to create a non-root user, because it doesn’t support running the server with root privileges. We can create this user and grant it ownership of the app directory with the following statements:

```dockerfile
RUN useradd myuser && \
    chown -R myuser /app

USER myuser
```

It’s now time to compile your Vapor server:

```dockerfile
RUN swift build --config release
```

Then, add the build folder to your `PATH`, so that you can launch the executables in it easily:

```dockerfile
ENV PATH /app/.build/release:$PATH
```

And finally, specify the default command to run when the container is launched (that is, launching your server):

```dockerfile
CMD .build/release/App --env=production --workdir="/app"
```

Here's the full Dockerfile:

```dockerfile 
FROM aleksaubry/swift-apns:3.1.0

ADD ./ /app
WORKDIR /app

RUN useradd myuser && \
    chown -R myuser /app

USER myuser

RUN swift build --config release
ENV PATH /app/.build/release:$PATH
CMD .build/release/App --env=production --workdir="/app"
```

If you need to perform additional steps, read the [Dockerfile Reference](https://docs.docker.com/v1.5/reference/builder/).

### 2- docker-compose.yml

Finally (!), let's craft the `docker-compose.yml`.

Replace its content with this:

```yaml
web:
  build: .
  command: "bash -c 'App --env=production --workdir=/app/'"
  working_dir: /app/
  environment:
    PORT: 8080
  ports:
    - '8080:8080'
```

The web object corresponds to a web dyno in Heroku.

💪 You're now one step closer to deploying Vapor in the Heroku Container Runtime!

## Deploying!

Deploying is super easy!

Just call:

```
heroku container:push web --app [NAME OF YOUR HEROKU APP]
```

This will follow the instructions in the `Dockerfile` and build your Swift server (this might take a while!)

🎉 Congrats, you have deployed your Vapor server to Heroku using Docker !

![A little victory dance](http://i.giphy.com/3oEjHJUgfPyNwI5OdW.gif)

## Going further

To learn how to send push notifications using Vapor APNS, you can read at this library’s [documentation](https://github.com/matthijs2704/vapor-apns/wiki).

You can also read all the articles/documentation that helped creating this tutorial:

- [Container Registry and Runtime](https://devcenter.heroku.com/articles/container-registry-and-runtime)
- [Docker builder](https://docs.docker.com/engine/reference/builder/)

Using Docker on Heroku also makes it easy to implement continuous deployment for your Vapor server. You can read [this](https://devcenter.heroku.com/articles/container-registry-and-runtime#using-a-ci-cd-platform) post to learn how to add Heroku into your CI/CD workflow. 

You can ping me on Twitter if you need help : [@leksantoine](https://twitter.com/leksantoine)

-Alex