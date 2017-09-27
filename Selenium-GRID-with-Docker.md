1. Trying GRID with Docker browser hub. 
   1. First things to do - Setup
      1. Install [Docker](https://docs.docker.com/engine/installation/#supported-platforms) on your machine & start Docker.
      1. To check containers in docker run `docker ps -a`
      1. To setup selenium + Docker:
         1. download container image running
            1. `docker pull selenium/hub`
            1. `docker pull selenium/standalone-chrome`
            1. `docker images` and check selenium standalone there
            1. start container `docker run -p 4444:4444 --name selenium-chrome selenium/standalone-chrome`
            1. Change `browser=dockerGC` (via defaultProperties.properties)
            1. And run tests.