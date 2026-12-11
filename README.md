CICD-1 Lab 1

Browser / Swagger
    |
    + - - > Order Service : port 8082 - - > temporary product List<>
    |
    + - - > Catalog Service : port 8081 - - > temporary Order List<>

    Seperate Github Repo's
    Seperate open pull requests

    Note: ProductId refers to a product owned by catalog but no network call exists yet until implemented in another lab in the future.

CICD-1 Lab 7 - Intro to Docker

**Question1**
**• Why must Maven package run before docker build with the Dockerfile used here?**

Maven must run first so an executeable JAR file can be created. Dockerfile copies this JAR into its Docker image. It this is not done the build will fail.

**Question2**
**• What is the difference between an image and a running container?**

A Docker image is a packaged template containing an application and everything needed for it to run. A container simply runs an instance of that image.

**Question3**
**• What does 8082:8082 mean? Does EXPOSE 8082 alone make the application accessible from Windows?**

This makes the container run from port 8082 on Windows and then 8082 inside the container. EXPOSE 8082 alone does not make it accessible from Windows because Port Mapping must be configured.

**Question4**
**• Why might a Feign request to localhost:8081 fail when Order is running in its own container?**

This is because localhost is referring to itself and thinks port 8081 is free and its own port in Order rather than contacting Catalog.

**Question5**
**• Why did the Catalog Product survive after docker compose down and up -d? What would happen with an in-memory 
H2 database?**

Survival is due to the use of volumes which do not remove the image permanently after its delete because it loads data from the volume instead. H2 information is only available with a running application so it would not be able to retrieve any data if its not working.


![Catalog and Order Docker images](images/docker-images.png.png) 

Image ID taken from DockerDesktop Catalogservice - sha256:e71b3d5a5e4f8178563e3dd9081b3c2c374912948a3def080687c47a54e8e768
