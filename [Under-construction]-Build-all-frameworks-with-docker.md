# Build all frameworks with docker

Building and serving the frameworks with docker allows us have a build process that works for everyone. Building all those frameworks isn't that easy. Some frameworks can't cope with the most recent node.js version, need a special java or a rust version.
The docker build takes care of that without clobbering your machine with the prerequisites for building.
The docker build runs on linux, OSX and Windows 10 with Hyper-V.

Although the test driver can run headless (or even with an x11 server) we run the test driver from the local machine such that the "normal" browser speed is measured.

## Architectural overview
![Docker](https://user-images.githubusercontent.com/3374055/57181735-aa6e8e80-6e97-11e9-8349-73deaa97069d.png)

The docker container allows us to build all frameworks on a defined platform whilst supporting Windows 10 Professional, OSX and Linux as the host platform. 
For all frameworks the build process happens inside the docker container. There's even a headless chrome and the benchmarks test driver (webdriver-ts) that can perform basic checks inside the container.
A node http-server publishes the bundled benchmark implementations and serves them available on port 8080.

The real benchmark run is the performed on the host machine with the system browser installed.

## Note: Building locally

Building locally is still supported and might be preferred for benchmark implementation contributors.

## Instructions

Install dependencies on host machine
``npm install``

Install webdriver-ts and webdriver-ts-results dependencies on host. Both will be executed on your host machine.
```npm run install-local```

Make sure docker is running. The following command must not return an error:
```docker ps```


Build the docker image [maybe one day pull image from registry]
```npm run docker-build-image```

Start the docker container (it'll automatically create a docker volume named js-framework-benchmark)
```npm run docker-start```

Build all frameworks with docker
```npm run docker-build-frameworks```

Build the test driver in the docker container (used for rebuilding and headless verification of an implementation):
```npm run docker-install-webdriver```

Rebuild a framework in docker and run some smoke tests. It first syncs the source code, then deletes and reinstalls the node modules, builds the framework, runs all benchmarks with a small iteration count and checks whether the keyed categorization is correct with a headless chrome. Very recommended before submitting a PR:
```npm run docker-rebuild non-keyed/surplus```

Run the benchmark from the local machine:
```npm run bench```
or if you want to control which frameworks
```cd webdriver-ts```
run whatever framework you want
```npm run bench keyed/vanillajs```
or use more options
```npm run bench -- keyed/vanillajs --benchmark 01_ --count 3```
and update the result table
```npm run results```

Here's a picture of the setup:

**Get rid of it again**
Stop the docker container
```npm run docker-stop```
Delete the volume
```docker volume rm js-framework-benchmark```

[To be continued...]