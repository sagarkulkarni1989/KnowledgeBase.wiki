# DevOps Interview Question and Answer.
# Important Tools and Technologies.
   * Linux Basic Terms and commands
   * Source Code Management : GIT
   * Containerizations: Docker
   * Container Management: Kubernetes
   * CI/CD: Jenkins
   * Configuration Management: Ansible
   * Infrastructure as a Code : Terraform
   
   
   
   



**Source Code Management: GIT**
* What is a version control system?
* How is Git different from Subversion (SVN)?
* What is a Git repository?
* What’s the difference between Git and GitHub?
* Name a few Git commands with their function.
* GIT all Commands
* Difference between git fetch and git pull?
* What do you understand about the Git merge conflict?
* How do you resolve conflicts in Git?
* What is the process to revert a commit that has already been pushed and made public?
* What does git clone do?
* What is Git stash?
* What do you understand about the Staging area in Git?
* How do you find a list of files that has been changed in a particular commit?
* What is the use of the git config command?
* What is the functionality of git clean command? 
* What is SubGit and why is it used?

* What is the difference between fork, branch, and clone?
* How is Git merge different from Git rebase?
* What is the command used to fix a broken commit?
* How do you recover a deleted branch that was not merged?
* What is git stash drop?
* What’s the difference between reverting and resetting?
* How can you discover if a branch has already been merged or not?
* What is “git cherry-pick”?
**Containerization: Docker**
* What is Hypervisor?
* What is virtualization?
* What is containerization?
* Difference between virtualization and containerization
* What is Docker?
* What is a Docker Container?
* What are Docker Images?
* What is Docker Hub?
* Explain Docker Architecture?
* What is a Dockerfile?
* about Docker Compose.
* What is Docker Swarm?
* What is a Docker Namespace?
* What is the lifecycle of a Docker Container?
* What is Docker Machine?
* List Out Docker Basic Commands
* How to login into docker repository? 
       docker login
* How do you create a docker container from an image? 
       docker run -it -d <image_name>
* How do you list all the running containers? docker ps
* Suppose you have 3 containers running and out of these, you wish to access one of them. How do you access a running container? 
       docker exec -it <container id> bash
* How to start, stop and kill a container?  
		> docker start <container_id>
                > docker stop <container_id>
                > docker kill <container_id>
* Can you use a container, edit it, and update it? Also, how do you make it a new and store it on the local system?
	docker commit <conatainer id> <username/imagename>
* Once you’ve worked with an image, how do you push it to docker hub?
	> docker push <username/image name>
* How to delete a stopped container?
	> docker rm <container id>
* How to delete an image from the local storage system? docker rmi <image-id>
* Do you know why docker system prune is used? What does it do?
* How is Docker different from other containerization methods?
* Is there a way to identify the status of a Docker container?  
        > docker ps  docker ps -a
* Can a container restart by itself?
        No, it’s not possible for a container to restart by itself. By default the flag -restart is set to false.
* Is it better to directly remove the container using the rm command or stop the container followed by remove container?
        > Its always better to stop the container and then remove it using the remove command.  
        > $ docker stop <coontainer_id>
	> $ docker rm -f <container_id>
	> Stopping the container and then removing it will allow sending SIG_HUP signal to recipients. This will ensure that all the containers have 
        > enough time to clean up their tasks. This method is considered a good practice, avoiding unwanted errors.

