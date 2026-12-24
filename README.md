# Java web deployment with Jenkins, Docker and Ansible

This example follows a Java web application from a Maven build to a Tomcat container on a development server.

1. The [Jenkins pipeline](Jenkinsfile) checks out source, runs `mvn clean package` and uses a short Git commit ID as the image tag.
2. The [Dockerfile](Dockerfile) copies the WAR into Tomcat 8 as `dockeransible.war`. Jenkins pushes the image to Docker Hub.
3. Jenkins passes the tag and [inventory](dev.inv) to the [Ansible playbook](deploy-docker.yml). The playbook installs Docker and starts a container on port 8080.

## Before running

Jenkins publishes `kammana/hariapp`, while Ansible requests `haridocker01/myapp`. Align both image names so the target runs the artifact Jenkins built. The checkout also points to an external repository. Review that URL, the inventory, Jenkins credentials and host key checking before connecting to a server.
