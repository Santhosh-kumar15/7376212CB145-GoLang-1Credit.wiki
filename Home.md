7376212CB145-GoLang-1Credit

# INSTALLATION OF GO LANG

First we need to install Go Lang in our system. To install Go Lang, click this url(https://go.dev/doc/install) and you will be directed to the webpage shown below.

![Screenshot (40)](https://github.com/Santhosh-kumar15/7376212CB145-GoLang-1Credit/assets/95619713/17b5a164-6f02-4a22-8e74-8a65e040bdee)


Click on Download button and you will be redirected to a page where the different versions of Go Lang for different Operating Systems will be displayed.
You need to click on Windows Installer with the extension of .msi.

After downloading it, open the folder where you have downloaded the Go Lang and install it. To check whether the GO Lang is properly installed, open Command Prompt and type  go version. It will give the version of Go installed in the system. Refer the screenshot.

![Screenshot (44)](https://github.com/Santhosh-kumar15/7376212CB145-GoLang-1Credit/assets/95619713/ca5653dc-9f2f-4037-83ae-c69ae30997a5)


Then install VS Code in your system and create a new directory where you are going to work and then install extension of Go Lang in VS Code.
Refer the screenshot to download the extension.

![Screenshot (47)](https://github.com/Santhosh-kumar15/7376212CB145-GoLang-1Credit/assets/95619713/1199b930-fc0e-40e5-a48e-debd45c763d8)


Now we have successfully installed Go lang in our system.


# FIRST PROGRAM IN GO LANG

After all the installation process, create a folder named 'hello' and create file 'main.go' to execute a simple Go program to print 'Hello World!'.

package main


import "fmt"

func main() {
	fmt.Println("Hello World!")
}

The above given code is to print "Hello World!" in Go lang. After writing the code, we need to execute some set of commands to run the program. The commands are:
* cd hello                     // change the current directory to hello
* go mod init hello/main       // creates a 'go.mod' file in the current directory which serves as the module definition file for the project
* go run main.go               // compile and execute the 'main.go' file
* go run .                     // compiles and run the go program in the current directory
* go build .                   // compiles the Go code in the current directory into an executable binary code
* ./hello.exe                  // execute the binary file 

The below given screenshot is the outputs for the above given commands.

![Screenshot (51)](https://github.com/Santhosh-kumar15/7376212CB145-GoLang-1Credit/assets/95619713/1c0b56ac-e93c-48c2-8863-e5385e8198d0)
Now we have successfully executed our first program in Go lang.

# GITHUB, LINKEDIN & DOCKERHUB ACCOUNT CREATION

We have already created an account in GitHub, LinkedIn & DockerHub using my personal mail ID. If you haven't created an account, click on the below given urls and create an account using your personal mail ID.
* https://github.com/signup
* https://hub.docker.com/signup
* https://www.linkedin.com/signup?trk=guest_homepage-basic_nav-header-join 

# INSTALLING DOCKER DESKTOP

Now we need to download Docker Desktop. Click on this url(https://www.docker.com/products/docker-desktop/) to download Docker Desktop. After downloading install it in your system and then open Docker Desktop and you will see the home screen as shown in the below screenshot.

![Screenshot (52)](https://github.com/Santhosh-kumar15/7376212CB145-GoLang-1Credit/assets/95619713/2a00ffbd-b99c-4581-84e0-24efa9ab94aa)

Now we have successfully installed Docker Desktop in our system.

# BUILDING HTTP SERVER USING GO LANG

Let's write a code to set up a basic HTTP server with multiple endpoints, each responding with a predefined string when accessed. This server can be useful for creating simple API endpoints or serving static content over HTTP.

package main

import (
	"fmt"
	"log"
	"net/http"
)

func main() {
	http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello, World!")
	})

	http.HandleFunc("/name", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Santhoshkumar")
	})

	http.HandleFunc("/regnumber", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "7376212CB145")
	})

	http.HandleFunc("/department", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "CSBS")
	})

	http.HandleFunc("/color", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Red")
	})

	fmt.Printf("Server running (port=8080), route: http://localhost:8080/helloworld\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}

The above given code is for building http server using Go lang with multiple endpoints. Run this code with commands given below.

![Screenshot (54)](https://github.com/Santhosh-kumar15/7376212CB145-GoLang-1Credit/assets/95619713/295bd551-1f10-4707-b041-3daf790dee7c)


Now this http server is running in localhost:8080 and it can viewed in your browser. Sample output is given below.

![Screenshot (57)](https://github.com/Santhosh-kumar15/7376212CB145-GoLang-1Credit/assets/95619713/c7c22c31-926f-44ef-8971-90f913094846)


Therefore, we have successfully created an http server using Go lang.

# TESTING HTTP SERVER USING POSTMAN

We can test this http server using POSTMAN tool. For that we need to download and install POSTMAN in our system. To download, click this url(https://www.postman.com/downloads/).

Now lets have a short glimpse on POSTMAN tool.

Postman simplifies API development with features like building requests, organizing collections, testing, and monitoring. It offers an intuitive interface for designing requests, writing tests, and sharing collections. With Postman, developers can streamline API workflows, collaborate effectively, and ensure the reliability of their APIs.
 
Postman simplifies CRUD operations on APIs: Create by sending POST requests, Read via GET requests for existing data, Update by using PUT or PATCH requests to modify resources, and Delete through DELETE requests.

In our http server, we can perform GET operations to display the response. The below given screenshot is a sample.

![Screenshot (58)](https://github.com/Santhosh-kumar15/7376212CB145-GoLang-1Credit/assets/95619713/256cb8d2-ad38-4cc9-b795-4189ea4dd6c7)


We have successfully tested our http server using POSTMAN tool.


# DOCKER

Now lets get into Docker. We have already installed Docker Desktop in our system. Lets check whether it is properly installed. For that execute 'docker version' command in command prompt. It will give the below output.

![Screenshot (73)](https://github.com/Santhosh-kumar15/7376212CB145-GoLang-1Credit/assets/95619713/0a0c87a8-5f21-4c76-95d1-0b2dab4a2960)

Then execute 'docker images' command to see the docker images that is present in your system. Execute 'docker ps' tpo list down the container present in the local system.

![Screenshot (74)](https://github.com/Santhosh-kumar15/7376212CB145-GoLang-1Credit/assets/95619713/e9500c22-bd52-4fb4-9b74-699361858d8d)


To pull a docker image from DockerHub execute 'docker pull image_name'. Now we pull the 'nginx' docker image from the DockerHub. For that we have executed 'docker pull nginx' command.

![Screenshot (75)](https://github.com/Santhosh-kumar15/7376212CB145-GoLang-1Credit/assets/95619713/56ecae7c-2226-4787-9e09-3e02d3f46087)

To create a container we need to execute 'docker run -idt image_name'. Here we used image name as 'nginx' and created a container. 
Here '-idt' means:
* -i: It keeps STDIN (standard input) open even if not attached, allowing interaction with the container.
* -d: It detaches the container, running it in the background.
* -t: It allocates a pseudo-TTY (teletypewriter), enabling interaction with the container's command-line interface.

Now we need to create 'Dockerfile' to define a complete build process for a Go application, including dependency installation, compilation, and setting up the container for execution.


FROM golang:1.16-buster AS builder


WORKDIR /app


COPY go.* ./


RUN go mod download


COPY *.go ./


RUN go build -o /hello_go_http


EXPOSE 8080


ENTRYPOINT ["/hello_go_http"]


Next, let us build a docker image using the roll number. To do so execute this 'docker build -t 7376212CB145 .' command. After executing this command, docker starts to build the image for the current directory. 

![Screenshot (63)](https://github.com/Santhosh-kumar15/7376212CB145-GoLang-1Credit/assets/95619713/c252bd50-096d-4ce7-998a-ddd829ed3d24)


In this image build, the size of this image is big. So that we need to reduce the size of the image by multistage builds. Using multistage builds in Docker is a great way to optimize your Dockerfiles and reduce the size of your final images. To make multistage build, rename the 'Dockerfile' as 'Dockerfile-old' and create a new 'Dockerfile' and type the below code in it.

FROM golang:1.16-buster AS builder

WORKDIR /app

COPY go.* ./

RUN go mod download

COPY *.go ./

RUN go build -o /hello_go_http

FROM gcr.io/distroless/base-debian10


WORKDIR /


COPY --from=builder /hello_go_http /hello_go_http

EXPOSE 8080

ENTRYPOINT ["/hello_go_http"]

Now build docker image for this docker file by executing 'docker build . -t santhoshkumar1512/7376212cb145-multisatge' command in terminal. By executing this command we have reduced our image size.

![Screenshot (76)](https://github.com/Santhosh-kumar15/7376212CB145-GoLang-1Credit/assets/95619713/98c1e662-4d65-473b-bc96-c72505407281)


# PUSHING THE IMAGE IN DOCKERHUB

To push the image we have build, we need to login to docker. For that execute 'docker login' command. Then execute the following commands to push the image.
* docker tag 7376212cb145-multistage santhoshkumar1512/7376212cb145-multistage
* docker push santhoshkumar1512/7376212cb145-multistage
 
![Screenshot (65)](https://github.com/Santhosh-kumar15/7376212CB145-GoLang-1Credit/assets/95619713/3eb4e5f9-f72b-4707-afbb-b4269fcc1824)


After pushing the docker image, we can see it in docker hub as shown below.

![Screenshot (64)](https://github.com/Santhosh-kumar15/7376212CB145-GoLang-1Credit/assets/95619713/f08b0d70-0956-4c29-afe3-eca50eccefad)


Therefore, we have successfully build microservice using Go Lang and created image using docker and pushed in DockerHub.