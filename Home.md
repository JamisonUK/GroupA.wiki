Welcome to the GroupA wiki!

V1.0.0 00-02-2023

This wiki file will be updated regularly, please check you are on the latest live version.

### Visual Studio Code:
* Install Git from: https://git-scm.com/downloads
* On Visual Studio Code select: Source Control tab (Ctrl+Shift+G)
* Clone repository: https://github.com/JamisonUK/GroupA
* Add user.name and email on VS Code console:
* Open new Terminal
  > Type (replace with your GitHub name and email)
     ```sh
     git config --global user.name Name
     ```
     ```sh
     git config --global user.email Email 
     ```
* Now you are ready to integrate changes from the repository on your machine to GitHub.
   
IMPORTANT: On the bottom left, select Develop, this is where you will be working, once in a while we will merge this branch with Main.
   Main will be then used to create a Release

### zube.io:

   Go to: https://zube.io/software-engineering-2/data-engineering/w/workspace-1/kanban.
> This where our GitHub project is integrated, you can work on kanban cards, add, delete, update as we go.


### Docker:
   
   * Installation:

      - Windows: https://docs.docker.com/desktop/windows/install/
      - MacOS: https://docs.docker.com/desktop/mac/install/
      - Ubuntu: sudo apt install docker.io   (you might need to update packages first with: sudo apt update)

   * Docker is a set of platform as a service products that use OS-level virtualization to deliver software in packages called containers.
 
   *  Docker commands:
      - Create docker image: docker build -t filename
      - Run docker image: docker run filename
      - List images: docker image ls
      - Delete specific image: docker image rm [image name]
      - Delete all existing images: docker image rm $(docker images -a -q)docker image rm $(docker images -a -q)
      - List existing containers: docker ps -a
      - Stop a specific container: docker stop [container name]
      - Stop all running containers: docker stop $(docker ps -a -q)
      - Delete a specific container (only if stopped): docker rm [container name]
      - Delete all containers (only if stopped): docker rm $(docker ps -a -q)
      - Display logs of a container: docker logs [container name]

### Unit Testing:

     *  Unit testing helps to guarantee the quality of your product.
     * It focuses on examining the smallest parts of code (called units) isolating that code.
     * The system under test cannot interact with external dependencies such as databases.
     * During tests, such dependencies are replaced by "fake" implementations such as mocks/stubs/spies, which are collectively known as test doubles.



