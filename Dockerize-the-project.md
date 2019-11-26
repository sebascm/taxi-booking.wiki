# Dockerize the project

In order to use Docker with the project, you must have installed [docker-compose](https://docs.docker.com/compose/) and have the project packaged.

This are the steps:

```console
foo@bar:~/taxi-booking $ mvn --projects config-service package spring-boot:repackage
foo@bar:~/taxi-booking $ cd docker
foo@bar:~/taxi-booking/docker $ docker-compose up
```