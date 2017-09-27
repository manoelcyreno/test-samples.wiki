* Trying GRID with Docker browser hub. 
  * First things to do - Setup
    * Install [Docker](https://docs.docker.com/engine/installation/#supported-platforms) on your machine & start Docker.
    * To check containers in docker run `docker ps -a`
    * To setup selenium + Docker:
      * download container image running
        * `docker pull selenium/hub`
        * `docker pull selenium/standalone-chrome`
        * `docker images` and check selenium standalone there
        * start container `docker run -p 4444:4444 --name selenium-chrome selenium/standalone-chrome`
        * Change `browser=dockerGC` (via defaultProperties.properties)
        * And run tests.